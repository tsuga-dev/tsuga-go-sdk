# QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstanceId** | **string** |  | 
**Architecture** | Pointer to **string** |  | [optional] 
**InstanceType** | Pointer to **string** |  | [optional] 
**OperatingSystem** | Pointer to **string** |  | [optional] 
**MemoryMib** | Pointer to **float32** |  | [optional] 
**VCpus** | Pointer to **float32** |  | [optional] 
**VpcId** | Pointer to **string** |  | [optional] 
**AvailabilityZone** | Pointer to **string** | Zone where the machine runs, for example &#x60;eu-central-1a&#x60; or &#x60;europe-west1-b&#x60;. Only present for AWS and GCP. | [optional] 
**K8sClusterId** | Pointer to **string** | Fully qualified resource ID of the Kubernetes cluster that the machine is a node of. | [optional] 
**PrivateDnsName** | Pointer to **string** | Private DNS name of the machine. On EKS, this is the default Kubernetes node name. EKS Auto Mode is an exception: there, the node name is the EC2 instance ID. | [optional] 

## Methods

### NewQueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes

`func NewQueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes(instanceId string, ) *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes`

NewQueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes instantiates a new QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewQueryInventoryResourcesResponseDataInnerAllOfAnyOf8AttributesWithDefaults

`func NewQueryInventoryResourcesResponseDataInnerAllOfAnyOf8AttributesWithDefaults() *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes`

NewQueryInventoryResourcesResponseDataInnerAllOfAnyOf8AttributesWithDefaults instantiates a new QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInstanceId

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetInstanceId() string`

GetInstanceId returns the InstanceId field if non-nil, zero value otherwise.

### GetInstanceIdOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetInstanceIdOk() (*string, bool)`

GetInstanceIdOk returns a tuple with the InstanceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceId

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) SetInstanceId(v string)`

SetInstanceId sets InstanceId field to given value.


### GetArchitecture

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetArchitecture() string`

GetArchitecture returns the Architecture field if non-nil, zero value otherwise.

### GetArchitectureOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetArchitectureOk() (*string, bool)`

GetArchitectureOk returns a tuple with the Architecture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArchitecture

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) SetArchitecture(v string)`

SetArchitecture sets Architecture field to given value.

### HasArchitecture

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) HasArchitecture() bool`

HasArchitecture returns a boolean if a field has been set.

### GetInstanceType

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetInstanceType() string`

GetInstanceType returns the InstanceType field if non-nil, zero value otherwise.

### GetInstanceTypeOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetInstanceTypeOk() (*string, bool)`

GetInstanceTypeOk returns a tuple with the InstanceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceType

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) SetInstanceType(v string)`

SetInstanceType sets InstanceType field to given value.

### HasInstanceType

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) HasInstanceType() bool`

HasInstanceType returns a boolean if a field has been set.

### GetOperatingSystem

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetOperatingSystem() string`

GetOperatingSystem returns the OperatingSystem field if non-nil, zero value otherwise.

### GetOperatingSystemOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetOperatingSystemOk() (*string, bool)`

GetOperatingSystemOk returns a tuple with the OperatingSystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperatingSystem

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) SetOperatingSystem(v string)`

SetOperatingSystem sets OperatingSystem field to given value.

### HasOperatingSystem

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) HasOperatingSystem() bool`

HasOperatingSystem returns a boolean if a field has been set.

### GetMemoryMib

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetMemoryMib() float32`

GetMemoryMib returns the MemoryMib field if non-nil, zero value otherwise.

### GetMemoryMibOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetMemoryMibOk() (*float32, bool)`

GetMemoryMibOk returns a tuple with the MemoryMib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemoryMib

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) SetMemoryMib(v float32)`

SetMemoryMib sets MemoryMib field to given value.

### HasMemoryMib

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) HasMemoryMib() bool`

HasMemoryMib returns a boolean if a field has been set.

### GetVCpus

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetVCpus() float32`

GetVCpus returns the VCpus field if non-nil, zero value otherwise.

### GetVCpusOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetVCpusOk() (*float32, bool)`

GetVCpusOk returns a tuple with the VCpus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVCpus

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) SetVCpus(v float32)`

SetVCpus sets VCpus field to given value.

### HasVCpus

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) HasVCpus() bool`

HasVCpus returns a boolean if a field has been set.

### GetVpcId

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetVpcId() string`

GetVpcId returns the VpcId field if non-nil, zero value otherwise.

### GetVpcIdOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetVpcIdOk() (*string, bool)`

GetVpcIdOk returns a tuple with the VpcId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVpcId

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) SetVpcId(v string)`

SetVpcId sets VpcId field to given value.

### HasVpcId

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) HasVpcId() bool`

HasVpcId returns a boolean if a field has been set.

### GetAvailabilityZone

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetAvailabilityZone() string`

GetAvailabilityZone returns the AvailabilityZone field if non-nil, zero value otherwise.

### GetAvailabilityZoneOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetAvailabilityZoneOk() (*string, bool)`

GetAvailabilityZoneOk returns a tuple with the AvailabilityZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailabilityZone

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) SetAvailabilityZone(v string)`

SetAvailabilityZone sets AvailabilityZone field to given value.

### HasAvailabilityZone

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) HasAvailabilityZone() bool`

HasAvailabilityZone returns a boolean if a field has been set.

### GetK8sClusterId

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetK8sClusterId() string`

GetK8sClusterId returns the K8sClusterId field if non-nil, zero value otherwise.

### GetK8sClusterIdOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetK8sClusterIdOk() (*string, bool)`

GetK8sClusterIdOk returns a tuple with the K8sClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetK8sClusterId

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) SetK8sClusterId(v string)`

SetK8sClusterId sets K8sClusterId field to given value.

### HasK8sClusterId

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) HasK8sClusterId() bool`

HasK8sClusterId returns a boolean if a field has been set.

### GetPrivateDnsName

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetPrivateDnsName() string`

GetPrivateDnsName returns the PrivateDnsName field if non-nil, zero value otherwise.

### GetPrivateDnsNameOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) GetPrivateDnsNameOk() (*string, bool)`

GetPrivateDnsNameOk returns a tuple with the PrivateDnsName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivateDnsName

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) SetPrivateDnsName(v string)`

SetPrivateDnsName sets PrivateDnsName field to given value.

### HasPrivateDnsName

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf8Attributes) HasPrivateDnsName() bool`

HasPrivateDnsName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


