# TokenOutput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**Values** | **[]string** | The distinct values found at this position | 
**Value** | [**[]TokenOutput**](TokenOutput.md) | Pattern of the field&#39;s values | 
**Min** | **float32** | Smallest number found at this position | 
**Max** | **float32** | Largest number found at this position | 
**Key** | **[]string** | Path of the field, one segment per nesting level | 

## Methods

### NewTokenOutput

`func NewTokenOutput(type_ string, values []string, value []TokenOutput, min float32, max float32, key []string, ) *TokenOutput`

NewTokenOutput instantiates a new TokenOutput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTokenOutputWithDefaults

`func NewTokenOutputWithDefaults() *TokenOutput`

NewTokenOutputWithDefaults instantiates a new TokenOutput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *TokenOutput) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *TokenOutput) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *TokenOutput) SetType(v string)`

SetType sets Type field to given value.


### GetValues

`func (o *TokenOutput) GetValues() []string`

GetValues returns the Values field if non-nil, zero value otherwise.

### GetValuesOk

`func (o *TokenOutput) GetValuesOk() (*[]string, bool)`

GetValuesOk returns a tuple with the Values field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValues

`func (o *TokenOutput) SetValues(v []string)`

SetValues sets Values field to given value.


### GetValue

`func (o *TokenOutput) GetValue() []TokenOutput`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *TokenOutput) GetValueOk() (*[]TokenOutput, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *TokenOutput) SetValue(v []TokenOutput)`

SetValue sets Value field to given value.


### GetMin

`func (o *TokenOutput) GetMin() float32`

GetMin returns the Min field if non-nil, zero value otherwise.

### GetMinOk

`func (o *TokenOutput) GetMinOk() (*float32, bool)`

GetMinOk returns a tuple with the Min field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMin

`func (o *TokenOutput) SetMin(v float32)`

SetMin sets Min field to given value.


### GetMax

`func (o *TokenOutput) GetMax() float32`

GetMax returns the Max field if non-nil, zero value otherwise.

### GetMaxOk

`func (o *TokenOutput) GetMaxOk() (*float32, bool)`

GetMaxOk returns a tuple with the Max field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMax

`func (o *TokenOutput) SetMax(v float32)`

SetMax sets Max field to given value.


### GetKey

`func (o *TokenOutput) GetKey() []string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *TokenOutput) GetKeyOk() (*[]string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *TokenOutput) SetKey(v []string)`

SetKey sets Key field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


