# DataNormalizerData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Normalizes values as data sizes using byte or bit units | 
**Unit** | **string** | Data size unit of the raw values. Byte units (B, KB, MB, ...) scale in steps of 1000 unless &#x60;base&#x60; is 1024. Bit units (bit, Kibit, Mibit, ...) are binary: values are converted to bytes and scale in steps of 1024 (KiB, MiB, GiB, ...). | 
**Base** | Pointer to **float32** | Display base for byte units. 1000 (default) shows B, KB, MB, ... and 1024 converts the value to bytes and shows it in B, KiB, MiB, ... Bit units ignore it: they always display in base 2. | [optional] 

## Methods

### NewDataNormalizerData

`func NewDataNormalizerData(type_ string, unit string, ) *DataNormalizerData`

NewDataNormalizerData instantiates a new DataNormalizerData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDataNormalizerDataWithDefaults

`func NewDataNormalizerDataWithDefaults() *DataNormalizerData`

NewDataNormalizerDataWithDefaults instantiates a new DataNormalizerData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *DataNormalizerData) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *DataNormalizerData) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *DataNormalizerData) SetType(v string)`

SetType sets Type field to given value.


### GetUnit

`func (o *DataNormalizerData) GetUnit() string`

GetUnit returns the Unit field if non-nil, zero value otherwise.

### GetUnitOk

`func (o *DataNormalizerData) GetUnitOk() (*string, bool)`

GetUnitOk returns a tuple with the Unit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnit

`func (o *DataNormalizerData) SetUnit(v string)`

SetUnit sets Unit field to given value.


### GetBase

`func (o *DataNormalizerData) GetBase() float32`

GetBase returns the Base field if non-nil, zero value otherwise.

### GetBaseOk

`func (o *DataNormalizerData) GetBaseOk() (*float32, bool)`

GetBaseOk returns a tuple with the Base field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBase

`func (o *DataNormalizerData) SetBase(v float32)`

SetBase sets Base field to given value.

### HasBase

`func (o *DataNormalizerData) HasBase() bool`

HasBase returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


