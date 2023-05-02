# AsyncSubscriber
※구현 모듈명: predictor.src.model_context.subscriber
## 주요 기능
- 비동기적으로 <b>Model Context Renewal Event</b>를 수신하고 생성할 때 제공된 콜백을 호출합니다.


## Class 소개
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class-asyncsubscriber.png?raw=true" >
</div>

- ```AsyncKafkaSubscriber```: [aiokafka](https://aiokafka.readthedocs.io/en/stable/) 패키지를 사용하여 Kafka Broker로부터 특정 토픽 파티션을 subscribe합니다. 수신 메시지 값은 직렬화된 JSON Format이고 모듈에 내장된 [CustomJSONDecoder](https://github.com/AnYoungMin/stream-predictor/blob/master/predictor/src/model_context/subscriber/custom_decoder.py)를 이용해 ModelContext로 변환합니다.