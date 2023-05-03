# Management of Stream Predictor
- 다음 항목에서는 ```Stream-Predictor```를 운용 관리하는 매뉴얼에 대해 다룹니다.

컨테이너 기반 Stream-Predictor 실행
## 0. 전제조건
- Kafka Cluster가 생성되어 있어야합니다. [Management of Kafka](https://github.com/AnYoungMin/stream-predictor/wiki/management-of-kafka)를 참조하기 바랍니다.

### 1. Stream-Predictor 생성
```
docker run -d --net host --restart=always -e KAFKA_BOOTSTRAP_SERVER="{KAFKA BROKER 주소 및 포트}" -e KAFKA_CONTEXT_RENEWAL_TOPIC={KAFKA_CONTEXT_RENEWAL_TOPIC} -e KAFKA_SOURCE_TOPIC={SensorDataConnector의 TOPIC NAME}  -e KAFKA_SINK_TOPIC={예측 결과를 전달할 토픽 이름} -v {직렬화된 context파일 저장할 호스트 볼륨 경로}:/var/cache/context --name predictor youngminan/predictor:0.0.2
```