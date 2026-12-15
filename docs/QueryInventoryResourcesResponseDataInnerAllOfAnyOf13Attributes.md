# QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | Pointer to **string** |  | [optional] 
**DesiredStatus** | Pointer to **string** |  | [optional] 
**HealthStatus** | Pointer to **string** |  | [optional] 
**AvailabilityZone** | Pointer to **string** |  | [optional] 
**StartedAt** | Pointer to **string** |  | [optional] 
**ProtectionEnabled** | Pointer to **bool** |  | [optional] 
**ProtectionExpiresAt** | Pointer to **string** |  | [optional] 
**ClusterArn** | Pointer to **string** | ARN of the ECS cluster that runs the task. | [optional] 
**LaunchType** | Pointer to **string** | Launch type of the task, as AWS reports it, for example &#x60;EC2&#x60;, &#x60;FARGATE&#x60; or &#x60;EXTERNAL&#x60;. | [optional] 
**TaskDefinitionArn** | Pointer to **string** | ARN of the task definition that the task runs. It ends with the family and the revision, for example &#x60;task-definition/web-api:42&#x60;. | [optional] 

## Methods

### NewQueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes

`func NewQueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes() *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes`

NewQueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes instantiates a new QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewQueryInventoryResourcesResponseDataInnerAllOfAnyOf13AttributesWithDefaults

`func NewQueryInventoryResourcesResponseDataInnerAllOfAnyOf13AttributesWithDefaults() *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes`

NewQueryInventoryResourcesResponseDataInnerAllOfAnyOf13AttributesWithDefaults instantiates a new QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetDesiredStatus

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetDesiredStatus() string`

GetDesiredStatus returns the DesiredStatus field if non-nil, zero value otherwise.

### GetDesiredStatusOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetDesiredStatusOk() (*string, bool)`

GetDesiredStatusOk returns a tuple with the DesiredStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDesiredStatus

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) SetDesiredStatus(v string)`

SetDesiredStatus sets DesiredStatus field to given value.

### HasDesiredStatus

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) HasDesiredStatus() bool`

HasDesiredStatus returns a boolean if a field has been set.

### GetHealthStatus

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetHealthStatus() string`

GetHealthStatus returns the HealthStatus field if non-nil, zero value otherwise.

### GetHealthStatusOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetHealthStatusOk() (*string, bool)`

GetHealthStatusOk returns a tuple with the HealthStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthStatus

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) SetHealthStatus(v string)`

SetHealthStatus sets HealthStatus field to given value.

### HasHealthStatus

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) HasHealthStatus() bool`

HasHealthStatus returns a boolean if a field has been set.

### GetAvailabilityZone

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetAvailabilityZone() string`

GetAvailabilityZone returns the AvailabilityZone field if non-nil, zero value otherwise.

### GetAvailabilityZoneOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetAvailabilityZoneOk() (*string, bool)`

GetAvailabilityZoneOk returns a tuple with the AvailabilityZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailabilityZone

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) SetAvailabilityZone(v string)`

SetAvailabilityZone sets AvailabilityZone field to given value.

### HasAvailabilityZone

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) HasAvailabilityZone() bool`

HasAvailabilityZone returns a boolean if a field has been set.

### GetStartedAt

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetStartedAt() string`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetStartedAtOk() (*string, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) SetStartedAt(v string)`

SetStartedAt sets StartedAt field to given value.

### HasStartedAt

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) HasStartedAt() bool`

HasStartedAt returns a boolean if a field has been set.

### GetProtectionEnabled

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetProtectionEnabled() bool`

GetProtectionEnabled returns the ProtectionEnabled field if non-nil, zero value otherwise.

### GetProtectionEnabledOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetProtectionEnabledOk() (*bool, bool)`

GetProtectionEnabledOk returns a tuple with the ProtectionEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtectionEnabled

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) SetProtectionEnabled(v bool)`

SetProtectionEnabled sets ProtectionEnabled field to given value.

### HasProtectionEnabled

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) HasProtectionEnabled() bool`

HasProtectionEnabled returns a boolean if a field has been set.

### GetProtectionExpiresAt

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetProtectionExpiresAt() string`

GetProtectionExpiresAt returns the ProtectionExpiresAt field if non-nil, zero value otherwise.

### GetProtectionExpiresAtOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetProtectionExpiresAtOk() (*string, bool)`

GetProtectionExpiresAtOk returns a tuple with the ProtectionExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtectionExpiresAt

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) SetProtectionExpiresAt(v string)`

SetProtectionExpiresAt sets ProtectionExpiresAt field to given value.

### HasProtectionExpiresAt

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) HasProtectionExpiresAt() bool`

HasProtectionExpiresAt returns a boolean if a field has been set.

### GetClusterArn

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetClusterArn() string`

GetClusterArn returns the ClusterArn field if non-nil, zero value otherwise.

### GetClusterArnOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetClusterArnOk() (*string, bool)`

GetClusterArnOk returns a tuple with the ClusterArn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterArn

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) SetClusterArn(v string)`

SetClusterArn sets ClusterArn field to given value.

### HasClusterArn

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) HasClusterArn() bool`

HasClusterArn returns a boolean if a field has been set.

### GetLaunchType

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetLaunchType() string`

GetLaunchType returns the LaunchType field if non-nil, zero value otherwise.

### GetLaunchTypeOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetLaunchTypeOk() (*string, bool)`

GetLaunchTypeOk returns a tuple with the LaunchType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLaunchType

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) SetLaunchType(v string)`

SetLaunchType sets LaunchType field to given value.

### HasLaunchType

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) HasLaunchType() bool`

HasLaunchType returns a boolean if a field has been set.

### GetTaskDefinitionArn

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetTaskDefinitionArn() string`

GetTaskDefinitionArn returns the TaskDefinitionArn field if non-nil, zero value otherwise.

### GetTaskDefinitionArnOk

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) GetTaskDefinitionArnOk() (*string, bool)`

GetTaskDefinitionArnOk returns a tuple with the TaskDefinitionArn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaskDefinitionArn

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) SetTaskDefinitionArn(v string)`

SetTaskDefinitionArn sets TaskDefinitionArn field to given value.

### HasTaskDefinitionArn

`func (o *QueryInventoryResourcesResponseDataInnerAllOfAnyOf13Attributes) HasTaskDefinitionArn() bool`

HasTaskDefinitionArn returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


