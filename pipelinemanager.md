# PipelineManager
※구현 모듈명: predictor.src.stream_pipeline.pipeline
## 주요 기능
- feature_id 별로 등록된 파이프라인을 유지합니다.
- 파이프라인 갱신 요청을 받으면 기존 파이프라인을 해제하고, 새로운 파이프라인을 생성해서 교체합니다.
- Data Source에서 각 파이프라인에 흘러보낼 데이터의 Forwarding Rule을 관리합니다.
- <b>renew pipeline sequence</b>는 다음과 같습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/sequence/predictor-sequence-renewpipeline.png?raw=true" >
</div>

## Class 소개
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class-pipelinemanager.png?raw=true" >
</div>

- ```PipelineManager```: 싱글톤으로 앞서 말한 주요 기능을 수행합니다. Pipeline을 유지하고 ContextRenewalEventHandler의 파이프라인 교체 요청을 처리합니다.
- ```PipelineBuilder```: ContextParser로 ModelContext를 ParsedContext로 변환하고 해당 정보로 파이프라인을 형성합니다.
- ```Pipeline```: DataSource로부터 여러 필터, 파이프를 거쳐 DataSink에 이르기까지 예측 스트림 파이프라인을 관리합니다.
- ```ForwardingRule```: 어떤 feature_id의 예측을 위해, 어떤 Source 데이터가 어떤 파이프로 보내져서 스트림을 형성하는지 제어하는 룰 정보를 담는 데이터 클래스입니다.