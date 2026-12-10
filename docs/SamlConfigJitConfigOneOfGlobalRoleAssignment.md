# SamlConfigJitConfigOneOfGlobalRoleAssignment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AttributeName** | Pointer to **string** | SAML attribute that carries the global role: a built-in role key or the name of a custom role, matched without case. | [optional] 
**DefaultRole** | [**SamlConfigJitConfigOneOfGlobalRoleAssignmentDefaultRole**](SamlConfigJitConfigOneOfGlobalRoleAssignmentDefaultRole.md) |  | 

## Methods

### NewSamlConfigJitConfigOneOfGlobalRoleAssignment

`func NewSamlConfigJitConfigOneOfGlobalRoleAssignment(defaultRole SamlConfigJitConfigOneOfGlobalRoleAssignmentDefaultRole, ) *SamlConfigJitConfigOneOfGlobalRoleAssignment`

NewSamlConfigJitConfigOneOfGlobalRoleAssignment instantiates a new SamlConfigJitConfigOneOfGlobalRoleAssignment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSamlConfigJitConfigOneOfGlobalRoleAssignmentWithDefaults

`func NewSamlConfigJitConfigOneOfGlobalRoleAssignmentWithDefaults() *SamlConfigJitConfigOneOfGlobalRoleAssignment`

NewSamlConfigJitConfigOneOfGlobalRoleAssignmentWithDefaults instantiates a new SamlConfigJitConfigOneOfGlobalRoleAssignment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAttributeName

`func (o *SamlConfigJitConfigOneOfGlobalRoleAssignment) GetAttributeName() string`

GetAttributeName returns the AttributeName field if non-nil, zero value otherwise.

### GetAttributeNameOk

`func (o *SamlConfigJitConfigOneOfGlobalRoleAssignment) GetAttributeNameOk() (*string, bool)`

GetAttributeNameOk returns a tuple with the AttributeName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttributeName

`func (o *SamlConfigJitConfigOneOfGlobalRoleAssignment) SetAttributeName(v string)`

SetAttributeName sets AttributeName field to given value.

### HasAttributeName

`func (o *SamlConfigJitConfigOneOfGlobalRoleAssignment) HasAttributeName() bool`

HasAttributeName returns a boolean if a field has been set.

### GetDefaultRole

`func (o *SamlConfigJitConfigOneOfGlobalRoleAssignment) GetDefaultRole() SamlConfigJitConfigOneOfGlobalRoleAssignmentDefaultRole`

GetDefaultRole returns the DefaultRole field if non-nil, zero value otherwise.

### GetDefaultRoleOk

`func (o *SamlConfigJitConfigOneOfGlobalRoleAssignment) GetDefaultRoleOk() (*SamlConfigJitConfigOneOfGlobalRoleAssignmentDefaultRole, bool)`

GetDefaultRoleOk returns a tuple with the DefaultRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultRole

`func (o *SamlConfigJitConfigOneOfGlobalRoleAssignment) SetDefaultRole(v SamlConfigJitConfigOneOfGlobalRoleAssignmentDefaultRole)`

SetDefaultRole sets DefaultRole field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


