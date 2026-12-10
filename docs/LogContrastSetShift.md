# LogContrastSetShift

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**QuantileLift** | **float32** | How far apart the two groups are, as a ratio: 1 means no change, 3 means about three times apart. It does not tell which group is larger. Read &#x60;histogram&#x60; for the direction. | 
**Ks** | **float32** | Kolmogorov-Smirnov statistic, from 0 to 1: the largest gap between the two cumulative distributions. | 
**PValue** | **float32** | Probability that a difference this large would occur if the two groups had the same distribution. Smaller is stronger. | 
**TargetSampleCount** | **float32** | Number of target logs that carry the attribute. | 
**BaselineSampleCount** | **float32** | Number of baseline logs that carry the attribute. | 
**Histogram** | [**LogContrastSetHistogram**](LogContrastSetHistogram.md) |  | 

## Methods

### NewLogContrastSetShift

`func NewLogContrastSetShift(quantileLift float32, ks float32, pValue float32, targetSampleCount float32, baselineSampleCount float32, histogram LogContrastSetHistogram, ) *LogContrastSetShift`

NewLogContrastSetShift instantiates a new LogContrastSetShift object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLogContrastSetShiftWithDefaults

`func NewLogContrastSetShiftWithDefaults() *LogContrastSetShift`

NewLogContrastSetShiftWithDefaults instantiates a new LogContrastSetShift object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetQuantileLift

`func (o *LogContrastSetShift) GetQuantileLift() float32`

GetQuantileLift returns the QuantileLift field if non-nil, zero value otherwise.

### GetQuantileLiftOk

`func (o *LogContrastSetShift) GetQuantileLiftOk() (*float32, bool)`

GetQuantileLiftOk returns a tuple with the QuantileLift field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuantileLift

`func (o *LogContrastSetShift) SetQuantileLift(v float32)`

SetQuantileLift sets QuantileLift field to given value.


### GetKs

`func (o *LogContrastSetShift) GetKs() float32`

GetKs returns the Ks field if non-nil, zero value otherwise.

### GetKsOk

`func (o *LogContrastSetShift) GetKsOk() (*float32, bool)`

GetKsOk returns a tuple with the Ks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKs

`func (o *LogContrastSetShift) SetKs(v float32)`

SetKs sets Ks field to given value.


### GetPValue

`func (o *LogContrastSetShift) GetPValue() float32`

GetPValue returns the PValue field if non-nil, zero value otherwise.

### GetPValueOk

`func (o *LogContrastSetShift) GetPValueOk() (*float32, bool)`

GetPValueOk returns a tuple with the PValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPValue

`func (o *LogContrastSetShift) SetPValue(v float32)`

SetPValue sets PValue field to given value.


### GetTargetSampleCount

`func (o *LogContrastSetShift) GetTargetSampleCount() float32`

GetTargetSampleCount returns the TargetSampleCount field if non-nil, zero value otherwise.

### GetTargetSampleCountOk

`func (o *LogContrastSetShift) GetTargetSampleCountOk() (*float32, bool)`

GetTargetSampleCountOk returns a tuple with the TargetSampleCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetSampleCount

`func (o *LogContrastSetShift) SetTargetSampleCount(v float32)`

SetTargetSampleCount sets TargetSampleCount field to given value.


### GetBaselineSampleCount

`func (o *LogContrastSetShift) GetBaselineSampleCount() float32`

GetBaselineSampleCount returns the BaselineSampleCount field if non-nil, zero value otherwise.

### GetBaselineSampleCountOk

`func (o *LogContrastSetShift) GetBaselineSampleCountOk() (*float32, bool)`

GetBaselineSampleCountOk returns a tuple with the BaselineSampleCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaselineSampleCount

`func (o *LogContrastSetShift) SetBaselineSampleCount(v float32)`

SetBaselineSampleCount sets BaselineSampleCount field to given value.


### GetHistogram

`func (o *LogContrastSetShift) GetHistogram() LogContrastSetHistogram`

GetHistogram returns the Histogram field if non-nil, zero value otherwise.

### GetHistogramOk

`func (o *LogContrastSetShift) GetHistogramOk() (*LogContrastSetHistogram, bool)`

GetHistogramOk returns a tuple with the Histogram field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHistogram

`func (o *LogContrastSetShift) SetHistogram(v LogContrastSetHistogram)`

SetHistogram sets Histogram field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


