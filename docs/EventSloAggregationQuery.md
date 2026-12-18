# EventSloAggregationQuery

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Aggregate** | [**EventSloAggregate**](EventSloAggregate.md) |  | 
**Functions** | Pointer to [**[]Function**](Function.md) | Post-processing functions applied to aggregation results | [optional] 
**Fill** | Pointer to [**AggregationQueryFill**](AggregationQueryFill.md) |  | [optional] 
**TimeAggregate** | Pointer to **string** | Per-series rollup applied within each time bucket before the cross-series aggregate. Use it on metric queries when &#x60;aggregate.type&#x60; is &#x60;sum&#x60; and no &#x60;rate&#x60;, &#x60;increase&#x60;, or &#x60;last&#x60; function is present. When omitted, Tsuga derives the rollup from the metric type. | [optional] 
**MetricKind** | Pointer to **string** | Variant of the metric in &#x60;aggregate.field&#x60; to query, for metric names reported under several kinds (for instance both cumulative and delta). When omitted, Tsuga picks one variant by type and temporality precedence. | [optional] 
**Filter** | **string** | Filter to apply to the aggregation | 

## Methods

### NewEventSloAggregationQuery

`func NewEventSloAggregationQuery(aggregate EventSloAggregate, filter string, ) *EventSloAggregationQuery`

NewEventSloAggregationQuery instantiates a new EventSloAggregationQuery object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEventSloAggregationQueryWithDefaults

`func NewEventSloAggregationQueryWithDefaults() *EventSloAggregationQuery`

NewEventSloAggregationQueryWithDefaults instantiates a new EventSloAggregationQuery object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAggregate

`func (o *EventSloAggregationQuery) GetAggregate() EventSloAggregate`

GetAggregate returns the Aggregate field if non-nil, zero value otherwise.

### GetAggregateOk

`func (o *EventSloAggregationQuery) GetAggregateOk() (*EventSloAggregate, bool)`

GetAggregateOk returns a tuple with the Aggregate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAggregate

`func (o *EventSloAggregationQuery) SetAggregate(v EventSloAggregate)`

SetAggregate sets Aggregate field to given value.


### GetFunctions

`func (o *EventSloAggregationQuery) GetFunctions() []Function`

GetFunctions returns the Functions field if non-nil, zero value otherwise.

### GetFunctionsOk

`func (o *EventSloAggregationQuery) GetFunctionsOk() (*[]Function, bool)`

GetFunctionsOk returns a tuple with the Functions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFunctions

`func (o *EventSloAggregationQuery) SetFunctions(v []Function)`

SetFunctions sets Functions field to given value.

### HasFunctions

`func (o *EventSloAggregationQuery) HasFunctions() bool`

HasFunctions returns a boolean if a field has been set.

### GetFill

`func (o *EventSloAggregationQuery) GetFill() AggregationQueryFill`

GetFill returns the Fill field if non-nil, zero value otherwise.

### GetFillOk

`func (o *EventSloAggregationQuery) GetFillOk() (*AggregationQueryFill, bool)`

GetFillOk returns a tuple with the Fill field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFill

`func (o *EventSloAggregationQuery) SetFill(v AggregationQueryFill)`

SetFill sets Fill field to given value.

### HasFill

`func (o *EventSloAggregationQuery) HasFill() bool`

HasFill returns a boolean if a field has been set.

### GetTimeAggregate

`func (o *EventSloAggregationQuery) GetTimeAggregate() string`

GetTimeAggregate returns the TimeAggregate field if non-nil, zero value otherwise.

### GetTimeAggregateOk

`func (o *EventSloAggregationQuery) GetTimeAggregateOk() (*string, bool)`

GetTimeAggregateOk returns a tuple with the TimeAggregate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeAggregate

`func (o *EventSloAggregationQuery) SetTimeAggregate(v string)`

SetTimeAggregate sets TimeAggregate field to given value.

### HasTimeAggregate

`func (o *EventSloAggregationQuery) HasTimeAggregate() bool`

HasTimeAggregate returns a boolean if a field has been set.

### GetMetricKind

`func (o *EventSloAggregationQuery) GetMetricKind() string`

GetMetricKind returns the MetricKind field if non-nil, zero value otherwise.

### GetMetricKindOk

`func (o *EventSloAggregationQuery) GetMetricKindOk() (*string, bool)`

GetMetricKindOk returns a tuple with the MetricKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetricKind

`func (o *EventSloAggregationQuery) SetMetricKind(v string)`

SetMetricKind sets MetricKind field to given value.

### HasMetricKind

`func (o *EventSloAggregationQuery) HasMetricKind() bool`

HasMetricKind returns a boolean if a field has been set.

### GetFilter

`func (o *EventSloAggregationQuery) GetFilter() string`

GetFilter returns the Filter field if non-nil, zero value otherwise.

### GetFilterOk

`func (o *EventSloAggregationQuery) GetFilterOk() (*string, bool)`

GetFilterOk returns a tuple with the Filter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilter

`func (o *EventSloAggregationQuery) SetFilter(v string)`

SetFilter sets Filter field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


