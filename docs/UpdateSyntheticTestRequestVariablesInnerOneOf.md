# UpdateSyntheticTestRequestVariablesInnerOneOf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name the steps refer to the variable by, as &#x60;{{ NAME }}&#x60;. | 
**Type** | **string** |  | 
**IsSecret** | **bool** | Whether the value is secret: reads never return a secret value, and a secret variable cannot become non-secret. | 
**Value** | Pointer to **string** | Value of the variable. Omit it on an update to keep the value the test has for this name, as for a secret that reads do not return. | [optional] 

## Methods

### NewUpdateSyntheticTestRequestVariablesInnerOneOf

`func NewUpdateSyntheticTestRequestVariablesInnerOneOf(name string, type_ string, isSecret bool, ) *UpdateSyntheticTestRequestVariablesInnerOneOf`

NewUpdateSyntheticTestRequestVariablesInnerOneOf instantiates a new UpdateSyntheticTestRequestVariablesInnerOneOf object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateSyntheticTestRequestVariablesInnerOneOfWithDefaults

`func NewUpdateSyntheticTestRequestVariablesInnerOneOfWithDefaults() *UpdateSyntheticTestRequestVariablesInnerOneOf`

NewUpdateSyntheticTestRequestVariablesInnerOneOfWithDefaults instantiates a new UpdateSyntheticTestRequestVariablesInnerOneOf object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *UpdateSyntheticTestRequestVariablesInnerOneOf) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateSyntheticTestRequestVariablesInnerOneOf) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateSyntheticTestRequestVariablesInnerOneOf) SetName(v string)`

SetName sets Name field to given value.


### GetType

`func (o *UpdateSyntheticTestRequestVariablesInnerOneOf) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *UpdateSyntheticTestRequestVariablesInnerOneOf) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *UpdateSyntheticTestRequestVariablesInnerOneOf) SetType(v string)`

SetType sets Type field to given value.


### GetIsSecret

`func (o *UpdateSyntheticTestRequestVariablesInnerOneOf) GetIsSecret() bool`

GetIsSecret returns the IsSecret field if non-nil, zero value otherwise.

### GetIsSecretOk

`func (o *UpdateSyntheticTestRequestVariablesInnerOneOf) GetIsSecretOk() (*bool, bool)`

GetIsSecretOk returns a tuple with the IsSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSecret

`func (o *UpdateSyntheticTestRequestVariablesInnerOneOf) SetIsSecret(v bool)`

SetIsSecret sets IsSecret field to given value.


### GetValue

`func (o *UpdateSyntheticTestRequestVariablesInnerOneOf) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *UpdateSyntheticTestRequestVariablesInnerOneOf) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *UpdateSyntheticTestRequestVariablesInnerOneOf) SetValue(v string)`

SetValue sets Value field to given value.

### HasValue

`func (o *UpdateSyntheticTestRequestVariablesInnerOneOf) HasValue() bool`

HasValue returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


