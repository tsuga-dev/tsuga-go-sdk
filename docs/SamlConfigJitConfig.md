# SamlConfigJitConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**TeamAssignment** | Pointer to [**SamlConfigJitConfigOneOfTeamAssignment**](SamlConfigJitConfigOneOfTeamAssignment.md) |  | [optional] 
**GlobalRoleAssignment** | Pointer to [**SamlConfigJitConfigOneOfGlobalRoleAssignment**](SamlConfigJitConfigOneOfGlobalRoleAssignment.md) |  | [optional] 
**TeamRoleAssignment** | Pointer to [**SamlConfigJitConfigOneOfTeamRoleAssignment**](SamlConfigJitConfigOneOfTeamRoleAssignment.md) |  | [optional] 

## Methods

### NewSamlConfigJitConfig

`func NewSamlConfigJitConfig(type_ string, ) *SamlConfigJitConfig`

NewSamlConfigJitConfig instantiates a new SamlConfigJitConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSamlConfigJitConfigWithDefaults

`func NewSamlConfigJitConfigWithDefaults() *SamlConfigJitConfig`

NewSamlConfigJitConfigWithDefaults instantiates a new SamlConfigJitConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *SamlConfigJitConfig) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SamlConfigJitConfig) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SamlConfigJitConfig) SetType(v string)`

SetType sets Type field to given value.


### GetTeamAssignment

`func (o *SamlConfigJitConfig) GetTeamAssignment() SamlConfigJitConfigOneOfTeamAssignment`

GetTeamAssignment returns the TeamAssignment field if non-nil, zero value otherwise.

### GetTeamAssignmentOk

`func (o *SamlConfigJitConfig) GetTeamAssignmentOk() (*SamlConfigJitConfigOneOfTeamAssignment, bool)`

GetTeamAssignmentOk returns a tuple with the TeamAssignment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeamAssignment

`func (o *SamlConfigJitConfig) SetTeamAssignment(v SamlConfigJitConfigOneOfTeamAssignment)`

SetTeamAssignment sets TeamAssignment field to given value.

### HasTeamAssignment

`func (o *SamlConfigJitConfig) HasTeamAssignment() bool`

HasTeamAssignment returns a boolean if a field has been set.

### GetGlobalRoleAssignment

`func (o *SamlConfigJitConfig) GetGlobalRoleAssignment() SamlConfigJitConfigOneOfGlobalRoleAssignment`

GetGlobalRoleAssignment returns the GlobalRoleAssignment field if non-nil, zero value otherwise.

### GetGlobalRoleAssignmentOk

`func (o *SamlConfigJitConfig) GetGlobalRoleAssignmentOk() (*SamlConfigJitConfigOneOfGlobalRoleAssignment, bool)`

GetGlobalRoleAssignmentOk returns a tuple with the GlobalRoleAssignment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGlobalRoleAssignment

`func (o *SamlConfigJitConfig) SetGlobalRoleAssignment(v SamlConfigJitConfigOneOfGlobalRoleAssignment)`

SetGlobalRoleAssignment sets GlobalRoleAssignment field to given value.

### HasGlobalRoleAssignment

`func (o *SamlConfigJitConfig) HasGlobalRoleAssignment() bool`

HasGlobalRoleAssignment returns a boolean if a field has been set.

### GetTeamRoleAssignment

`func (o *SamlConfigJitConfig) GetTeamRoleAssignment() SamlConfigJitConfigOneOfTeamRoleAssignment`

GetTeamRoleAssignment returns the TeamRoleAssignment field if non-nil, zero value otherwise.

### GetTeamRoleAssignmentOk

`func (o *SamlConfigJitConfig) GetTeamRoleAssignmentOk() (*SamlConfigJitConfigOneOfTeamRoleAssignment, bool)`

GetTeamRoleAssignmentOk returns a tuple with the TeamRoleAssignment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeamRoleAssignment

`func (o *SamlConfigJitConfig) SetTeamRoleAssignment(v SamlConfigJitConfigOneOfTeamRoleAssignment)`

SetTeamRoleAssignment sets TeamRoleAssignment field to given value.

### HasTeamRoleAssignment

`func (o *SamlConfigJitConfig) HasTeamRoleAssignment() bool`

HasTeamRoleAssignment returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


