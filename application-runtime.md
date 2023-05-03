# Application Runtime

## Main vs App (SoC)
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/predictor-soc.png?raw=true" >
</div>

- ```Main```과 ```App```은 <b>관심사 분리(Separation of Concerns)</b>되어있습니다.
- ```Main``` : ```Main```은 애플리케이션 드라이버로 현재 설정 논리, 팩토리 Specialization, 의존성 주입, 동시성 태스크 생성을 담당합니다. 현재 aiokafka기반 product를 생성하는 ```predictor.src.aiokafka_agent_main.py```이 존재합니다. (향후 Dependancy Injector 사용 리팩토링 요망)
- ```App``` : 현재 파이썬 [Asyncio](https://docs.python.org/ko/3/library/asyncio.html)를 사용하여 여러 비동기 로직이 <b>단일 스레드의 단일 이벤트 루프</b>에서 수행됩니다.
- ```Main```-> ```App```의 EntryPoint는 두 가지로 ```AsyncSubscriber```의 Context Renewal subscribe와 ```Pipeline```의 ```activate```기반 Data Stream Subscribe입니다. 이 태스크들 역시 동일한 이벤트 루프에 다양한 태스크를 생성합니다.
- 현재 Faust계열에서 단일 이벤트 루프 사용환경에서 일부 태스크가 스케쥴 받지 못하는 구현 오류로 동작하지 않습니다.
