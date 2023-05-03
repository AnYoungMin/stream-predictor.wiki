# Integration with Real-time Data Stream Prediction Service
- 다음 항목에서는 ```Stream-Predictor```의 외부 서비스와 통합 운용 관리 방안 예시에 대해서 다룹니다.

## Service 구성
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/integration/integration.png?raw=true" >
</div>

## 통합 운용 시나리오
1. <b>(외부) MLOps System</b>에서 시계열 데이터 학습을 마친 후 사용자가 실시간 예측에 사용하도록 선택한 모델 정보를 공유 라이브러리 ```shared.ModelContext```에 맞추어 **Kafka Broke**r의 ```KAFKA_CONTEXT_RENEWAL_TOPIC``` Topic에 Json 직렬화하여 전송합니다.
2. **Kafka Broker**는 **Stream-Predictor**에게 **MLOps System**에서 보낸 ```ModelContext```를 전달합니다.
3. **Stream-Predictor**는 ```KAFKA_CONTEXT_RENEWAL_TOPIC``` Topic으로 ```ModelContext```수신하고 Json 역직렬화합니다.
4. **Stream-Predictor**는 수신된 ```ModelContext```를 해석하여 해당 Feature_id(Sensor_id)를 위한 시계열 스트림 데이터 예측 파이프라인을 형성합니다.
5. **Kafka Connect**는 **MySQL** DBMS로부터 누적되는 ```SensorData```스트림을 **Kafka Broker**의 ```KAFKA_SOURCE_TOPIC```에 전달합니다.
6. **Kafka Broker**는 ```KAFKA_SOURCE_TOPIC```의 ```SensorData```스트림을 **Stream-Predictor**에게 전송합니다.
7. **Stream-Predictor**는 ```SensorData```스트림을 수신하고 ```ModelContext```가 존재하는 각 Feature_id(Sensor_id)별로 ```PredictionResult```스트림을 생성합니다.
8. **Stream-Predictor** 생성된 ```PredictionResult```스트림을 **Kafka Broker**의 ```KAFKA_SINK_TOPIC```에 전송합니다.
9. **Kafka Broker**는 ```KAFKA_SINK_TOPIC```에 전송된 ```PredictionResult```스트림을 **Prediction-Result-SSE-Server**에 전달합니다.
10. **Prediction-Result-SSE-Server**는 수신한 ```PredictionResult```스트림을 Server-Sent Events로 **(외부) Dashboard**에 전송합니다.
11. **Prediction-Result-SSE-Server**는 또한 Feature_id(Sensor_id) 별로 가장 최근 **Dashboard**에 전송한 ```PredictionResult```스트림을 캐싱하고 있다가 **Dashboard**가 동기적으로 조회했을 때 다시 전달합니다.<br>
<b>※Note: Prediction-Result-SSE-Server는 현재 Server-Sent Events를 제공받는 Client가 존재할 때만 ```PredictionResult```를 수신하고 캐싱합니다.</b>

## Deployment Diagram
- 예상되는 Deployment Diagram은 다음과 같습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/integration/deployment_diagram.png?raw=true" >
</div>

- 단일 도커 호스트에 모든 서비스를 배포한다고 가정합니다.
- ```Zookeeper```, ```Kafka Broker```, ```Kafka Connect```는 <b>'kafka'</b>이름을 가진 별도의 Bridge Network를 사용합니다. 또한 외부 접근을 위해 필요한 호스트 포트를 각각 포트 바인딩 합니다.
- ```MySQL```은 기본 네트워크인 <b>docker0</b>를 사용합니다.
- ```Stream-Predictor```와 ```Prediction-Result-SSE-Server```는 각각 <b>'Host'네트워크</b>를 사용합니다.
- ```Kafka Connect```에 데이터 소스 등록 명령은 REST API를 통해 이루어지지만 REST API를 통해 connector등록 정보도 조회가 가능합니다. 즉 REST API 호출로```MySQL``` 계정 정보를 노출시킬 수 있기 때문에 Host와 8083:38083 포트를 바인딩 하지만 실행할 때 Advertised Listener를 localhost로부터 localhost:38083 인터페이스로 접근한 요청만 응답합니다.
- ```Kafka Connect```는 3306포트를 통해 MySQL ```SensorData```를 인출합니다.
- ```(외부) MLOps System```은 9092포트를 통해 Broker에 변경된 ```ModelContext```를 전달합니다.
- ```(외부) Dashboard```는 5000포트를 통해 ```Prediction-Result-SSE-Server``` 서비스를 이용합니다.