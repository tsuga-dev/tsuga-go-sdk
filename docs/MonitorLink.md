# MonitorLink

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Opens &#x60;query&#x60; in the Log Explorer. | 
**Label** | **string** | Text of the link. | 
**Query** | **string** | Tsuga query the explorer opens with. | 
**Queries** | [**[]AggregationQuery**](AggregationQuery.md) | Aggregations that may be combined together in the same query. Each item is referenced from &#x60;formula&#x60; as q1, q2, and so on, in submission order. | 
**Formula** | Pointer to **string** | Formula referencing submitted query outputs, such as &#x60;q1 + q2&#x60;. References must be within &#x60;q1&#x60; through &#x60;qN&#x60; for the submitted queries. | [optional] 
**DashboardId** | **string** | ID of the dashboard to open. | 
**Service** | **string** | Name of the service to open. | 
**ResourceKind** | **string** | Kind of the Kubernetes resource to open. | 
**ResourceName** | **string** | Name of the Kubernetes resource to open. | 
**Url** | **string** | URL to open. | 

## Methods

### NewMonitorLink

`func NewMonitorLink(type_ string, label string, query string, queries []AggregationQuery, dashboardId string, service string, resourceKind string, resourceName string, url string, ) *MonitorLink`

NewMonitorLink instantiates a new MonitorLink object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMonitorLinkWithDefaults

`func NewMonitorLinkWithDefaults() *MonitorLink`

NewMonitorLinkWithDefaults instantiates a new MonitorLink object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *MonitorLink) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *MonitorLink) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *MonitorLink) SetType(v string)`

SetType sets Type field to given value.


### GetLabel

`func (o *MonitorLink) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *MonitorLink) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *MonitorLink) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetQuery

`func (o *MonitorLink) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *MonitorLink) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *MonitorLink) SetQuery(v string)`

SetQuery sets Query field to given value.


### GetQueries

`func (o *MonitorLink) GetQueries() []AggregationQuery`

GetQueries returns the Queries field if non-nil, zero value otherwise.

### GetQueriesOk

`func (o *MonitorLink) GetQueriesOk() (*[]AggregationQuery, bool)`

GetQueriesOk returns a tuple with the Queries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueries

`func (o *MonitorLink) SetQueries(v []AggregationQuery)`

SetQueries sets Queries field to given value.


### GetFormula

`func (o *MonitorLink) GetFormula() string`

GetFormula returns the Formula field if non-nil, zero value otherwise.

### GetFormulaOk

`func (o *MonitorLink) GetFormulaOk() (*string, bool)`

GetFormulaOk returns a tuple with the Formula field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormula

`func (o *MonitorLink) SetFormula(v string)`

SetFormula sets Formula field to given value.

### HasFormula

`func (o *MonitorLink) HasFormula() bool`

HasFormula returns a boolean if a field has been set.

### GetDashboardId

`func (o *MonitorLink) GetDashboardId() string`

GetDashboardId returns the DashboardId field if non-nil, zero value otherwise.

### GetDashboardIdOk

`func (o *MonitorLink) GetDashboardIdOk() (*string, bool)`

GetDashboardIdOk returns a tuple with the DashboardId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDashboardId

`func (o *MonitorLink) SetDashboardId(v string)`

SetDashboardId sets DashboardId field to given value.


### GetService

`func (o *MonitorLink) GetService() string`

GetService returns the Service field if non-nil, zero value otherwise.

### GetServiceOk

`func (o *MonitorLink) GetServiceOk() (*string, bool)`

GetServiceOk returns a tuple with the Service field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetService

`func (o *MonitorLink) SetService(v string)`

SetService sets Service field to given value.


### GetResourceKind

`func (o *MonitorLink) GetResourceKind() string`

GetResourceKind returns the ResourceKind field if non-nil, zero value otherwise.

### GetResourceKindOk

`func (o *MonitorLink) GetResourceKindOk() (*string, bool)`

GetResourceKindOk returns a tuple with the ResourceKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceKind

`func (o *MonitorLink) SetResourceKind(v string)`

SetResourceKind sets ResourceKind field to given value.


### GetResourceName

`func (o *MonitorLink) GetResourceName() string`

GetResourceName returns the ResourceName field if non-nil, zero value otherwise.

### GetResourceNameOk

`func (o *MonitorLink) GetResourceNameOk() (*string, bool)`

GetResourceNameOk returns a tuple with the ResourceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceName

`func (o *MonitorLink) SetResourceName(v string)`

SetResourceName sets ResourceName field to given value.


### GetUrl

`func (o *MonitorLink) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *MonitorLink) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *MonitorLink) SetUrl(v string)`

SetUrl sets Url field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


