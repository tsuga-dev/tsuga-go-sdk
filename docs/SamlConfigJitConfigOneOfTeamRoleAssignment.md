# SamlConfigJitConfigOneOfTeamRoleAssignment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AttributeName** | Pointer to **string** | SAML attribute that carries the team role key. | [optional] 
**DefaultRole** | **string** | Team role that Tsuga assigns when the SAML attribute is absent or holds an unknown team role key. | 

## Methods

### NewSamlConfigJitConfigOneOfTeamRoleAssignment

`func NewSamlConfigJitConfigOneOfTeamRoleAssignment(defaultRole string, ) *SamlConfigJitConfigOneOfTeamRoleAssignment`

NewSamlConfigJitConfigOneOfTeamRoleAssignment instantiates a new SamlConfigJitConfigOneOfTeamRoleAssignment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSamlConfigJitConfigOneOfTeamRoleAssignmentWithDefaults

`func NewSamlConfigJitConfigOneOfTeamRoleAssignmentWithDefaults() *SamlConfigJitConfigOneOfTeamRoleAssignment`

NewSamlConfigJitConfigOneOfTeamRoleAssignmentWithDefaults instantiates a new SamlConfigJitConfigOneOfTeamRoleAssignment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAttributeName

`func (o *SamlConfigJitConfigOneOfTeamRoleAssignment) GetAttributeName() string`

GetAttributeName returns the AttributeName field if non-nil, zero value otherwise.

### GetAttributeNameOk

`func (o *SamlConfigJitConfigOneOfTeamRoleAssignment) GetAttributeNameOk() (*string, bool)`

GetAttributeNameOk returns a tuple with the AttributeName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttributeName

`func (o *SamlConfigJitConfigOneOfTeamRoleAssignment) SetAttributeName(v string)`

SetAttributeName sets AttributeName field to given value.

### HasAttributeName

`func (o *SamlConfigJitConfigOneOfTeamRoleAssignment) HasAttributeName() bool`

HasAttributeName returns a boolean if a field has been set.

### GetDefaultRole

`func (o *SamlConfigJitConfigOneOfTeamRoleAssignment) GetDefaultRole() string`

GetDefaultRole returns the DefaultRole field if non-nil, zero value otherwise.

### GetDefaultRoleOk

`func (o *SamlConfigJitConfigOneOfTeamRoleAssignment) GetDefaultRoleOk() (*string, bool)`

GetDefaultRoleOk returns a tuple with the DefaultRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultRole

`func (o *SamlConfigJitConfigOneOfTeamRoleAssignment) SetDefaultRole(v string)`

SetDefaultRole sets DefaultRole field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


