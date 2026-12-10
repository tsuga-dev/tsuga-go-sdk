# CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AttributeName** | Pointer to **string** | SAML attribute that carries the global role: a built-in role key or the name of a custom role, matched without case. | [optional] 
**DefaultRole** | [**CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignmentDefaultRole**](CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignmentDefaultRole.md) |  | 

## Methods

### NewCreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment

`func NewCreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment(defaultRole CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignmentDefaultRole, ) *CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment`

NewCreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment instantiates a new CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignmentWithDefaults

`func NewCreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignmentWithDefaults() *CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment`

NewCreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignmentWithDefaults instantiates a new CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAttributeName

`func (o *CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment) GetAttributeName() string`

GetAttributeName returns the AttributeName field if non-nil, zero value otherwise.

### GetAttributeNameOk

`func (o *CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment) GetAttributeNameOk() (*string, bool)`

GetAttributeNameOk returns a tuple with the AttributeName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttributeName

`func (o *CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment) SetAttributeName(v string)`

SetAttributeName sets AttributeName field to given value.

### HasAttributeName

`func (o *CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment) HasAttributeName() bool`

HasAttributeName returns a boolean if a field has been set.

### GetDefaultRole

`func (o *CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment) GetDefaultRole() CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignmentDefaultRole`

GetDefaultRole returns the DefaultRole field if non-nil, zero value otherwise.

### GetDefaultRoleOk

`func (o *CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment) GetDefaultRoleOk() (*CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignmentDefaultRole, bool)`

GetDefaultRoleOk returns a tuple with the DefaultRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultRole

`func (o *CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignment) SetDefaultRole(v CreateSamlConfigRequestJitConfigOneOf1GlobalRoleAssignmentDefaultRole)`

SetDefaultRole sets DefaultRole field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


