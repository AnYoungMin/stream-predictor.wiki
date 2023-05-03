# Management of Prediction-Result-SSE-Server
- 다음 항목에서는 ```Prediction-Result-SSE-Server```를 운용 관리하는 매뉴얼에 대해 다룹니다.

## 컨테이너 기반 Prediction-Result-SSE-Server 실행
### 0. 전제조건
- Kafka Cluster가 생성되어 있어야합니다. [Management of Kafka](https://github.com/AnYoungMin/stream-predictor/wiki/management-of-kafka)를 참조하기 바랍니다.

### 1. Prediction-Result-SSE-Server생성
```
docker run -d --network=host --restart=always -e KAFKA_BOOTSTRAP_SERVER="{KAFKA Broker 주소 및 포트}" -e PREDICTION_RESULT_TOPIC={예측 결과 TOPIC 이름}  --name sse-server youngminan/prediction-sse-server:0.0.3
```