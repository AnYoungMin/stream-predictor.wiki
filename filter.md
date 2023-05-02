# Filter
※구현 모듈명: predictor.src.stream_pipeline.filter
## 주요 기능
- [파이프 필터 패턴](https://learn.microsoft.com/ko-kr/azure/architecture/patterns/pipes-and-filters)에서 필터를 담당합니다.
- 이 프로젝트에서 Filter는 Agent의 Wrapper로서 데이터 스트림 처리 작업을 Agent에 위임합니다.
- Filter는 Agent가 수행하는 데이터 프로세싱 외에 Filter간 논리적 결합을 제공합니다.
- 또한 특정 데이터 프로세싱 작업에 특화된 자식 Filter들이 구현되어있습니다.

## Class 소개
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/class/predictor-class-filter.png?raw=true" >
</div>

- _```Filter```_: Component, _```LeafFilter```_: Leaf, ```SequentialFilterGroup```: Composite 에 해당하는 <b>[Composite Pattern](https://refactoring.guru/design-patterns/composite)입니다.
- ```SequentailFilterGroup```: _```LeafFilter```_ 또는 SequentialFilterGroup을 Sequential하게 Composite한 객체입니다. 해당 컨셉을 위해 _```Filter```_ 를 ```add```할 경우 추가된 _```Filter```_ 의 input_pipe를 기존 Composite된 필터의 output_pipe로 연결시킵니다.
- _```LeafFilter```_ : Filter Composite의 최말단으로 Agent Wrapper로서 기능하기 위해 존재하며, abstract method _```create_agent```_ 를 반드시 상속하여 오버라이딩해야합니다. 이를 통해 특정 데이터 처리 기능을 수행하는 여러 LeafFilter들이 존재합니다.
- _```DataSource```_ : _```LeafFilter```_ 의 특별한 자식 추상 클래스로서 Source Kafka Topic으로부터 파이프라인으로 데이터를 불러들여오는 <b>Facade</b>역할의 필터입니다.
- _```DataSink```_ : _```LeafFilter```_ 의 특별한 자식 추상 클래스로서 Sink Kafka Topic로 파이프라인 스트림을 마친 데이터를 넘기는 필터입니다.
- ```PointOfTSMinmaxScalingFilter``` (```PointOfTimeSeries```->```PointOfTimeSeries```): _```DataSource```_ 로부터 ```PointOfTimeSeries```데이터를 받아 해당 feature_id에 맞는 MinMaxScaling 을 수행합니다. 스케일링된 데이터 역시 ```PointOfTimeSeries``` 이며 ```TimeSeriesWindowingFilter``` 로 처리된 데이터를 넘겨줍니다. <b>PointOfTSMinmaxScalingFilter의 Data Processing Activity</b> 는 다음과 같습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/activity/predictor-activity-minmaxscaling.png?raw=true" >
</div>

- ```TimeSeriesWindowingFilter``` (```PointOfTimeSeries``` -> ```Optional[TimeSeries]```) ```PointOfTSMinMaxScalingFilter``` 로부터 스케일된 ```PointOfTimeSeries```데이터를 받고 _```TimeSeriesWindow```_ 에 추가합니다. 이때 만약 _```TimeSeriesWindow```_가 새로운 ```TimeSeries```를 반환한다면 이를 ```TimeSeriesMissingValueReplacingFilter```로 전달합니다. <b>SortedListBasedTimeSeriesWindow를 사용하는 TimeSeriesWindowingFilter의 Data Processing Activity</b>는 다음과 같습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/activity/predictor-activity-windowingfilter.png?raw=true" >
</div>


- ```TimeSeriesMissingValueReplacingFilter``` (```TimeSeries``` -> ```TimeSeries```) 구성된 ```TimeSeries```내에 존재하는 Missing Value를 Pipeline Builder에서 생성한 Replacing Map에 따라 각 Feature_id별로 대체하고 MissingValue를 대체한 ```TimeSeries```를 ```TimeSeriesPredictionFilter```로 보냅니다. <b>TimeSeriesMissingValueReplacingFilter의 Data Processing Activity</b>는 다음과 같습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/activity/predictor-activity-missingvalue.png?raw=true" >
</div>

- ```TimeSeriesPredictionFilter``` (```TimeSeries``` -> ```PredictionResult```) ```TimeSeries``` 데이터를 ```Pytorch.Tensor```로 변환하고 해당 Pytorch모델에 전파하여 예측값 y_hat을 생성합니다. y_hat과 입력된 ```TimeSeries```를 조합하여 ```PredictionResult```를 생성하고 ```TimeSeriesMinmaxDescalingFilter```로 보냅니다. <b>TimeSeriesPredictionFilter의 Data Processing Activity</b>는 다음과 같습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/activity/predictor-activity-predictionfilter.png?raw=true" >
</div>

- ```TimeSeriesMinmaxDescalingFilter``` (```PredictionResult``` -> ```PredictionResult```) ```PredictionResult```의 입력 변수 x_i 들과 목표 변수 y_hat이 minmax스케일링되었다면 다시 descaling하여 Origin Scale로 역변환합니다. 이 과정이 끝난 ```PredictionResult```를 _```DataSink```_ 로 보냅니다. <b>TimeSeriesMinmaxDescalingFilter의 Data Processing Activity</b>는 다음과 같습니다.
<div align="center">
  <img src="https://github.com/AnYoungMin/stream-predictor/blob/master/docs/image/activity/predictor-activity-descaling.png?raw=true" >
</div>

