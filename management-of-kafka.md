# Management of Kafka
- 다음 항목에서는 Docker Host를 가진 Single-Node에서 ```Kafka```를 운용 관리하는 매뉴얼에 대해 다룹니다.

## 컨테이너 기반 Kafka Single-Node Cluster 생성
- 각 단계 사이에 생성 시간을 고려하여 일정 간격을 둡니다.
- 초기 Connect 컨테이너 생성 이후 REST API 명령까지 1분 정도 시간을 두어야 합니다.
- 초기 SensorData Connector 생성 이후 모든 데이터를 패치하므로 시간이 걸립니다. 진행상황이 궁금한 경우 밑에 나온 토픽별 데이터 확인을 수행합니다.
### 1. docker network 생성
```shell
$ docker network create kafka
```
- ```zookeeper```, ```broker```, ```connect```가 서로 통신하기 위해 위 명령어로 docker bridge network를 생성합니다.

### 2. Zookeeper 컨테이너 생성
```shell
docker run -d --name zookeeper --restart=always -p 2181:2181 -e ZOOKEEPER_CLIENT_PORT=2181 -e ZOOKEEPER_TICK_TIME=2000 -v {주키퍼 데이터 저장할 호스트 볼륨 경로}:/var/lib/zookeeper/data -v {주키퍼 로그 저장할 호스트 볼륨 경로}:/var/lib/zookeeper/log --network kafka confluentinc/cp-zookeeper:7.3.2
```

### 3. Broker 컨테이너 생성
```shell
docker run -d --name broker --net kafka --restart=always -p 9092:9092 -e KAFKA_BROKER_ID=1 -e KAFKA_ZOOKEEPER_CONNECT=zookeeper:2181 -e KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://broker:29092,PLAINTEXT_HOST://{(외부) MLOps System에게 공개할 public IP}:9092 -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 -e KAFKA_CONFLUENT_SCHEMA_REGISTRY_URL=http://schema-registry:8081 -e KAFKA_NUM_PARTITIONS=1 -v {브로커 데이터 저장할 호스트 볼륨 경로}:/var/lib/kafka/data confluentinc/cp-kafka:7.3.2
```

### 4. Connect 컨테이너 생성
```shell
docker run -d --restart=always --name=connect --net=kafka -e CONNECT_BOOTSTRAP_SERVERS=broker:29092 -e CONNECT_GROUP_ID={CONNECT GROUP 이름(아무거나)} -e CONNECT_CONFIG_STORAGE_TOPIC={CONNECT GROUP 이름 + "-configs"} -e CONNECT_OFFSET_STORAGE_TOPIC={CONNECT GROUP 이름 + "-offsets"} -e CONNECT_STATUS_STORAGE_TOPIC={CONNECT GROUP 이름 + "-status"} -e CONNECT_KEY_CONVERTER="org.apache.kafka.connect.json.JsonConverter" -e CONNECT_VALUE_CONVERTER="org.apache.kafka.connect.json.JsonConverter" -e CONNECT_INTERNAL_KEY_CONVERTER="org.apache.kafka.connect.json.JsonConverter" -e CONNECT_INTERNAL_VALUE_CONVERTER="org.apache.kafka.connect.json.JsonConverter" -e CONNECT_REST_ADVERTISED_HOST_NAME=localhost -e CONNECT_PLUGIN_PATH=/usr/share/java,/data/connect-jars -e CONNECT_CONFIG_STORAGE_REPLICATION_FACTOR=1 -e CONNECT_OFFSET_STORAGE_REPLICATION_FACTOR=1 -e CONNECT_STATUS_STORAGE_REPLICATION_FACTOR=1 -e CONNECT_VALUE_CONVERTER_SCHEMA_REGISTRY_URL=http://schema-registry:8081 -p 38083:8083 -e CLASSPATH=/usr/share/java/mysql-connector-java-8.0.29.jar youngminan/connect-mysql:0.0.2
```
- <b>youngminan/connect-mysql:0.0.2</b> 이미지는 <b>confluentinc/cp-kafka-connect:7.3.2</b> 이미지 위에 jdbc connector와 mysql connector를 추가하여 빌드한 이미지 입니다.
- (직접 빌드할 경우) <b>youngminan/connect-mysql:0.0.2</b>을 빌드하기 위한 디렉토리 구조입니다.
```
Dockerfile
mysql-connector-java-8.0.29.jar
data
└───connect-jars
    │   kafka-connect-jdbc-10.6.4.jar
    │   ojdbc8-19.7.0.0.jar
    │   ...(Confluent에서 jdbc source connector 다운받아서 압축 푼 파일들)
```
- (직접 빌드할 경우) <b>youngminan/connect-mysql:0.0.2</b>을 빌드하기 위한 Dockerfile 내용 입니다.
```
FROM confluentinc/cp-kafka-connect:7.3.2
COPY ./data/connect-jars /data/connect-jars
COPY mysql-connector-java-8.0.29.jar /usr/share/java
```
- (직접 빌드할 경우) 빌드 명령어 입니다.
```shell
$ docker build -t {이미지 태그} .
```

