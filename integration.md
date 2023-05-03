# Integration with Real-time Data Stream Prediction Service
- 다음 항목에서는 시계열 데이터 스트림 예측을 제공하는 서비스 통합 운용 및 관리 방안 예시에 대해 서술합니다.

## Service 구성
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/integration/integration.png?raw=true">
</div>

- ```(외부) MLOps System``` : 실시간 데이터 예측을 원하는 모델 정보를 제공합니다.
- ```MySQL DBMS``` : ```SensorData``` 스키마와 동일한 sensor data 테이블을 가지고 있는 데이터베이스 관리 시스템입니다. 이미 존재한다고 가정합니다.
- ```Kafka Broker``` : 모델 갱신 정보와, 센서 데이터 스트림, 예측 결과 등을 전달하는 메시지 브로커입니다.
- ```Kafka Connect``` : ```MySQL DBMS```로부터 ```SensorData```를 ```Kafka Broker```로 인출하는 역할을 합니다. REST API로 제어할 수 있습니다.
- ```Stream-Predictor``` : ```(외부) MLOps System```으로부터 모델 정보인 ```ModelContext```를 받아 예측 스트림을 생성할 파이프라인을 형성하고, ```SensorData``` 스트림을 받아 ```PredictionResult``` 스트림을 ```Kafka Broker```의 ```KAFKA_SINK_TOPIC```으로 내보냅니다.
- ```Prediction-Result-SSE-Server``` : ```Stream-Predictor```가 생성한 ```PredictionResult```를 ```Kafka Broker```의 ```KAFKA_SINK_TOPIC```으로 전달받아 ```(외부) Dashboard```에게 스트림을 전달하고, Feature_id(Sensor_id) 별 가장 최신 예측 결과를 캐싱했다가 ```(외부) Dashboard```가 동기적으로 조회하면 전달합니다.
- ```(외부) Dashboard``` : ```PredictionResult```를 스트림이나 최신 동기식 조회로 받은 후 사용자에게 보여줍니다.

## Deployment Diagram
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/integration/deployment_diagram.png?raw=true">
</div>

- 단일 호스트에 설치된 Docker Host에 모두 컨테이너로 배포한다고 가정합니다.
- ```Zookeeper```, ```Kafka Broker```, ```Kafka Connect```는 <b>'kafka' bridge 네트워크</b>를 만들어서 사용합니다.
- ```MySQL```은 기본 <b>'docker0' bridge</b>를 사용합니다.
- ```Stream-Predictor```와 ```Prediction-Result-SSE-Server```는 <b>'Host' 네트워크</b>를 사용합니다.
- ```(외부) MLOps System```은 호스트의 9092포트 또는 9092로 포워딩된 외부 접근 가능한 포트로 ```Kafka Broker```에게 ```ModelContext```메시지를 전달합니다.
- ```(외부) Dashboard```는 호스트의 5000포트 또는 5000으로 포워딩된 외부 접근 가능한 포트로 ```Prediction-Result-SSE-Server```의 서비스를 사용합니다.
- ```Kafka Connect```는 호스트의 38083포트와 바인딩되었지만 내부적으로 Advertised Listener를 localhost:38083으로 선언하였기 때문에 localhost:38083인터페이스로 접근한 요청만 응답합니다. 이는 등록된 Connector의 데이터베이스 접근 정보(ID, PW)를 REST API로 조회할 수 있기 때문에 외부 접근을 차단하기 위함입니다.
