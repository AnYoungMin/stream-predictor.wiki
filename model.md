# Model
※모듈명: predictor.src.shared.model
## 주요 기능
- Pytorch 모델 정의를 뜻하며 <u><b>외부 MLOps 시스템과 통합 관리되는 공유라이브러리</b></u>입니다.<br>
<b> ※Note: 이 곳에서 다루는 Model은 Pytorch model 정의 공유 라이브러리를 말합니다. ```ModelContext```내에서 모델의 시그니처를 표현하는 ```Model```클래스와는 다릅니다.</b><br>
<b> ※Note: 현재 ```LSTM```과 ```Regression```모델이 있지만 ```LSTM```모델 서비스만 제공하고 있습니다.</b>
