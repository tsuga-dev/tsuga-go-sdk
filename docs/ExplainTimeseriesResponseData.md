# ExplainTimeseriesResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | **string** | Whether all scheduled attribute analyses completed. Complete does not mean every available attribute was tested; inspect coverage for skipped candidates. | 
**PartialReason** | Pointer to **string** | Reason usable results are incomplete. Absent for a complete analysis. | [optional] 
**ClusterId** | **string** | Resolved telemetry cluster identifier. | 
**DataSource** | **string** | Telemetry source queried by this aggregation: &#x60;logs&#x60;, &#x60;metrics&#x60;, or &#x60;traces&#x60;. | 
**TimeRange** | [**ExplainTimeseriesResponseDataTimeRange**](ExplainTimeseriesResponseDataTimeRange.md) |  | 
**Queries** | [**[]AggregationQuery**](AggregationQuery.md) | Aggregations that may be combined together in the same query. Each item is referenced from &#x60;formula&#x60; as q1, q2, and so on, in submission order. | 
**Formula** | **string** | Effective query reference or formula whose curve was analyzed. | 
**AggregationWindow** | **string** | Effective time bucket size. | 
**Timestamps** | **[]int32** | Shared ascending bucket timestamps in Unix milliseconds. Every value array aligns with this axis. | 
**Target** | **[]float32** | Aggregated values aligned index by index with &#x60;timestamps&#x60;. A missing or non-finite value is null. Values use the unit of the query or formula. | 
**Findings** | [**[]ExplainTimeseriesResponseDataFindingsInner**](ExplainTimeseriesResponseDataFindingsInner.md) | Strongest attribute/value findings first, each with its comparison curve. Empty means no finding was returned among the attributes tested; inspect status and coverage before drawing conclusions. | 
**Coverage** | [**ExplainTimeseriesResponseDataCoverage**](ExplainTimeseriesResponseDataCoverage.md) |  | 
**OtherValues** | Pointer to [**[]ExplainTimeseriesResponseDataOtherValuesInner**](ExplainTimeseriesResponseDataOtherValuesInner.md) | Other returned values of the finding attributes, for comparison. These are context, not ranked findings. Only present when requested. | [optional] 
**Seasonality** | Pointer to [**ExplainTimeseriesResponseDataSeasonality**](ExplainTimeseriesResponseDataSeasonality.md) |  | [optional] 

## Methods

### NewExplainTimeseriesResponseData

`func NewExplainTimeseriesResponseData(status string, clusterId string, dataSource string, timeRange ExplainTimeseriesResponseDataTimeRange, queries []AggregationQuery, formula string, aggregationWindow string, timestamps []int32, target []*float32, findings []ExplainTimeseriesResponseDataFindingsInner, coverage ExplainTimeseriesResponseDataCoverage, ) *ExplainTimeseriesResponseData`

NewExplainTimeseriesResponseData instantiates a new ExplainTimeseriesResponseData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExplainTimeseriesResponseDataWithDefaults

`func NewExplainTimeseriesResponseDataWithDefaults() *ExplainTimeseriesResponseData`

NewExplainTimeseriesResponseDataWithDefaults instantiates a new ExplainTimeseriesResponseData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *ExplainTimeseriesResponseData) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ExplainTimeseriesResponseData) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ExplainTimeseriesResponseData) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetPartialReason

`func (o *ExplainTimeseriesResponseData) GetPartialReason() string`

GetPartialReason returns the PartialReason field if non-nil, zero value otherwise.

### GetPartialReasonOk

`func (o *ExplainTimeseriesResponseData) GetPartialReasonOk() (*string, bool)`

GetPartialReasonOk returns a tuple with the PartialReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPartialReason

`func (o *ExplainTimeseriesResponseData) SetPartialReason(v string)`

SetPartialReason sets PartialReason field to given value.

### HasPartialReason

`func (o *ExplainTimeseriesResponseData) HasPartialReason() bool`

HasPartialReason returns a boolean if a field has been set.

### GetClusterId

