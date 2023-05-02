# ContextRenewalEventHandler
※구현 모듈명: predictor.src.model_context.renewal_event.ContextRenewalEventHandler
## 주요 기능
- 호출되면 ContextRepository에 ModelContext를 저장하도록 합니다.
- 저장 후에 PipelineManager에게 해당 Context로 Pipeline을 갱신하도록 합니다.
- Pipeline이 갱신되면 최신 데이터를 파이프라인으로 읽어오도록 합니다.


## Class 소개
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class-contextrenewaleventhandler.png?raw=true" >
</div>

- 파이썬 __call__을 이용하여 Callable Object로 구현하였습니다.