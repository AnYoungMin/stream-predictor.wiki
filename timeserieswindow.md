# TimeSeriesWindow
※구현 모듈명: predictor.src.stream_pipeline.time_series_window
## 주요 기능
- PointOfTimeSeries를 추가하면서 Sliding Window로 TimeSeries를 생성합니다.

## Class 소개
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class-timeserieswindow.png?raw=true">
</div>

- ```SortedListBasedTimeSeriesWindow```: 각 Feature_id별 Window를 파이썬 List로 구현하였습니다. 도착한 ```PointOfTimeSeries```를 Window리스트에 추가하고 ```TimeSeries```생성 조건을 만족하면 ```SortedListBasedTimeSeriesCreator```에게 ```TimeSeries```생성을 위임합니다.  <b>SortedListBasedTimeSeriesWindow를 사용하는 TimeSeriesWindowingFilter의 Data Processing Activity</b>는 다음과 같습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/activity/predictor-activity-windowingfilter.png?raw=true">
</div>

- ```SortedListBasedTimeSeriesCreator```: TimeSeries생성 조건을 만족한 Window로부터 ```TimeSeries```를 생성합니다. <b>SortedListBasedTimeSeriesCreator의 TimeSeries생성 Activity</b>는 다음과 같습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/activity/predictor-activity-windowcreator.png?raw=true">
</div>