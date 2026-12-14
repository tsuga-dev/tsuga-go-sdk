# MonitorLinkMetrics

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Opens &#x60;queries&#x60; and &#x60;formula&#x60; in Analytics. The queries read metrics: each aggregate&#39;s &#x60;field&#x60; is a metric name, which a &#x60;count&#x60; aggregate needs too, and a query without one is rejected. | 
**Label** | **string** | Text of the link. | 
**Queries** | [**[]AggregationQuery**](AggregationQuery.md) | Aggregations that may be combined together in the same query. Each item is referenced from &#x60;formula&#x60; as q1, q2, and so on, in submission order. | 
**Formula** | Pointer to **string** | Formula referencing submitted query outputs, such as &#x60;q1 + q2&#x60;. References must be within &#x60;q1&#x60; through &#x60;qN&#x60; for the submitted queries. | [optional] 

## Methods

### NewMonitorLinkMetrics

`func NewMonitorLinkMetrics(type_ string, label string, queries []AggregationQuery, ) *MonitorLinkMetrics`

NewMonitorLinkMetrics instantiates a new MonitorLinkMetrics object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMonitorLinkMetricsWithDefaults

`func NewMonitorLinkMetricsWithDefaults() *MonitorLinkMetrics`

NewMonitorLinkMetricsWithDefaults instantiates a new MonitorLinkMetrics object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *MonitorLinkMetrics) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *MonitorLinkMetrics) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *MonitorLinkMetrics) SetType(v string)`

SetType sets Type field to given value.


### GetLabel

`func (o *MonitorLinkMetrics) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *MonitorLinkMetrics) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *MonitorLinkMetrics) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetQueries

`func (o *MonitorLinkMetrics) GetQueries() []AggregationQuery`

GetQueries returns the Queries field if non-nil, zero value otherwise.

### GetQueriesOk

`func (o *MonitorLinkMetrics) GetQueriesOk() (*[]AggregationQuery, bool)`

GetQueriesOk returns a tuple with the Queries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueries

`func (o *MonitorLinkMetrics) SetQueries(v []AggregationQuery)`

SetQueries sets Queries field to given value.


### GetFormula

`func (o *MonitorLinkMetrics) GetFormula() string`

GetFormula returns the Formula field if non-nil, zero value otherwise.

### GetFormulaOk

`func (o *MonitorLinkMetrics) GetFormulaOk() (*string, bool)`

GetFormulaOk returns a tuple with the Formula field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormula

`func (o *MonitorLinkMetrics) SetFormula(v string)`

SetFormula sets Formula field to given value.

### HasFormula

`func (o *MonitorLinkMetrics) HasFormula() bool`

HasFormula returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


