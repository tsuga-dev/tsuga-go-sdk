# FindLogContrastSetsResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ContrastSets** | [**[]FindLogContrastSetsResponseDataContrastSetsInner**](FindLogContrastSetsResponseDataContrastSetsInner.md) | One entry per attribute that separates the two groups, strongest first. Read &#x60;type&#x60; first: a categorical entry lists values, a distribution entry describes how a numeric attribute shifted. An attribute with the same value strings as a stronger entry is left out, so two boolean attributes appear as one entry. Empty when nothing cleared the gates, which means the target and the baseline look alike on the attributes tested. | 
**TargetGroupCount** | **float32** | Number of logs matched by the target group filter over its time range. Not a sample: it is a plain count over the whole group. | 
**BaselineGroupCount** | **float32** | Number of logs matched by the baseline group filter over its time range. Not a sample: it is a plain count over the whole group. | 
**FailedAttributeCount** | **float32** | Number of candidate attributes Tsuga dropped because a query for them failed. Those attributes were not tested at all, so a high count next to an empty &#x60;contrastSets&#x60; means the comparison was incomplete, not that the two groups are alike. | 

## Methods

### NewFindLogContrastSetsResponseData

`func NewFindLogContrastSetsResponseData(contrastSets []FindLogContrastSetsResponseDataContrastSetsInner, targetGroupCount float32, baselineGroupCount float32, failedAttributeCount float32, ) *FindLogContrastSetsResponseData`

NewFindLogContrastSetsResponseData instantiates a new FindLogContrastSetsResponseData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFindLogContrastSetsResponseDataWithDefaults

`func NewFindLogContrastSetsResponseDataWithDefaults() *FindLogContrastSetsResponseData`

NewFindLogContrastSetsResponseDataWithDefaults instantiates a new FindLogContrastSetsResponseData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContrastSets

`func (o *FindLogContrastSetsResponseData) GetContrastSets() []FindLogContrastSetsResponseDataContrastSetsInner`

GetContrastSets returns the ContrastSets field if non-nil, zero value otherwise.

### GetContrastSetsOk

`func (o *FindLogContrastSetsResponseData) GetContrastSetsOk() (*[]FindLogContrastSetsResponseDataContrastSetsInner, bool)`

GetContrastSetsOk returns a tuple with the ContrastSets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContrastSets

`func (o *FindLogContrastSetsResponseData) SetContrastSets(v []FindLogContrastSetsResponseDataContrastSetsInner)`

SetContrastSets sets ContrastSets field to given value.


### GetTargetGroupCount

`func (o *FindLogContrastSetsResponseData) GetTargetGroupCount() float32`

GetTargetGroupCount returns the TargetGroupCount field if non-nil, zero value otherwise.

### GetTargetGroupCountOk

`func (o *FindLogContrastSetsResponseData) GetTargetGroupCountOk() (*float32, bool)`

GetTargetGroupCountOk returns a tuple with the TargetGroupCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetGroupCount

`func (o *FindLogContrastSetsResponseData) SetTargetGroupCount(v float32)`

SetTargetGroupCount sets TargetGroupCount field to given value.


### GetBaselineGroupCount

`func (o *FindLogContrastSetsResponseData) GetBaselineGroupCount() float32`

GetBaselineGroupCount returns the BaselineGroupCount field if non-nil, zero value otherwise.

### GetBaselineGroupCountOk

`func (o *FindLogContrastSetsResponseData) GetBaselineGroupCountOk() (*float32, bool)`

GetBaselineGroupCountOk returns a tuple with the BaselineGroupCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaselineGroupCount

`func (o *FindLogContrastSetsResponseData) SetBaselineGroupCount(v float32)`

SetBaselineGroupCount sets BaselineGroupCount field to given value.


### GetFailedAttributeCount

`func (o *FindLogContrastSetsResponseData) GetFailedAttributeCount() float32`

GetFailedAttributeCount returns the FailedAttributeCount field if non-nil, zero value otherwise.

### GetFailedAttributeCountOk

`func (o *FindLogContrastSetsResponseData) GetFailedAttributeCountOk() (*float32, bool)`

GetFailedAttributeCountOk returns a tuple with the FailedAttributeCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailedAttributeCount

`func (o *FindLogContrastSetsResponseData) SetFailedAttributeCount(v float32)`

SetFailedAttributeCount sets FailedAttributeCount field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


