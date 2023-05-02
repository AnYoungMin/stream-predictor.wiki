# Agent
※구현 모듈명: predictor.src.stream_pipeline.agent
## 주요 기능
- 추상개념인 Input Pipe로부터 데이터를 입력받고, process로 명시한 데이터 처리를 수행한 뒤, 추상개념인 Output Pipe들로 처리된 데이터를 내보냅니다.
- Filter의 주요 기능인 데이터 처리를 위임 받아 수행하는 개체라고 볼 수 있습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/predictor-agent-diagram.png?raw=true" width="300">
</div>

- <b>Agent State</b>는 프로그램이 수행되는 동안 다음과 같이 변화합니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/state/predictor-state-agent.png?raw=true">
</div>

## Class 소개
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class-agent.png?raw=true">
</div>

- ```FaustAgent```: <del>[Faust](https://faust.readthedocs.io/en/latest/) 패키지의 [FaustAgent](https://faust.readthedocs.io/en/latest/userguide/![]()agents.html)를 이용하여 구현 컨셉에 가장 어울리고 확장성 있는 설계의 Agent입니다.</del> 하지만 현재 Faust 계열은 데드락이 발생하는 구현 오류로 동작하지 않습니다.
- ```AioKafkaAgent```: [aiokafka](https://aiokafka.readthedocs.io/en/stable/) 패키지를 사용하여 제너레이터 기반 스트림 처리를 수행하는 Agent 클래스입니다.