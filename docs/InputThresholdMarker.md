# InputThresholdMarker

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** | Kind of marker. Markers without a type are lines. | [optional] 
**Value** | Pointer to **float32** | Line markers: y-axis value where the line is drawn | [optional] 
**Min** | Pointer to **float32** | Range markers: y-axis value where the range starts. Omitted, the range has no lower bound. | [optional] 
**Max** | Pointer to **float32** | Range markers: y-axis value where the range ends. Omitted, the range has no upper bound. | [optional] 
**Level** | **string** | Level applied to the threshold marker | 

## Methods

### NewInputThresholdMarker

`func NewInputThresholdMarker(level string, ) *InputThresholdMarker`

NewInputThresholdMarker instantiates a new InputThresholdMarker object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInputThresholdMarkerWithDefaults

`func NewInputThresholdMarkerWithDefaults() *InputThresholdMarker`

NewInputThresholdMarkerWithDefaults instantiates a new InputThresholdMarker object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *InputThresholdMarker) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *InputThresholdMarker) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *InputThresholdMarker) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *InputThresholdMarker) HasType() bool`

HasType returns a boolean if a field has been set.

### GetValue

`func (o *InputThresholdMarker) GetValue() float32`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *InputThresholdMarker) GetValueOk() (*float32, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *InputThresholdMarker) SetValue(v float32)`

SetValue sets Value field to given value.

### HasValue

`func (o *InputThresholdMarker) HasValue() bool`

HasValue returns a boolean if a field has been set.

### GetMin

`func (o *InputThresholdMarker) GetMin() float32`

GetMin returns the Min field if non-nil, zero value otherwise.

### GetMinOk

`func (o *InputThresholdMarker) GetMinOk() (*float32, bool)`

GetMinOk returns a tuple with the Min field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMin

`func (o *InputThresholdMarker) SetMin(v float32)`

SetMin sets Min field to given value.

### HasMin

`func (o *InputThresholdMarker) HasMin() bool`

HasMin returns a boolean if a field has been set.

### GetMax

`func (o *InputThresholdMarker) GetMax() float32`

GetMax returns the Max field if non-nil, zero value otherwise.

### GetMaxOk

`func (o *InputThresholdMarker) GetMaxOk() (*float32, bool)`

GetMaxOk returns a tuple with the Max field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMax

`func (o *InputThresholdMarker) SetMax(v float32)`

SetMax sets Max field to given value.

### HasMax

`func (o *InputThresholdMarker) HasMax() bool`

HasMax returns a boolean if a field has been set.

### GetLevel

`func (o *InputThresholdMarker) GetLevel() string`

GetLevel returns the Level field if non-nil, zero value otherwise.

### GetLevelOk

`func (o *InputThresholdMarker) GetLevelOk() (*string, bool)`

GetLevelOk returns a tuple with the Level field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLevel

`func (o *InputThresholdMarker) SetLevel(v string)`

SetLevel sets Level field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


