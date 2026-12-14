# InputMonitorLinkMetrics

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Opens &#x60;queries&#x60; and &#x60;formula&#x60; in Analytics. The queries read metrics: each aggregate&#39;s &#x60;field&#x60; is a metric name, which a &#x60;count&#x60; aggregate needs too, and a query without one is rejected. | 
**Label** | **string** | Text of the link. | 
**Queries** | [**[]InputAggregationQuery**](InputAggregationQuery.md) | Aggregations that may be combined together in the same query. Each item is referenced from &#x60;formula&#x60; as q1, q2, and so on, in submission order. For dataSource \&quot;metrics\&quot;, each aggregate&#39;s &#x60;field&#x60; is the metric name, not an attribute; to count distinct values of an attribute use unique-count with field \&quot;&lt;metricName&gt;.context.&lt;attribute&gt;\&quot; (e.g. \&quot;system.cpu.utilization.context.host.name\&quot;). | 
**Formula** | Pointer to **string** | Formula referencing query outputs, such as &#x60;q1 + q2&#x60;, to compute derived results. Defaults to &#x60;q1&#x60;. Formulas may reference only submitted queries (&#x60;q1&#x60; through &#x60;qN&#x60;); undefined query references return 400. Only &#x60;+&#x60;, &#x60;-&#x60;, &#x60;*&#x60;, &#x60;/&#x60; and parentheses over query references and numbers are supported, with no functions such as &#x60;max()&#x60;. | [optional] 

## Methods

### NewInputMonitorLinkMetrics

`func NewInputMonitorLinkMetrics(type_ string, label string, queries []InputAggregationQuery, ) *InputMonitorLinkMetrics`

NewInputMonitorLinkMetrics instantiates a new InputMonitorLinkMetrics object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInputMonitorLinkMetricsWithDefaults

`func NewInputMonitorLinkMetricsWithDefaults() *InputMonitorLinkMetrics`

NewInputMonitorLinkMetricsWithDefaults instantiates a new InputMonitorLinkMetrics object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *InputMonitorLinkMetrics) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *InputMonitorLinkMetrics) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *InputMonitorLinkMetrics) SetType(v string)`

SetType sets Type field to given value.


### GetLabel

`func (o *InputMonitorLinkMetrics) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *InputMonitorLinkMetrics) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *InputMonitorLinkMetrics) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetQueries

`func (o *InputMonitorLinkMetrics) GetQueries() []InputAggregationQuery`

GetQueries returns the Queries field if non-nil, zero value otherwise.

### GetQueriesOk

`func (o *InputMonitorLinkMetrics) GetQueriesOk() (*[]InputAggregationQuery, bool)`

GetQueriesOk returns a tuple with the Queries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueries

`func (o *InputMonitorLinkMetrics) SetQueries(v []InputAggregationQuery)`

SetQueries sets Queries field to given value.


### GetFormula

`func (o *InputMonitorLinkMetrics) GetFormula() string`

GetFormula returns the Formula field if non-nil, zero value otherwise.

### GetFormulaOk

`func (o *InputMonitorLinkMetrics) GetFormulaOk() (*string, bool)`

GetFormulaOk returns a tuple with the Formula field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormula

`func (o *InputMonitorLinkMetrics) SetFormula(v string)`

SetFormula sets Formula field to given value.

### HasFormula

`func (o *InputMonitorLinkMetrics) HasFormula() bool`

HasFormula returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


