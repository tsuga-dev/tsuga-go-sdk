# MonitorLinkInfrastructure

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Opens the Kubernetes resource &#x60;resourceName&#x60; of kind &#x60;resourceKind&#x60;. | 
**Label** | **string** | Text of the link. | 
**ResourceKind** | **string** | Kind of the Kubernetes resource to open. | 
**ResourceName** | **string** | Name of the Kubernetes resource to open. | 

## Methods

### NewMonitorLinkInfrastructure

`func NewMonitorLinkInfrastructure(type_ string, label string, resourceKind string, resourceName string, ) *MonitorLinkInfrastructure`

NewMonitorLinkInfrastructure instantiates a new MonitorLinkInfrastructure object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMonitorLinkInfrastructureWithDefaults

`func NewMonitorLinkInfrastructureWithDefaults() *MonitorLinkInfrastructure`

NewMonitorLinkInfrastructureWithDefaults instantiates a new MonitorLinkInfrastructure object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *MonitorLinkInfrastructure) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *MonitorLinkInfrastructure) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *MonitorLinkInfrastructure) SetType(v string)`

SetType sets Type field to given value.


### GetLabel

`func (o *MonitorLinkInfrastructure) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *MonitorLinkInfrastructure) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *MonitorLinkInfrastructure) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetResourceKind

`func (o *MonitorLinkInfrastructure) GetResourceKind() string`

GetResourceKind returns the ResourceKind field if non-nil, zero value otherwise.

### GetResourceKindOk

`func (o *MonitorLinkInfrastructure) GetResourceKindOk() (*string, bool)`

GetResourceKindOk returns a tuple with the ResourceKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceKind

`func (o *MonitorLinkInfrastructure) SetResourceKind(v string)`

SetResourceKind sets ResourceKind field to given value.


### GetResourceName

`func (o *MonitorLinkInfrastructure) GetResourceName() string`

GetResourceName returns the ResourceName field if non-nil, zero value otherwise.

### GetResourceNameOk

`func (o *MonitorLinkInfrastructure) GetResourceNameOk() (*string, bool)`

GetResourceNameOk returns a tuple with the ResourceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceName

`func (o *MonitorLinkInfrastructure) SetResourceName(v string)`

SetResourceName sets ResourceName field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


