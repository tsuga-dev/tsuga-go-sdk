# LogCategoricalContrastSet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | The attribute is compared value by value. | 
**Attr** | **string** | Log attribute dot-path this contrast set is about, such as &#x60;context.env&#x60;. | 
**Values** | [**[]LogContrastSetValue**](LogContrastSetValue.md) | Values over-represented in the target group that cleared the lift, support, and significance gates, strongest first. These are the findings. | 
**OtherValues** | [**[]LogContrastSetOtherValue**](LogContrastSetOtherValue.md) | The attribute&#39;s other frequent values in the target group, by target percentage descending, as context for reading &#x60;values&#x60;. Never overlaps &#x60;values&#x60;. | 

## Methods

### NewLogCategoricalContrastSet

`func NewLogCategoricalContrastSet(type_ string, attr string, values []LogContrastSetValue, otherValues []LogContrastSetOtherValue, ) *LogCategoricalContrastSet`

NewLogCategoricalContrastSet instantiates a new LogCategoricalContrastSet object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLogCategoricalContrastSetWithDefaults

`func NewLogCategoricalContrastSetWithDefaults() *LogCategoricalContrastSet`

NewLogCategoricalContrastSetWithDefaults instantiates a new LogCategoricalContrastSet object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *LogCategoricalContrastSet) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *LogCategoricalContrastSet) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *LogCategoricalContrastSet) SetType(v string)`

SetType sets Type field to given value.


### GetAttr

`func (o *LogCategoricalContrastSet) GetAttr() string`

GetAttr returns the Attr field if non-nil, zero value otherwise.

### GetAttrOk

`func (o *LogCategoricalContrastSet) GetAttrOk() (*string, bool)`

GetAttrOk returns a tuple with the Attr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttr

`func (o *LogCategoricalContrastSet) SetAttr(v string)`

SetAttr sets Attr field to given value.


### GetValues

`func (o *LogCategoricalContrastSet) GetValues() []LogContrastSetValue`

GetValues returns the Values field if non-nil, zero value otherwise.

### GetValuesOk

`func (o *LogCategoricalContrastSet) GetValuesOk() (*[]LogContrastSetValue, bool)`

GetValuesOk returns a tuple with the Values field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValues

`func (o *LogCategoricalContrastSet) SetValues(v []LogContrastSetValue)`

SetValues sets Values field to given value.


### GetOtherValues

`func (o *LogCategoricalContrastSet) GetOtherValues() []LogContrastSetOtherValue`

GetOtherValues returns the OtherValues field if non-nil, zero value otherwise.

### GetOtherValuesOk

`func (o *LogCategoricalContrastSet) GetOtherValuesOk() (*[]LogContrastSetOtherValue, bool)`

GetOtherValuesOk returns a tuple with the OtherValues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOtherValues

`func (o *LogCategoricalContrastSet) SetOtherValues(v []LogContrastSetOtherValue)`

SetOtherValues sets OtherValues field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


