# UpdateSyntheticVariableRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Name the synthetic tests of the team give the variable when they use it. | [optional] 
**IsSecret** | Pointer to **bool** | Set this to &#x60;true&#x60; to make the value secret. Omit it to leave it unchanged. | [optional] 
**Value** | Pointer to **string** | Value of the variable. | [optional] 

## Methods

### NewUpdateSyntheticVariableRequest

`func NewUpdateSyntheticVariableRequest() *UpdateSyntheticVariableRequest`

NewUpdateSyntheticVariableRequest instantiates a new UpdateSyntheticVariableRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateSyntheticVariableRequestWithDefaults

`func NewUpdateSyntheticVariableRequestWithDefaults() *UpdateSyntheticVariableRequest`

NewUpdateSyntheticVariableRequestWithDefaults instantiates a new UpdateSyntheticVariableRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *UpdateSyntheticVariableRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateSyntheticVariableRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateSyntheticVariableRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *UpdateSyntheticVariableRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetIsSecret

`func (o *UpdateSyntheticVariableRequest) GetIsSecret() bool`

GetIsSecret returns the IsSecret field if non-nil, zero value otherwise.

### GetIsSecretOk

`func (o *UpdateSyntheticVariableRequest) GetIsSecretOk() (*bool, bool)`

GetIsSecretOk returns a tuple with the IsSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSecret

`func (o *UpdateSyntheticVariableRequest) SetIsSecret(v bool)`

SetIsSecret sets IsSecret field to given value.

### HasIsSecret

`func (o *UpdateSyntheticVariableRequest) HasIsSecret() bool`

HasIsSecret returns a boolean if a field has been set.

### GetValue

`func (o *UpdateSyntheticVariableRequest) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *UpdateSyntheticVariableRequest) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *UpdateSyntheticVariableRequest) SetValue(v string)`

SetValue sets Value field to given value.

### HasValue

`func (o *UpdateSyntheticVariableRequest) HasValue() bool`

HasValue returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


