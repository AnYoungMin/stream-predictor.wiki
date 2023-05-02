# Class Diagram
- 주요 클래스 다이어그램은 다음과 같습니다.
![class-diagram](https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class.png?raw=true)
- _Note: Factory와 util 몇몇 concrete class 등은 제외되었습니다._
- 프로그램은 크게 다음의 두 컴포넌트로 나뉩니다.

# Model Context Renewal Event Processing Component

<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/predictor-modelcontextrenewaleventhandling-diagram.png?raw=true" >
</div>

- 외부 MLOps 시스템으로부터 모델 교체 이벤트를 받아 그에 따른 예측 파이프라인을 형성합니다.
- ContextRepository에 해당 내용을 저장하고 프로그램 재가동 시에 영속성을 제공합니다.
- Model Context는 입력변수 종류와 목표변수 종류, 스케일링 전략, 예측 모델링, 하이퍼파라미터, 학습파라미터값을 담습니다.
- Model Context Renewal Event Processing 관련 클래스 다이어그램은 다음과 같습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class-renewalevent.png?raw=true" >
</div>

- Model Context Renewal Event Processing 관련 시퀀스 다이어그램은 다음과 같습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/sequence/predictor-sequence-contextrenewal.png?raw=true" >
</div>

# Prediction Pipeline Component
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/predictor-predictionpipeline-diagram.png?raw=true" >
</div>

- 데이터 소스로부터 실시간 데이터 스트림을 받아 데이터 싱크에 예측 결과를 전달합니다.
- Prediction Pipeline 관련 클래스 다이어그램은 다음과 같습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class-predictionpipeline.png?raw=true" >
</div>

- Prediction Pipeline 관련 시퀀스 다이어그램은 다음과 같습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/sequence/predictor-sequence-renewpipeline.png?raw=true" >
</div>
