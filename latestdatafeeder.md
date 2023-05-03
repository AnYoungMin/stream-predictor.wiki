# LatestDataFeeder
※구현 모듈명: predictor.src.stream_pipeline.data_source.LatestDataFeeder<br>
※ _Note: <b>LatestDataFeeder</b>는 data source의 기능과 유사하여 stream_pipeline컴포넌트에 위치합니다._(향후 리팩토링 요망)
## 주요 기능
- Data Source에서 설정값 ```num_fetch_data```만큼의 데이터를 패치하고 파이프라인에 공급합니다.
- 해당 동작의 목적은 파이프라인 갱신 직후 실시간 스트림이 들어오기 전에 최신 데이터로 예측값을 생성하기 위함입니다.


## Class 소개
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class-latestdatafeederpng.png?raw=true" >
</div>

- <b>Latest Data Feeding Activity</b>는 다음과 같이 동작합니다.

<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/activity/predictor-activity-latest.png?raw=true" >
</div>