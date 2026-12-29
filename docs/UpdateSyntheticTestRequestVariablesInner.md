# UpdateSyntheticTestRequestVariablesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name the steps refer to the variable by, as &#x60;{{ NAME }}&#x60;. | 
**Type** | **string** |  | 
**IsSecret** | **bool** | Whether the value is secret: reads never return a secret value, and a secret variable cannot become non-secret. | 
**Value** | Pointer to **string** | Value of the variable. Omit it on an update to keep the value the test has for this name, as for a secret that reads do not return. | [optional] 
**RefId** | **string** | ID of the synthetic variable of the test team that this variable stands for. | 

## Methods

### NewUpdateSyntheticTestRequestVariablesInner

`func NewUpdateSyntheticTestRequestVariablesInner(name string, type_ string, isSecret bool, refId string, ) *UpdateSyntheticTestRequestVariablesInner`

NewUpdateSyntheticTestRequestVariablesInner instantiates a new UpdateSyntheticTestRequestVariablesInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateSyntheticTestRequestVariablesInnerWithDefaults

`func NewUpdateSyntheticTestRequestVariablesInnerWithDefaults() *UpdateSyntheticTestRequestVariablesInner`

NewUpdateSyntheticTestRequestVariablesInnerWithDefaults instantiates a new UpdateSyntheticTestRequestVariablesInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *UpdateSyntheticTestRequestVariablesInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateSyntheticTestRequestVariablesInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateSyntheticTestRequestVariablesInner) SetName(v string)`

SetName sets Name field to given value.


### GetType

`func (o *UpdateSyntheticTestRequestVariablesInner) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *UpdateSyntheticTestRequestVariablesInner) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *UpdateSyntheticTestRequestVariablesInner) SetType(v string)`

SetType sets Type field to given value.


### GetIsSecret

`func (o *UpdateSyntheticTestRequestVariablesInner) GetIsSecret() bool`

GetIsSecret returns the IsSecret field if non-nil, zero value otherwise.

### GetIsSecretOk

`func (o *UpdateSyntheticTestRequestVariablesInner) GetIsSecretOk() (*bool, bool)`

GetIsSecretOk returns a tuple with the IsSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSecret

`func (o *UpdateSyntheticTestRequestVariablesInner) SetIsSecret(v bool)`

SetIsSecret sets IsSecret field to given value.


### GetValue

`func (o *UpdateSyntheticTestRequestVariablesInner) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *UpdateSyntheticTestRequestVariablesInner) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *UpdateSyntheticTestRequestVariablesInner) SetValue(v string)`

SetValue sets Value field to given value.

### HasValue

`func (o *UpdateSyntheticTestRequestVariablesInner) HasValue() bool`

HasValue returns a boolean if a field has been set.

### GetRefId

`func (o *UpdateSyntheticTestRequestVariablesInner) GetRefId() string`

GetRefId returns the RefId field if non-nil, zero value otherwise.

### GetRefIdOk

`func (o *UpdateSyntheticTestRequestVariablesInner) GetRefIdOk() (*string, bool)`

GetRefIdOk returns a tuple with the RefId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefId

`func (o *UpdateSyntheticTestRequestVariablesInner) SetRefId(v string)`

SetRefId sets RefId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


