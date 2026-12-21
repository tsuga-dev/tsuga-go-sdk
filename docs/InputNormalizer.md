# InputNormalizer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Normalizes values as durations using standard time units | 
**Unit** | **string** | Text label describing the custom unit. Must not be empty. | 
**Base** | Pointer to **float32** | Display base for byte units. 1000 (default) shows B, KB, MB, ... and 1024 converts the value to bytes and shows it in B, KiB, MiB, ... Bit units ignore it: they always display in base 2. | [optional] 

## Methods

### NewInputNormalizer

`func NewInputNormalizer(type_ string, unit string, ) *InputNormalizer`

NewInputNormalizer instantiates a new InputNormalizer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInputNormalizerWithDefaults

`func NewInputNormalizerWithDefaults() *InputNormalizer`

NewInputNormalizerWithDefaults instantiates a new InputNormalizer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *InputNormalizer) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *InputNormalizer) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *InputNormalizer) SetType(v string)`

SetType sets Type field to given value.


### GetUnit

`func (o *InputNormalizer) GetUnit() string`

GetUnit returns the Unit field if non-nil, zero value otherwise.

### GetUnitOk

`func (o *InputNormalizer) GetUnitOk() (*string, bool)`

GetUnitOk returns a tuple with the Unit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnit

`func (o *InputNormalizer) SetUnit(v string)`

SetUnit sets Unit field to given value.


### GetBase

`func (o *InputNormalizer) GetBase() float32`

GetBase returns the Base field if non-nil, zero value otherwise.

### GetBaseOk

`func (o *InputNormalizer) GetBaseOk() (*float32, bool)`

GetBaseOk returns a tuple with the Base field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBase

`func (o *InputNormalizer) SetBase(v float32)`

SetBase sets Base field to given value.

### HasBase

`func (o *InputNormalizer) HasBase() bool`

HasBase returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