### 5. SensorData Connector 생성
- 다음은 MySQL 내에 ```SensorData``` 메시지 형식과 동일한 스키마를 가진 테이블이 존재한다고 가정합니다.
- data_id는 increamental해야합니다.
```
# (kafka-connect docker container가 배포된 호스트에서)
curl --location --request POST 'http://localhost:38083/connectors' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "{CONNECTOR NAME(관리하기 쉽게 아무거나)}",
    "config": {
        "connector.class": "io.confluent.connect.jdbc.JdbcSourceConnector",
        "connection.url": "jdbc:mysql://{MySQL배포된 호스트의 public IP}:{외부 개방된 MySQL포트}/{SensorData DB 이름}?nullCatalogMeansCurrent=true",
        "connection.user": "{SensorData담은 테이블 조회가능한 MySQL 계정}",
        "connection.password": "{비밀번호}",
        "topic.prefix": "{KAFKA_SOURCE_TOPIC_PREFIX}",
        "mode": "incrementing",
        "incrementing.column.name": "data_id",
        "poll.interval.ms": 10000,
        "table.whitelist": "{SensorData 테이블 이름}",
        "table.types": "TABLE"
    }
}'
```
- MySQL 호스트의 public IP와 포트포워딩까지 감안한 개방된 포트를 적습니다.
- ```KAFKA_SOURCE_TOPIC``` = ```KAFKA_SOURCE_TOPIC_PREFIX``` + ```SensorData 테이블 이름``` 이므로 신중하게 ```KAFKA_SOURCE_TOPIC_PREFIX```를 결정합니다.

## SensorData Connector 운용 관리
### 등록된 connector 목록 조회
```shell
$ curl -X GET http://localhost:9092/connectors
```
### connector 현재 상태 확인
```shell
$ curl -X GET http://localhost:9092/connectors/{CONNECTOR NAME}/status
```
### connector 제거
```shell
$ curl -X DELETE http://localhost:9092/connectors/{CONNECTOR NAME}
```
### 기타 API 명령어
https://dongjuppp.tistory.com/90

## Kafka Broker 현재 토픽 목록 확인
### 1. Broker 컨테이너 내부 진입
```shell
$ docker exec -it broker bash
```
### 2. 토픽 목록 확인
```shell
[appuser@##########] $ kafka-topics --list --bootstrap-server localhost:9092
```
### 3. 컨테이너 나가기
```shell
[appuser@##########] $ exit
```
## Kafka Broker 토픽별 데이터 확인
### 1. Broker 컨테이너 내부 진입
```shell
$ docker exec -it broker bash
```
### 2. Topic 데이터 확인
```shell
# 실시간 데이터 확인(명령 후 들어오는 데이터만 확인)
[appuser@##########] $ kafka-console-consumer --topic {TOPIC 이름} --bootstrap-server localhost:9092

# 토픽에 입력된 모든 데이터를 처음부터 확인
[appuser@##########] $ kafka-console-consumer --topic {TOPIC 이름} --bootstrap-server localhost:9092 --from-beginning
```