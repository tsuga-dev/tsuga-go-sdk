# SyntheticTestStepsInnerRetry

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Count** | **float32** | Number of retries after a failed attempt. &#x60;0&#x60; turns retries off. | 
**IntervalMs** | **float32** | Wait between two attempts, in milliseconds. | 

## Methods

### NewSyntheticTestStepsInnerRetry

`func NewSyntheticTestStepsInnerRetry(count float32, intervalMs float32, ) *SyntheticTestStepsInnerRetry`

NewSyntheticTestStepsInnerRetry instantiates a new SyntheticTestStepsInnerRetry object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSyntheticTestStepsInnerRetryWithDefaults

`func NewSyntheticTestStepsInnerRetryWithDefaults() *SyntheticTestStepsInnerRetry`

NewSyntheticTestStepsInnerRetryWithDefaults instantiates a new SyntheticTestStepsInnerRetry object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCount

`func (o *SyntheticTestStepsInnerRetry) GetCount() float32`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *SyntheticTestStepsInnerRetry) GetCountOk() (*float32, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *SyntheticTestStepsInnerRetry) SetCount(v float32)`

SetCount sets Count field to given value.


### GetIntervalMs

`func (o *SyntheticTestStepsInnerRetry) GetIntervalMs() float32`

GetIntervalMs returns the IntervalMs field if non-nil, zero value otherwise.

### GetIntervalMsOk

`func (o *SyntheticTestStepsInnerRetry) GetIntervalMsOk() (*float32, bool)`

GetIntervalMsOk returns a tuple with the IntervalMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntervalMs

`func (o *SyntheticTestStepsInnerRetry) SetIntervalMs(v float32)`

SetIntervalMs sets IntervalMs field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


