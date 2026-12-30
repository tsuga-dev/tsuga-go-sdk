# SyntheticTestAlert

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Priority** | **int32** | Priority of the test&#39;s alerts, from 1 through 5, where 1 is highest priority. | 
**MinNumberOfFailingLocations** | **float32** | The test alerts once at least this many of its locations are failing. | 
**NumberOfConsecutiveFailures** | **float32** | Number of consecutive failed runs after which a location counts as failing. | 
**Message** | Pointer to **string** | Text added to the alert notifications. It can use the template variables of the monitor messages, such as &#x60;{{ alert_title }}&#x60;. | [optional] 

## Methods

### NewSyntheticTestAlert

`func NewSyntheticTestAlert(priority int32, minNumberOfFailingLocations float32, numberOfConsecutiveFailures float32, ) *SyntheticTestAlert`

NewSyntheticTestAlert instantiates a new SyntheticTestAlert object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSyntheticTestAlertWithDefaults

`func NewSyntheticTestAlertWithDefaults() *SyntheticTestAlert`

NewSyntheticTestAlertWithDefaults instantiates a new SyntheticTestAlert object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPriority

`func (o *SyntheticTestAlert) GetPriority() int32`

GetPriority returns the Priority field if non-nil, zero value otherwise.

### GetPriorityOk

`func (o *SyntheticTestAlert) GetPriorityOk() (*int32, bool)`

GetPriorityOk returns a tuple with the Priority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriority

`func (o *SyntheticTestAlert) SetPriority(v int32)`

SetPriority sets Priority field to given value.


### GetMinNumberOfFailingLocations

`func (o *SyntheticTestAlert) GetMinNumberOfFailingLocations() float32`

GetMinNumberOfFailingLocations returns the MinNumberOfFailingLocations field if non-nil, zero value otherwise.

### GetMinNumberOfFailingLocationsOk

`func (o *SyntheticTestAlert) GetMinNumberOfFailingLocationsOk() (*float32, bool)`

GetMinNumberOfFailingLocationsOk returns a tuple with the MinNumberOfFailingLocations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinNumberOfFailingLocations

`func (o *SyntheticTestAlert) SetMinNumberOfFailingLocations(v float32)`

SetMinNumberOfFailingLocations sets MinNumberOfFailingLocations field to given value.


### GetNumberOfConsecutiveFailures

`func (o *SyntheticTestAlert) GetNumberOfConsecutiveFailures() float32`

GetNumberOfConsecutiveFailures returns the NumberOfConsecutiveFailures field if non-nil, zero value otherwise.

### GetNumberOfConsecutiveFailuresOk

`func (o *SyntheticTestAlert) GetNumberOfConsecutiveFailuresOk() (*float32, bool)`

GetNumberOfConsecutiveFailuresOk returns a tuple with the NumberOfConsecutiveFailures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNumberOfConsecutiveFailures

`func (o *SyntheticTestAlert) SetNumberOfConsecutiveFailures(v float32)`

SetNumberOfConsecutiveFailures sets NumberOfConsecutiveFailures field to given value.


### GetMessage

`func (o *SyntheticTestAlert) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *SyntheticTestAlert) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *SyntheticTestAlert) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *SyntheticTestAlert) HasMessage() bool`

HasMessage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


