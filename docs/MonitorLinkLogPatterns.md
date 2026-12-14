# MonitorLinkLogPatterns

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Opens the log patterns of the logs that match &#x60;query&#x60;. | 
**Label** | **string** | Text of the link. | 
**Query** | **string** | Tsuga query the explorer opens with. | 

## Methods

### NewMonitorLinkLogPatterns

`func NewMonitorLinkLogPatterns(type_ string, label string, query string, ) *MonitorLinkLogPatterns`

NewMonitorLinkLogPatterns instantiates a new MonitorLinkLogPatterns object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMonitorLinkLogPatternsWithDefaults

`func NewMonitorLinkLogPatternsWithDefaults() *MonitorLinkLogPatterns`

NewMonitorLinkLogPatternsWithDefaults instantiates a new MonitorLinkLogPatterns object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *MonitorLinkLogPatterns) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *MonitorLinkLogPatterns) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *MonitorLinkLogPatterns) SetType(v string)`

SetType sets Type field to given value.


### GetLabel

`func (o *MonitorLinkLogPatterns) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *MonitorLinkLogPatterns) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *MonitorLinkLogPatterns) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetQuery

`func (o *MonitorLinkLogPatterns) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *MonitorLinkLogPatterns) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *MonitorLinkLogPatterns) SetQuery(v string)`

SetQuery sets Query field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


