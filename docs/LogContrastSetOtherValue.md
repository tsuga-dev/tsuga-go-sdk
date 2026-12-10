# LogContrastSetOtherValue

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Value** | **string** | The attribute value this row is about. | 
**TargetSupport** | **float32** | Percentage of target logs carrying this value, from 0 to 100. | 
**BaselineSupport** | **float32** | Percentage of baseline logs carrying this value, from 0 to 100. | 

## Methods

### NewLogContrastSetOtherValue

`func NewLogContrastSetOtherValue(value string, targetSupport float32, baselineSupport float32, ) *LogContrastSetOtherValue`

NewLogContrastSetOtherValue instantiates a new LogContrastSetOtherValue object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLogContrastSetOtherValueWithDefaults

`func NewLogContrastSetOtherValueWithDefaults() *LogContrastSetOtherValue`

NewLogContrastSetOtherValueWithDefaults instantiates a new LogContrastSetOtherValue object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValue

`func (o *LogContrastSetOtherValue) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *LogContrastSetOtherValue) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *LogContrastSetOtherValue) SetValue(v string)`

SetValue sets Value field to given value.


### GetTargetSupport

`func (o *LogContrastSetOtherValue) GetTargetSupport() float32`

GetTargetSupport returns the TargetSupport field if non-nil, zero value otherwise.

### GetTargetSupportOk

`func (o *LogContrastSetOtherValue) GetTargetSupportOk() (*float32, bool)`

GetTargetSupportOk returns a tuple with the TargetSupport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetSupport

`func (o *LogContrastSetOtherValue) SetTargetSupport(v float32)`

SetTargetSupport sets TargetSupport field to given value.


### GetBaselineSupport

`func (o *LogContrastSetOtherValue) GetBaselineSupport() float32`

GetBaselineSupport returns the BaselineSupport field if non-nil, zero value otherwise.

### GetBaselineSupportOk

`func (o *LogContrastSetOtherValue) GetBaselineSupportOk() (*float32, bool)`

GetBaselineSupportOk returns a tuple with the BaselineSupport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaselineSupport

`func (o *LogContrastSetOtherValue) SetBaselineSupport(v float32)`

SetBaselineSupport sets BaselineSupport field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


