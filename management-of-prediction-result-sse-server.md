# Management of Prediction-Result-SSE-Server
- 다음 항목에서는 ```Prediction-Result-SSE-Server```를 운용 관리하는 매뉴얼에 대해 다룹니다.

## 컨테이너 기반 Prediction-Result-SSE-Server 실행
### 0. 전제조건
- Kafka Cluster가 생성되어 있어야합니다. [Management of Kafka](https://github.com/AnYoungMin/stream-predictor/wiki/management-of-kafka)를 참조하기 바랍니다.

### 1. Prediction-Result-SSE-Server생성
```
docker run -d --network=host --restart=always -e KAFKA_BOOTSTRAP_SERVER="{KAFKA Broker 주소 및 포트}" -e PREDICTION_RESULT_TOPIC={예측 결과 TOPIC 이름}  --name sse-server youngminan/prediction-sse-server:0.0.3
```

## 동작 확인
- <b>Note: 해당 서버는 스트림 제공받는 클라이언트가 존재할 때만 예측 결과를 수신하고 캐싱합니다.</b>
- 가장 최신 예측 결과 캐싱 타임아웃은 기본값 1일이며 환경변수로 수정할 수 있습니다.
### Latest 예측 결과 캐시 조회
```shell
$ curl -X GET 'http://{sse-server배포된 주소}:5000/prediction/{SENSOR_ID}/latest'
```
### 추가 정보
https://github.com/AnYoungMin/prediction-result-sse-server