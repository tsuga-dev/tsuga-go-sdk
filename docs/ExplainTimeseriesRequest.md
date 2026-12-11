# ExplainTimeseriesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TimeRange** | [**InputV2TimeRange**](InputV2TimeRange.md) |  | 
**Queries** | [**[]InputAggregationQuery**](InputAggregationQuery.md) | Aggregations that may be combined together in the same query. Each item is referenced from &#x60;formula&#x60; as q1, q2, and so on, in submission order. For dataSource \&quot;metrics\&quot;, each aggregate&#39;s &#x60;field&#x60; is the metric name, not an attribute; to count distinct values of an attribute use unique-count with field \&quot;&lt;metricName&gt;.context.&lt;attribute&gt;\&quot; (e.g. \&quot;system.cpu.utilization.context.host.name\&quot;). | 
**DataSource** | **string** | Telemetry source queried by this aggregation: &#x60;logs&#x60;, &#x60;metrics&#x60;, or &#x60;traces&#x60;. | 
**Formula** | Pointer to **string** | Formula referencing query outputs, such as &#x60;q1 + q2&#x60;, to compute derived results. Defaults to &#x60;q1&#x60;. Formulas may reference only submitted queries (&#x60;q1&#x60; through &#x60;qN&#x60;); undefined query references return 400. Only &#x60;+&#x60;, &#x60;-&#x60;, &#x60;*&#x60;, &#x60;/&#x60; and parentheses over query references and numbers are supported, with no functions such as &#x60;max()&#x60;. | [optional] 
**AggregationWindow** | **string** | Time bucket size, such as 10s, 1m or 1h. Choose a window that produces at most 1000 buckets. | 
**IncludeOtherValues** | Pointer to **bool** | Include comparison curves for other returned values of each finding attribute. Defaults to false. | [optional] 
**IncludeSeasonality** | Pointer to **bool** | Also compare with the same query one hour and one day earlier. Defaults to false. A comparison failure does not discard the attribute findings. | [optional] 

## Methods

### NewExplainTimeseriesRequest

`func NewExplainTimeseriesRequest(timeRange InputV2TimeRange, queries []InputAggregationQuery, dataSource string, aggregationWindow string, ) *ExplainTimeseriesRequest`

NewExplainTimeseriesRequest instantiates a new ExplainTimeseriesRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExplainTimeseriesRequestWithDefaults

`func NewExplainTimeseriesRequestWithDefaults() *ExplainTimeseriesRequest`

NewExplainTimeseriesRequestWithDefaults instantiates a new ExplainTimeseriesRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTimeRange

`func (o *ExplainTimeseriesRequest) GetTimeRange() InputV2TimeRange`

GetTimeRange returns the TimeRange field if non-nil, zero value otherwise.

### GetTimeRangeOk

`func (o *ExplainTimeseriesRequest) GetTimeRangeOk() (*InputV2TimeRange, bool)`

GetTimeRangeOk returns a tuple with the TimeRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeRange

`func (o *ExplainTimeseriesRequest) SetTimeRange(v InputV2TimeRange)`

SetTimeRange sets TimeRange field to given value.


### GetQueries

`func (o *ExplainTimeseriesRequest) GetQueries() []InputAggregationQuery`

GetQueries returns the Queries field if non-nil, zero value otherwise.

### GetQueriesOk

`func (o *ExplainTimeseriesRequest) GetQueriesOk() (*[]InputAggregationQuery, bool)`

GetQueriesOk returns a tuple with the Queries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueries

`func (o *ExplainTimeseriesRequest) SetQueries(v []InputAggregationQuery)`

SetQueries sets Queries field to given value.


### GetDataSource

`func (o *ExplainTimeseriesRequest) GetDataSource() string`

GetDataSource returns the DataSource field if non-nil, zero value otherwise.

### GetDataSourceOk

`func (o *ExplainTimeseriesRequest) GetDataSourceOk() (*string, bool)`

GetDataSourceOk returns a tuple with the DataSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDataSource

`func (o *ExplainTimeseriesRequest) SetDataSource(v string)`

SetDataSource sets DataSource field to given value.


### GetFormula

`func (o *ExplainTimeseriesRequest) GetFormula() string`

GetFormula returns the Formula field if non-nil, zero value otherwise.

### GetFormulaOk

`func (o *ExplainTimeseriesRequest) GetFormulaOk() (*string, bool)`

GetFormulaOk returns a tuple with the Formula field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormula

`func (o *ExplainTimeseriesRequest) SetFormula(v string)`

SetFormula sets Formula field to given value.

### HasFormula

`func (o *ExplainTimeseriesRequest) HasFormula() bool`

HasFormula returns a boolean if a field has been set.

### GetAggregationWindow

`func (o *ExplainTimeseriesRequest) GetAggregationWindow() string`

GetAggregationWindow returns the AggregationWindow field if non-nil, zero value otherwise.

### GetAggregationWindowOk

`func (o *ExplainTimeseriesRequest) GetAggregationWindowOk() (*string, bool)`

GetAggregationWindowOk returns a tuple with the AggregationWindow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAggregationWindow

`func (o *ExplainTimeseriesRequest) SetAggregationWindow(v string)`

SetAggregationWindow sets AggregationWindow field to given value.


### GetIncludeOtherValues

`func (o *ExplainTimeseriesRequest) GetIncludeOtherValues() bool`

GetIncludeOtherValues returns the IncludeOtherValues field if non-nil, zero value otherwise.

### GetIncludeOtherValuesOk

`func (o *ExplainTimeseriesRequest) GetIncludeOtherValuesOk() (*bool, bool)`

GetIncludeOtherValuesOk returns a tuple with the IncludeOtherValues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeOtherValues

`func (o *ExplainTimeseriesRequest) SetIncludeOtherValues(v bool)`

SetIncludeOtherValues sets IncludeOtherValues field to given value.

### HasIncludeOtherValues

`func (o *ExplainTimeseriesRequest) HasIncludeOtherValues() bool`

HasIncludeOtherValues returns a boolean if a field has been set.

### GetIncludeSeasonality

`func (o *ExplainTimeseriesRequest) GetIncludeSeasonality() bool`

GetIncludeSeasonality returns the IncludeSeasonality field if non-nil, zero value otherwise.

### GetIncludeSeasonalityOk

`func (o *ExplainTimeseriesRequest) GetIncludeSeasonalityOk() (*bool, bool)`

GetIncludeSeasonalityOk returns a tuple with the IncludeSeasonality field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeSeasonality

`func (o *ExplainTimeseriesRequest) SetIncludeSeasonality(v bool)`

SetIncludeSeasonality sets IncludeSeasonality field to given value.

### HasIncludeSeasonality

`func (o *ExplainTimeseriesRequest) HasIncludeSeasonality() bool`

HasIncludeSeasonality returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


