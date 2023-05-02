# Pipe
※구현 모듈명: predictor.src.stream_pipeline.pipe
## 주요 기능
- [파이프 필터 패턴](https://learn.microsoft.com/ko-kr/azure/architecture/patterns/pipes-and-filters)에서 파이프의 역할을 추상적으로 담당합니다.
- 즉 필터에 공급할 스트림 데이터를 전달하고, 필터에서 나온 스트림 데이터를 전달합니다.


## Class 소개
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class-pipe.png?raw=true" >
</div>

- ```FaustChannelWrapperPipe```: <del>[Faust](https://faust.readthedocs.io/en/latest/) 패키지의 [FaustChannel](https://faust.readthedocs.io/en/latest/userguide/channels.html#channels)를 이용한 프로그램 내부 메시지 전달을 위한 Wrapper Pipe 입니다. Broker에 의존하지 않고 RPC나 인메모리로 데이터를 전달합니다. </del> 하지만 현재 Faust 계열은 데드락이 발생하는 구현 오류로 동작하지 않습니다.
- ```FaustTopicWrapperPipe```: <del>[Faust](https://faust.readthedocs.io/en/latest/) 패키지의 [FaustTopic](https://faust.readthedocs.io/en/latest/userguide/channels.html#topics)를 이용한 Wrapper Pipe 입니다. </del> 하지만 현재 Faust 계열은 데드락이 발생하는 구현 오류로 동작하지 않습니다.
- ```AioKafkaPipe```: AioKafkaAgent를 위한 구체적 Pipe입니다. AioKafkaAgent가 Consumer와 Producer를 가지고 있기 때문에 AioKafkaPipe는 단지 토픽 이름만 보관하도록 구현되었습니다.