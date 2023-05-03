# DataSource
※구현 모듈명: predictor.src.stream_pipeline.data_source
## 주요 기능
- LeafFilter의 일종으로 Source Kafka Topic로부터 Sensor Data를 읽어옵니다.
- Sensor Data 스트림 입력값마다 필요로하는 파이프라인들에게 Forwarding시켜줍니다.
- Sensor Data를 데이터 프로세싱하기 위해 PointOfTimeSeries로 변환하는 Facade 역할도 수행합니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/predictor-datasource-diagram.png?raw=true" width="700">
</div>

## Class 소개
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class-datasource.png?raw=true" >
</div>

- _```AgentBasedDataSource```_: 상속된 _```LeafFilter```_ 에 내장된 _```Agent```_ 로 ```SensorData```를 수집하고 검증 및 변환합니다. 변환된 ```PointOfTimeSeries```는 해당 feature_id에 따라 그 데이터를 필요로 하는 Pipeline으로 Forwarding합니다. <b>AgentBasedDataSource의 Data Processing Activity</b>는 다음과 같습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/activity/predictor-activity-agentbaseddatasource.png?raw=true" >
</div>