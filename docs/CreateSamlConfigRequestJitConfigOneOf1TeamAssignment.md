# CreateSamlConfigRequestJitConfigOneOf1TeamAssignment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AttributeName** | Pointer to **string** | SAML attribute that carries the team names, such as &#x60;groups&#x60; or &#x60;memberOf&#x60;. Tsuga converts each value to kebab-case and adds the user to the team with that name. | [optional] 
**FallbackTeamId** | **string** | ID of an existing team that the user joins when the SAML attribute is absent or no team assignment succeeds. The request fails if the team does not exist, and the team cannot be deleted while a SAML configuration uses it. | 
**TeamCreationEnabled** | Pointer to **bool** | Set this to &#x60;true&#x60; to create a team for an attribute value that matches no existing team. When &#x60;false&#x60; (the default), Tsuga skips that value. | [optional] 

## Methods

### NewCreateSamlConfigRequestJitConfigOneOf1TeamAssignment

`func NewCreateSamlConfigRequestJitConfigOneOf1TeamAssignment(fallbackTeamId string, ) *CreateSamlConfigRequestJitConfigOneOf1TeamAssignment`

NewCreateSamlConfigRequestJitConfigOneOf1TeamAssignment instantiates a new CreateSamlConfigRequestJitConfigOneOf1TeamAssignment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateSamlConfigRequestJitConfigOneOf1TeamAssignmentWithDefaults

`func NewCreateSamlConfigRequestJitConfigOneOf1TeamAssignmentWithDefaults() *CreateSamlConfigRequestJitConfigOneOf1TeamAssignment`

NewCreateSamlConfigRequestJitConfigOneOf1TeamAssignmentWithDefaults instantiates a new CreateSamlConfigRequestJitConfigOneOf1TeamAssignment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAttributeName

`func (o *CreateSamlConfigRequestJitConfigOneOf1TeamAssignment) GetAttributeName() string`

GetAttributeName returns the AttributeName field if non-nil, zero value otherwise.

### GetAttributeNameOk

`func (o *CreateSamlConfigRequestJitConfigOneOf1TeamAssignment) GetAttributeNameOk() (*string, bool)`

GetAttributeNameOk returns a tuple with the AttributeName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttributeName

`func (o *CreateSamlConfigRequestJitConfigOneOf1TeamAssignment) SetAttributeName(v string)`

SetAttributeName sets AttributeName field to given value.

### HasAttributeName

`func (o *CreateSamlConfigRequestJitConfigOneOf1TeamAssignment) HasAttributeName() bool`

HasAttributeName returns a boolean if a field has been set.

### GetFallbackTeamId

`func (o *CreateSamlConfigRequestJitConfigOneOf1TeamAssignment) GetFallbackTeamId() string`

GetFallbackTeamId returns the FallbackTeamId field if non-nil, zero value otherwise.

### GetFallbackTeamIdOk

`func (o *CreateSamlConfigRequestJitConfigOneOf1TeamAssignment) GetFallbackTeamIdOk() (*string, bool)`

GetFallbackTeamIdOk returns a tuple with the FallbackTeamId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFallbackTeamId

`func (o *CreateSamlConfigRequestJitConfigOneOf1TeamAssignment) SetFallbackTeamId(v string)`

SetFallbackTeamId sets FallbackTeamId field to given value.


### GetTeamCreationEnabled

`func (o *CreateSamlConfigRequestJitConfigOneOf1TeamAssignment) GetTeamCreationEnabled() bool`

GetTeamCreationEnabled returns the TeamCreationEnabled field if non-nil, zero value otherwise.

### GetTeamCreationEnabledOk

`func (o *CreateSamlConfigRequestJitConfigOneOf1TeamAssignment) GetTeamCreationEnabledOk() (*bool, bool)`

GetTeamCreationEnabledOk returns a tuple with the TeamCreationEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeamCreationEnabled

`func (o *CreateSamlConfigRequestJitConfigOneOf1TeamAssignment) SetTeamCreationEnabled(v bool)`

SetTeamCreationEnabled sets TeamCreationEnabled field to given value.

### HasTeamCreationEnabled

`func (o *CreateSamlConfigRequestJitConfigOneOf1TeamAssignment) HasTeamCreationEnabled() bool`

HasTeamCreationEnabled returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


