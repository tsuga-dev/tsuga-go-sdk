# ThresholdMarker

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** | Kind of marker. Markers without a type are lines. | [optional] 
**Value** | Pointer to **float32** | Line markers: y-axis value where the line is drawn | [optional] 
**Min** | Pointer to **float32** | Range markers: y-axis value where the range starts. Omitted, the range has no lower bound. | [optional] 
**Max** | Pointer to **float32** | Range markers: y-axis value where the range ends. Omitted, the range has no upper bound. | [optional] 
**Level** | **string** | Level applied to the threshold marker | 

## Methods

### NewThresholdMarker

`func NewThresholdMarker(level string, ) *ThresholdMarker`

NewThresholdMarker instantiates a new ThresholdMarker object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewThresholdMarkerWithDefaults

`func NewThresholdMarkerWithDefaults() *ThresholdMarker`

NewThresholdMarkerWithDefaults instantiates a new ThresholdMarker object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *ThresholdMarker) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ThresholdMarker) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ThresholdMarker) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *ThresholdMarker) HasType() bool`

HasType returns a boolean if a field has been set.

### GetValue

`func (o *ThresholdMarker) GetValue() float32`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *ThresholdMarker) GetValueOk() (*float32, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *ThresholdMarker) SetValue(v float32)`

SetValue sets Value field to given value.

### HasValue

`func (o *ThresholdMarker) HasValue() bool`

HasValue returns a boolean if a field has been set.

### GetMin

`func (o *ThresholdMarker) GetMin() float32`

GetMin returns the Min field if non-nil, zero value otherwise.

### GetMinOk

`func (o *ThresholdMarker) GetMinOk() (*float32, bool)`

GetMinOk returns a tuple with the Min field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMin

`func (o *ThresholdMarker) SetMin(v float32)`

SetMin sets Min field to given value.

### HasMin

`func (o *ThresholdMarker) HasMin() bool`

HasMin returns a boolean if a field has been set.

### GetMax

`func (o *ThresholdMarker) GetMax() float32`

GetMax returns the Max field if non-nil, zero value otherwise.

### GetMaxOk

`func (o *ThresholdMarker) GetMaxOk() (*float32, bool)`

GetMaxOk returns a tuple with the Max field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMax

`func (o *ThresholdMarker) SetMax(v float32)`

SetMax sets Max field to given value.

### HasMax

`func (o *ThresholdMarker) HasMax() bool`

HasMax returns a boolean if a field has been set.

### GetLevel

`func (o *ThresholdMarker) GetLevel() string`

GetLevel returns the Level field if non-nil, zero value otherwise.

### GetLevelOk

`func (o *ThresholdMarker) GetLevelOk() (*string, bool)`

GetLevelOk returns a tuple with the Level field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLevel

`func (o *ThresholdMarker) SetLevel(v string)`

SetLevel sets Level field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


