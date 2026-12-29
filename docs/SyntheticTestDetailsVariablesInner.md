# SyntheticTestDetailsVariablesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name the steps refer to the variable by, as &#x60;{{ NAME }}&#x60;. | 
**Type** | **string** |  | 
**IsSecret** | **bool** | Whether the value is secret: reads never return a secret value, and a secret variable cannot become non-secret. | 
**Value** | **string** | Value of the variable. | 
**RefId** | **string** | ID of the synthetic variable of the test team that this variable stands for. | 

## Methods

### NewSyntheticTestDetailsVariablesInner

`func NewSyntheticTestDetailsVariablesInner(name string, type_ string, isSecret bool, value string, refId string, ) *SyntheticTestDetailsVariablesInner`

NewSyntheticTestDetailsVariablesInner instantiates a new SyntheticTestDetailsVariablesInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSyntheticTestDetailsVariablesInnerWithDefaults

`func NewSyntheticTestDetailsVariablesInnerWithDefaults() *SyntheticTestDetailsVariablesInner`

NewSyntheticTestDetailsVariablesInnerWithDefaults instantiates a new SyntheticTestDetailsVariablesInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *SyntheticTestDetailsVariablesInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SyntheticTestDetailsVariablesInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SyntheticTestDetailsVariablesInner) SetName(v string)`

SetName sets Name field to given value.


### GetType

`func (o *SyntheticTestDetailsVariablesInner) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SyntheticTestDetailsVariablesInner) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SyntheticTestDetailsVariablesInner) SetType(v string)`

SetType sets Type field to given value.


### GetIsSecret

`func (o *SyntheticTestDetailsVariablesInner) GetIsSecret() bool`

GetIsSecret returns the IsSecret field if non-nil, zero value otherwise.

### GetIsSecretOk

`func (o *SyntheticTestDetailsVariablesInner) GetIsSecretOk() (*bool, bool)`

GetIsSecretOk returns a tuple with the IsSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSecret

`func (o *SyntheticTestDetailsVariablesInner) SetIsSecret(v bool)`

SetIsSecret sets IsSecret field to given value.


### GetValue

`func (o *SyntheticTestDetailsVariablesInner) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *SyntheticTestDetailsVariablesInner) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *SyntheticTestDetailsVariablesInner) SetValue(v string)`

SetValue sets Value field to given value.


### GetRefId

`func (o *SyntheticTestDetailsVariablesInner) GetRefId() string`

GetRefId returns the RefId field if non-nil, zero value otherwise.

### GetRefIdOk

`func (o *SyntheticTestDetailsVariablesInner) GetRefIdOk() (*string, bool)`

GetRefIdOk returns a tuple with the RefId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefId

`func (o *SyntheticTestDetailsVariablesInner) SetRefId(v string)`

SetRefId sets RefId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


