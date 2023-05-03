# Pipeline & Message
※구현 모듈명: predictor.src.stream_pipeline.pipeline, predictor.src.stream_pipeline.message

## 주요 기능
- DataSource부터 전처리, 예측, 후처리 필터 및 데이터 싱크까지 데이터 스트림의 흐름을 관리합니다.
- <b>Data Feeder</b>는 _```DataSource```_ 로 실제 Source Topic을 손상시키지 않고 latest 데이터를 메시지 큐에 publish하기 위해서 존재한다.
- 현재 시계열 예측을 위해 전처리는 minmax scaling, timesereis windowing, missing value replacing를 진행하고 있습니다.
- 후처리에는 timeseries minmax descaling이 존재합니다.
- Pipeline 내의 Filter끼리 주고받는 메시지 포맷은 ```message```모듈에 미리 정의되어 있으며 Kafka Broker를 사용하는 AioKafkaAgent기반 Pipeline은 Json 직렬화된 포맷으로 메시지가 전달됩니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/predictor-pipeline-diagram.png?raw=true" >
</div>

## Class 소개
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class-message.png?raw=true" >
</div>

- ```SensorData``` : 외부 데이터 소스로부터 읽어오는 데이터 포맷입니다. 파이프라인에 흘러들어갈 메시지 값 검증에도 사용됩니다.
- ```PointOfTimeSeries``` : 본격적으로 파이프라인에서 데이터를 처리하기 위해 _```DataSource```_ 로부터 Forwarding된 메시지 포맷입니다.<br>
<b>※Note: ```PointOfTimeSeries.feature_id```는 ```SensorData.ss_id```와 동일한 엔티티 식별자이며 편의를 위해 string 타입으로 변환되었습니다.</b>
- ```TimeSeries``` : 구성된 시계열 데이터로 <b>프로젝트 요구사항에 따라 모든 변수의 Timestamp가 동일합니다.</b>
- ```UnivariateVariable``` : 단변량 시계열데이터를 나타내어 ```TimeSeries```에 포함됩니다. ```UnivariateVariable.id```는 ```PointOfTimeSeries.feature_id```와 동일합니다.
- ```PredictionResult``` : 예측된 결과를 내보내기 위한 데이터 포맷입니다. 현재 통합 프로젝트에서 ```PredictionResult.y_hat``` 변수는 단변량이라고 가정되었습니다.