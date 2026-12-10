# CreateSamlConfigRequestJitConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**TeamAssignment** | Pointer to [**CreateSamlConfigRequestJitConfigOneOf1TeamAssignment**](CreateSamlConfigRequestJitConfigOneOf1TeamAssignment.md) |  | [optional] 
**GlobalRoleAssignment** | Pointer to [**CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment**](CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment.md) |  | [optional] 
**TeamRoleAssignment** | Pointer to [**CreateSamlConfigRequestJitConfigOneOf1TeamRoleAssignment**](CreateSamlConfigRequestJitConfigOneOf1TeamRoleAssignment.md) |  | [optional] 

## Methods

### NewCreateSamlConfigRequestJitConfig

`func NewCreateSamlConfigRequestJitConfig(type_ string, ) *CreateSamlConfigRequestJitConfig`

NewCreateSamlConfigRequestJitConfig instantiates a new CreateSamlConfigRequestJitConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateSamlConfigRequestJitConfigWithDefaults

`func NewCreateSamlConfigRequestJitConfigWithDefaults() *CreateSamlConfigRequestJitConfig`

NewCreateSamlConfigRequestJitConfigWithDefaults instantiates a new CreateSamlConfigRequestJitConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *CreateSamlConfigRequestJitConfig) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CreateSamlConfigRequestJitConfig) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CreateSamlConfigRequestJitConfig) SetType(v string)`

SetType sets Type field to given value.


### GetTeamAssignment

`func (o *CreateSamlConfigRequestJitConfig) GetTeamAssignment() CreateSamlConfigRequestJitConfigOneOf1TeamAssignment`

GetTeamAssignment returns the TeamAssignment field if non-nil, zero value otherwise.

### GetTeamAssignmentOk

`func (o *CreateSamlConfigRequestJitConfig) GetTeamAssignmentOk() (*CreateSamlConfigRequestJitConfigOneOf1TeamAssignment, bool)`

GetTeamAssignmentOk returns a tuple with the TeamAssignment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeamAssignment

`func (o *CreateSamlConfigRequestJitConfig) SetTeamAssignment(v CreateSamlConfigRequestJitConfigOneOf1TeamAssignment)`

SetTeamAssignment sets TeamAssignment field to given value.

### HasTeamAssignment

`func (o *CreateSamlConfigRequestJitConfig) HasTeamAssignment() bool`

HasTeamAssignment returns a boolean if a field has been set.

### GetGlobalRoleAssignment

`func (o *CreateSamlConfigRequestJitConfig) GetGlobalRoleAssignment() CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment`

GetGlobalRoleAssignment returns the GlobalRoleAssignment field if non-nil, zero value otherwise.

### GetGlobalRoleAssignmentOk

`func (o *CreateSamlConfigRequestJitConfig) GetGlobalRoleAssignmentOk() (*CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment, bool)`

GetGlobalRoleAssignmentOk returns a tuple with the GlobalRoleAssignment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGlobalRoleAssignment

`func (o *CreateSamlConfigRequestJitConfig) SetGlobalRoleAssignment(v CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment)`

SetGlobalRoleAssignment sets GlobalRoleAssignment field to given value.

### HasGlobalRoleAssignment

`func (o *CreateSamlConfigRequestJitConfig) HasGlobalRoleAssignment() bool`

HasGlobalRoleAssignment returns a boolean if a field has been set.

### GetTeamRoleAssignment

`func (o *CreateSamlConfigRequestJitConfig) GetTeamRoleAssignment() CreateSamlConfigRequestJitConfigOneOf1TeamRoleAssignment`

GetTeamRoleAssignment returns the TeamRoleAssignment field if non-nil, zero value otherwise.

### GetTeamRoleAssignmentOk

`func (o *CreateSamlConfigRequestJitConfig) GetTeamRoleAssignmentOk() (*CreateSamlConfigRequestJitConfigOneOf1TeamRoleAssignment, bool)`

GetTeamRoleAssignmentOk returns a tuple with the TeamRoleAssignment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeamRoleAssignment

`func (o *CreateSamlConfigRequestJitConfig) SetTeamRoleAssignment(v CreateSamlConfigRequestJitConfigOneOf1TeamRoleAssignment)`

SetTeamRoleAssignment sets TeamRoleAssignment field to given value.

### HasTeamRoleAssignment

`func (o *CreateSamlConfigRequestJitConfig) HasTeamRoleAssignment() bool`

HasTeamRoleAssignment returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


