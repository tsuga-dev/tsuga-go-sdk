# InputGeomapColorThreshold

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**From** | **float32** | Lower bound of the color band, on the raw query value before the unit is applied. The band runs up to the next one. | 
**Color** | **string** | Color of the countries whose value falls in the band | 

## Methods

### NewInputGeomapColorThreshold

`func NewInputGeomapColorThreshold(from float32, color string, ) *InputGeomapColorThreshold`

NewInputGeomapColorThreshold instantiates a new InputGeomapColorThreshold object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInputGeomapColorThresholdWithDefaults

`func NewInputGeomapColorThresholdWithDefaults() *InputGeomapColorThreshold`

NewInputGeomapColorThresholdWithDefaults instantiates a new InputGeomapColorThreshold object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFrom

`func (o *InputGeomapColorThreshold) GetFrom() float32`

GetFrom returns the From field if non-nil, zero value otherwise.

### GetFromOk

`func (o *InputGeomapColorThreshold) GetFromOk() (*float32, bool)`

GetFromOk returns a tuple with the From field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrom

`func (o *InputGeomapColorThreshold) SetFrom(v float32)`

SetFrom sets From field to given value.


### GetColor

`func (o *InputGeomapColorThreshold) GetColor() string`

GetColor returns the Color field if non-nil, zero value otherwise.

### GetColorOk

`func (o *InputGeomapColorThreshold) GetColorOk() (*string, bool)`

GetColorOk returns a tuple with the Color field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColor

`func (o *InputGeomapColorThreshold) SetColor(v string)`

SetColor sets Color field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