`func (o *ExplainTimeseriesResponseData) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *ExplainTimeseriesResponseData) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *ExplainTimeseriesResponseData) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### GetDataSource

`func (o *ExplainTimeseriesResponseData) GetDataSource() string`

GetDataSource returns the DataSource field if non-nil, zero value otherwise.

### GetDataSourceOk

`func (o *ExplainTimeseriesResponseData) GetDataSourceOk() (*string, bool)`

GetDataSourceOk returns a tuple with the DataSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDataSource

`func (o *ExplainTimeseriesResponseData) SetDataSource(v string)`

SetDataSource sets DataSource field to given value.


### GetTimeRange

`func (o *ExplainTimeseriesResponseData) GetTimeRange() ExplainTimeseriesResponseDataTimeRange`

GetTimeRange returns the TimeRange field if non-nil, zero value otherwise.

### GetTimeRangeOk

`func (o *ExplainTimeseriesResponseData) GetTimeRangeOk() (*ExplainTimeseriesResponseDataTimeRange, bool)`

GetTimeRangeOk returns a tuple with the TimeRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeRange

`func (o *ExplainTimeseriesResponseData) SetTimeRange(v ExplainTimeseriesResponseDataTimeRange)`

SetTimeRange sets TimeRange field to given value.


### GetQueries

`func (o *ExplainTimeseriesResponseData) GetQueries() []AggregationQuery`

GetQueries returns the Queries field if non-nil, zero value otherwise.

### GetQueriesOk

`func (o *ExplainTimeseriesResponseData) GetQueriesOk() (*[]AggregationQuery, bool)`

GetQueriesOk returns a tuple with the Queries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueries

`func (o *ExplainTimeseriesResponseData) SetQueries(v []AggregationQuery)`

SetQueries sets Queries field to given value.


### GetFormula

`func (o *ExplainTimeseriesResponseData) GetFormula() string`

GetFormula returns the Formula field if non-nil, zero value otherwise.

### GetFormulaOk

`func (o *ExplainTimeseriesResponseData) GetFormulaOk() (*string, bool)`

GetFormulaOk returns a tuple with the Formula field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormula

`func (o *ExplainTimeseriesResponseData) SetFormula(v string)`

SetFormula sets Formula field to given value.


### GetAggregationWindow

`func (o *ExplainTimeseriesResponseData) GetAggregationWindow() string`

GetAggregationWindow returns the AggregationWindow field if non-nil, zero value otherwise.

### GetAggregationWindowOk

`func (o *ExplainTimeseriesResponseData) GetAggregationWindowOk() (*string, bool)`

GetAggregationWindowOk returns a tuple with the AggregationWindow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAggregationWindow

`func (o *ExplainTimeseriesResponseData) SetAggregationWindow(v string)`

SetAggregationWindow sets AggregationWindow field to given value.


### GetTimestamps

`func (o *ExplainTimeseriesResponseData) GetTimestamps() []int32`

GetTimestamps returns the Timestamps field if non-nil, zero value otherwise.

### GetTimestampsOk

`func (o *ExplainTimeseriesResponseData) GetTimestampsOk() (*[]int32, bool)`

GetTimestampsOk returns a tuple with the Timestamps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamps

`func (o *ExplainTimeseriesResponseData) SetTimestamps(v []int32)`

SetTimestamps sets Timestamps field to given value.


### GetTarget

`func (o *ExplainTimeseriesResponseData) GetTarget() []*float32`

GetTarget returns the Target field if non-nil, zero value otherwise.

### GetTargetOk

`func (o *ExplainTimeseriesResponseData) GetTargetOk() (*[]*float32, bool)`

GetTargetOk returns a tuple with the Target field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTarget

`func (o *ExplainTimeseriesResponseData) SetTarget(v []*float32)`

SetTarget sets Target field to given value.


### GetFindings

`func (o *ExplainTimeseriesResponseData) GetFindings() []ExplainTimeseriesResponseDataFindingsInner`

GetFindings returns the Findings field if non-nil, zero value otherwise.

### GetFindingsOk

`func (o *ExplainTimeseriesResponseData) GetFindingsOk() (*[]ExplainTimeseriesResponseDataFindingsInner, bool)`

GetFindingsOk returns a tuple with the Findings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFindings

`func (o *ExplainTimeseriesResponseData) SetFindings(v []ExplainTimeseriesResponseDataFindingsInner)`

SetFindings sets Findings field to given value.


### GetCoverage

`func (o *ExplainTimeseriesResponseData) GetCoverage() ExplainTimeseriesResponseDataCoverage`

GetCoverage returns the Coverage field if non-nil, zero value otherwise.

### GetCoverageOk

`func (o *ExplainTimeseriesResponseData) GetCoverageOk() (*ExplainTimeseriesResponseDataCoverage, bool)`

GetCoverageOk returns a tuple with the Coverage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCoverage

`func (o *ExplainTimeseriesResponseData) SetCoverage(v ExplainTimeseriesResponseDataCoverage)`

SetCoverage sets Coverage field to given value.


### GetOtherValues

`func (o *ExplainTimeseriesResponseData) GetOtherValues() []ExplainTimeseriesResponseDataOtherValuesInner`

GetOtherValues returns the OtherValues field if non-nil, zero value otherwise.

### GetOtherValuesOk

`func (o *ExplainTimeseriesResponseData) GetOtherValuesOk() (*[]ExplainTimeseriesResponseDataOtherValuesInner, bool)`

GetOtherValuesOk returns a tuple with the OtherValues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOtherValues

`func (o *ExplainTimeseriesResponseData) SetOtherValues(v []ExplainTimeseriesResponseDataOtherValuesInner)`

SetOtherValues sets OtherValues field to given value.

### HasOtherValues

`func (o *ExplainTimeseriesResponseData) HasOtherValues() bool`

HasOtherValues returns a boolean if a field has been set.

### GetSeasonality

`func (o *ExplainTimeseriesResponseData) GetSeasonality() ExplainTimeseriesResponseDataSeasonality`

GetSeasonality returns the Seasonality field if non-nil, zero value otherwise.

### GetSeasonalityOk

`func (o *ExplainTimeseriesResponseData) GetSeasonalityOk() (*ExplainTimeseriesResponseDataSeasonality, bool)`

GetSeasonalityOk returns a tuple with the Seasonality field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeasonality

`func (o *ExplainTimeseriesResponseData) SetSeasonality(v ExplainTimeseriesResponseDataSeasonality)`

SetSeasonality sets Seasonality field to given value.

### HasSeasonality

`func (o *ExplainTimeseriesResponseData) HasSeasonality() bool`

HasSeasonality returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


