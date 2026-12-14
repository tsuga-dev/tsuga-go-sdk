# InputMonitorLink

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Opens &#x60;query&#x60; in the Log Explorer. | 
**Label** | **string** | Text of the link. | 
**Query** | **string** | Tsuga query the explorer opens with. | 
**Queries** | [**[]InputAggregationQuery**](InputAggregationQuery.md) | Aggregations that may be combined together in the same query. Each item is referenced from &#x60;formula&#x60; as q1, q2, and so on, in submission order. For dataSource \&quot;metrics\&quot;, each aggregate&#39;s &#x60;field&#x60; is the metric name, not an attribute; to count distinct values of an attribute use unique-count with field \&quot;&lt;metricName&gt;.context.&lt;attribute&gt;\&quot; (e.g. \&quot;system.cpu.utilization.context.host.name\&quot;). | 
**Formula** | Pointer to **string** | Formula referencing query outputs, such as &#x60;q1 + q2&#x60;, to compute derived results. Defaults to &#x60;q1&#x60;. Formulas may reference only submitted queries (&#x60;q1&#x60; through &#x60;qN&#x60;); undefined query references return 400. Only &#x60;+&#x60;, &#x60;-&#x60;, &#x60;*&#x60;, &#x60;/&#x60; and parentheses over query references and numbers are supported, with no functions such as &#x60;max()&#x60;. | [optional] 
**DashboardId** | **string** | ID of the dashboard to open. | 
**Service** | **string** | Name of the service to open. | 
**ResourceKind** | **string** | Kind of the Kubernetes resource to open. | 
**ResourceName** | **string** | Name of the Kubernetes resource to open. | 
**Url** | **string** | URL to open. | 

## Methods

### NewInputMonitorLink

`func NewInputMonitorLink(type_ string, label string, query string, queries []InputAggregationQuery, dashboardId string, service string, resourceKind string, resourceName string, url string, ) *InputMonitorLink`

NewInputMonitorLink instantiates a new InputMonitorLink object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInputMonitorLinkWithDefaults

`func NewInputMonitorLinkWithDefaults() *InputMonitorLink`

NewInputMonitorLinkWithDefaults instantiates a new InputMonitorLink object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *InputMonitorLink) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *InputMonitorLink) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *InputMonitorLink) SetType(v string)`

SetType sets Type field to given value.


### GetLabel

`func (o *InputMonitorLink) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *InputMonitorLink) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *InputMonitorLink) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetQuery

`func (o *InputMonitorLink) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *InputMonitorLink) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *InputMonitorLink) SetQuery(v string)`

SetQuery sets Query field to given value.


### GetQueries

`func (o *InputMonitorLink) GetQueries() []InputAggregationQuery`

GetQueries returns the Queries field if non-nil, zero value otherwise.

### GetQueriesOk

`func (o *InputMonitorLink) GetQueriesOk() (*[]InputAggregationQuery, bool)`

GetQueriesOk returns a tuple with the Queries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueries

`func (o *InputMonitorLink) SetQueries(v []InputAggregationQuery)`

SetQueries sets Queries field to given value.


### GetFormula

`func (o *InputMonitorLink) GetFormula() string`

GetFormula returns the Formula field if non-nil, zero value otherwise.

### GetFormulaOk

`func (o *InputMonitorLink) GetFormulaOk() (*string, bool)`

GetFormulaOk returns a tuple with the Formula field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormula

`func (o *InputMonitorLink) SetFormula(v string)`

SetFormula sets Formula field to given value.

### HasFormula

`func (o *InputMonitorLink) HasFormula() bool`

HasFormula returns a boolean if a field has been set.

### GetDashboardId

`func (o *InputMonitorLink) GetDashboardId() string`

GetDashboardId returns the DashboardId field if non-nil, zero value otherwise.

### GetDashboardIdOk

`func (o *InputMonitorLink) GetDashboardIdOk() (*string, bool)`

GetDashboardIdOk returns a tuple with the DashboardId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDashboardId

`func (o *InputMonitorLink) SetDashboardId(v string)`

SetDashboardId sets DashboardId field to given value.


### GetService

`func (o *InputMonitorLink) GetService() string`

GetService returns the Service field if non-nil, zero value otherwise.

### GetServiceOk

`func (o *InputMonitorLink) GetServiceOk() (*string, bool)`

GetServiceOk returns a tuple with the Service field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetService

`func (o *InputMonitorLink) SetService(v string)`

SetService sets Service field to given value.


### GetResourceKind

`func (o *InputMonitorLink) GetResourceKind() string`

GetResourceKind returns the ResourceKind field if non-nil, zero value otherwise.

### GetResourceKindOk

`func (o *InputMonitorLink) GetResourceKindOk() (*string, bool)`

GetResourceKindOk returns a tuple with the ResourceKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceKind

`func (o *InputMonitorLink) SetResourceKind(v string)`

SetResourceKind sets ResourceKind field to given value.


### GetResourceName

`func (o *InputMonitorLink) GetResourceName() string`

GetResourceName returns the ResourceName field if non-nil, zero value otherwise.

### GetResourceNameOk

`func (o *InputMonitorLink) GetResourceNameOk() (*string, bool)`

GetResourceNameOk returns a tuple with the ResourceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceName

`func (o *InputMonitorLink) SetResourceName(v string)`

SetResourceName sets ResourceName field to given value.


### GetUrl

`func (o *InputMonitorLink) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *InputMonitorLink) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *InputMonitorLink) SetUrl(v string)`

SetUrl sets Url field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


