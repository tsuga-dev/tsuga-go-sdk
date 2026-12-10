# LogDistributionContrastSet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | The attribute is numeric, such as a duration, and is compared by the shape of its values. | 
**Attr** | **string** | Log attribute dot-path this contrast set is about, such as &#x60;context.env&#x60;. | 
**Shift** | [**LogContrastSetShift**](LogContrastSetShift.md) |  | 

## Methods

### NewLogDistributionContrastSet

`func NewLogDistributionContrastSet(type_ string, attr string, shift LogContrastSetShift, ) *LogDistributionContrastSet`

NewLogDistributionContrastSet instantiates a new LogDistributionContrastSet object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLogDistributionContrastSetWithDefaults

`func NewLogDistributionContrastSetWithDefaults() *LogDistributionContrastSet`

NewLogDistributionContrastSetWithDefaults instantiates a new LogDistributionContrastSet object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *LogDistributionContrastSet) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *LogDistributionContrastSet) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *LogDistributionContrastSet) SetType(v string)`

SetType sets Type field to given value.


### GetAttr

`func (o *LogDistributionContrastSet) GetAttr() string`

GetAttr returns the Attr field if non-nil, zero value otherwise.

### GetAttrOk

`func (o *LogDistributionContrastSet) GetAttrOk() (*string, bool)`

GetAttrOk returns a tuple with the Attr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttr

`func (o *LogDistributionContrastSet) SetAttr(v string)`

SetAttr sets Attr field to given value.


### GetShift

`func (o *LogDistributionContrastSet) GetShift() LogContrastSetShift`

GetShift returns the Shift field if non-nil, zero value otherwise.

### GetShiftOk

`func (o *LogDistributionContrastSet) GetShiftOk() (*LogContrastSetShift, bool)`

GetShiftOk returns a tuple with the Shift field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShift

`func (o *LogDistributionContrastSet) SetShift(v LogContrastSetShift)`

SetShift sets Shift field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


