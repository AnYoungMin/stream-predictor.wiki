# ModelContext
※모듈명: predictor.src.shared.context.ModelContext
## 주요 기능
- 모델 교체나 신규 생성 정보를 전달받는 이벤트 메시지 포맷으로 <u><b>외부 MLOps 시스템과 통합 관리되는 공유라이브러리</b></u>입니다.
- 투입된 입력 변수들과 목표 변수 각각 feature_id 정보와 scaling strategy, minmax value 등을 담고 있습니다.
- 또한 ```model``` 공유 라이브러리 내의 어떤 모델을 사용하였는지와, 하이퍼 파라미터 값, 학습된 파라미터 값을 담고있습니다.
- ```model``` 공유 라이브러리는 Pytorch 모델만을 사용합니다.
<b>- ※Note: 현재 ```model```은 ```LSTM```, ```ScalingStrategy```는 minmax만 제공됩니다.</b>
- <b>ModelContext의 state</b>는 다음과 같이 변화합니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/state/predictor-state-context.png?raw=true" >
</div>

## Class 소개
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class-modelcontext.png?raw=true" >
</div>

- ```Variable``` : 모델 생성에 투입된 단일 변수의 feature_id와 scaling여부, scaling 전략과 그 값을 담습니다. 현재 scaling_strategy는 minmax만 지원합니다.
- ```Variabels``` : ```Variable```의 리스트인 ```x```와 단일 ```Variables```인 ```y```를 담습니다.
- ```Model``` : 모델 타입과 하이퍼 파라미터, 그리고 학습된 Pytorch Model의 <b>state_dict</b>를 담습니다.현재 모델은 LSTM만 지원합니다.<br>
<b> ※Note: ```model_type```이 ```LSTM```일 경우, 하이퍼파라미터에 모델 생성자에 담긴 변수 외에, ```seq_len```을 반드시 제공해야합니다.</b>
- ```ModelContext``` : feature_id, ```Variables```, ```Model```을 담습니다.