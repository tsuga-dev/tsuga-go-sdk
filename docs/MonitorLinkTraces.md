# MonitorLinkTraces

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Opens &#x60;query&#x60; in the Trace Explorer. | 
**Label** | **string** | Text of the link. | 
**Query** | **string** | Tsuga query the explorer opens with. | 

## Methods

### NewMonitorLinkTraces

`func NewMonitorLinkTraces(type_ string, label string, query string, ) *MonitorLinkTraces`

NewMonitorLinkTraces instantiates a new MonitorLinkTraces object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMonitorLinkTracesWithDefaults

`func NewMonitorLinkTracesWithDefaults() *MonitorLinkTraces`

NewMonitorLinkTracesWithDefaults instantiates a new MonitorLinkTraces object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *MonitorLinkTraces) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *MonitorLinkTraces) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *MonitorLinkTraces) SetType(v string)`

SetType sets Type field to given value.


### GetLabel

`func (o *MonitorLinkTraces) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *MonitorLinkTraces) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *MonitorLinkTraces) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetQuery

`func (o *MonitorLinkTraces) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *MonitorLinkTraces) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *MonitorLinkTraces) SetQuery(v string)`

SetQuery sets Query field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


