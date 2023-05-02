# ContextRepository
※구현 모듈명: predictor.src.model_context.repository
## 주요 기능
- ModelContext를 저장합니다.
- <del>feature id를 통해 ModelContext를 조회합니다.</del>(현재 해당 기능 요청 클라이언트 없음)


## Class 소개
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class-contextrepository.png?raw=true" >
</div>

- ```CachedFileContextRepository```:  Context를 파일로 저장하고 주기억장치에도 캐싱합니다.
- ```ContextFileSaver```: 파일시스템에 pickle로 직렬화된 Context 파일을 저장하여 영속성을 제공합니다.
- ```ContextCache```: Singleton으로 변수에 Context를 저장하여 캐싱하고 있지만 현재 이용하는 클라이언트가 없습니다.(향후 제거 요망)
- <b>CachedFileContextRepository의 Save Activity</b>는 다음과 같이 동작합니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/activity/predictor-activity-save.png?raw=true" >
</div>