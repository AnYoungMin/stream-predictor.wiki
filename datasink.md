# DataSink
※구현 모듈명: predictor.src.stream_pipeline.data_sink
## 주요 기능
- 파이프라인을 거쳐 나온 PredictionResult 스트림을 Sink Kafka Topic으로 전송합니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/predictor-datasink-diagram.png?raw=true" width="700" >
</div>


## Class 소개
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class-datasink.png?raw=true" >
</div>


- _```AgentBasedDataSink```_: 상속된 _```LeafFilter```_ 에 내장된 _```Agent```_ 로 ```PredictionResult```를 수신하고 output_pipe를 sink_pipe로서 결과를 전달합니다. <b>AgentBasedDataSink의 Data Processing Activity</b>는 다음과 같습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/activity/predictor-activity-datasink.png?raw=true" >
</div>