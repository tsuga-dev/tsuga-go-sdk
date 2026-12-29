# SyntheticTestDetailsVariablesInnerAnyOf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name the steps refer to the variable by, as &#x60;{{ NAME }}&#x60;. | 
**Type** | **string** |  | 
**IsSecret** | **bool** | Whether the value is secret: reads never return a secret value, and a secret variable cannot become non-secret. | 

## Methods

### NewSyntheticTestDetailsVariablesInnerAnyOf

`func NewSyntheticTestDetailsVariablesInnerAnyOf(name string, type_ string, isSecret bool, ) *SyntheticTestDetailsVariablesInnerAnyOf`

NewSyntheticTestDetailsVariablesInnerAnyOf instantiates a new SyntheticTestDetailsVariablesInnerAnyOf object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSyntheticTestDetailsVariablesInnerAnyOfWithDefaults

`func NewSyntheticTestDetailsVariablesInnerAnyOfWithDefaults() *SyntheticTestDetailsVariablesInnerAnyOf`

NewSyntheticTestDetailsVariablesInnerAnyOfWithDefaults instantiates a new SyntheticTestDetailsVariablesInnerAnyOf object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *SyntheticTestDetailsVariablesInnerAnyOf) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SyntheticTestDetailsVariablesInnerAnyOf) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SyntheticTestDetailsVariablesInnerAnyOf) SetName(v string)`

SetName sets Name field to given value.


### GetType

`func (o *SyntheticTestDetailsVariablesInnerAnyOf) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SyntheticTestDetailsVariablesInnerAnyOf) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SyntheticTestDetailsVariablesInnerAnyOf) SetType(v string)`

SetType sets Type field to given value.


### GetIsSecret

`func (o *SyntheticTestDetailsVariablesInnerAnyOf) GetIsSecret() bool`

GetIsSecret returns the IsSecret field if non-nil, zero value otherwise.

### GetIsSecretOk

`func (o *SyntheticTestDetailsVariablesInnerAnyOf) GetIsSecretOk() (*bool, bool)`

GetIsSecretOk returns a tuple with the IsSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSecret

`func (o *SyntheticTestDetailsVariablesInnerAnyOf) SetIsSecret(v bool)`

SetIsSecret sets IsSecret field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


