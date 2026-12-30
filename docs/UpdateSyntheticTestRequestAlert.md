# UpdateSyntheticTestRequestAlert

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Priority** | **int32** | Priority of the test&#39;s alerts, from 1 through 5, where 1 is highest priority. | 
**MinNumberOfFailingLocations** | **int32** | The test alerts once at least this many of its locations are failing. At most the number of locations of the test. | 
**NumberOfConsecutiveFailures** | **int32** | Number of consecutive failed runs after which a location counts as failing. | 
**Message** | Pointer to **string** | Text added to the alert notifications. It can use the template variables of the monitor messages, such as &#x60;{{ alert_title }}&#x60;. | [optional] 

## Methods

### NewUpdateSyntheticTestRequestAlert

`func NewUpdateSyntheticTestRequestAlert(priority int32, minNumberOfFailingLocations int32, numberOfConsecutiveFailures int32, ) *UpdateSyntheticTestRequestAlert`

NewUpdateSyntheticTestRequestAlert instantiates a new UpdateSyntheticTestRequestAlert object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateSyntheticTestRequestAlertWithDefaults

`func NewUpdateSyntheticTestRequestAlertWithDefaults() *UpdateSyntheticTestRequestAlert`

NewUpdateSyntheticTestRequestAlertWithDefaults instantiates a new UpdateSyntheticTestRequestAlert object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPriority

`func (o *UpdateSyntheticTestRequestAlert) GetPriority() int32`

GetPriority returns the Priority field if non-nil, zero value otherwise.

### GetPriorityOk

`func (o *UpdateSyntheticTestRequestAlert) GetPriorityOk() (*int32, bool)`

GetPriorityOk returns a tuple with the Priority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriority

`func (o *UpdateSyntheticTestRequestAlert) SetPriority(v int32)`

SetPriority sets Priority field to given value.


### GetMinNumberOfFailingLocations

`func (o *UpdateSyntheticTestRequestAlert) GetMinNumberOfFailingLocations() int32`

GetMinNumberOfFailingLocations returns the MinNumberOfFailingLocations field if non-nil, zero value otherwise.

### GetMinNumberOfFailingLocationsOk

`func (o *UpdateSyntheticTestRequestAlert) GetMinNumberOfFailingLocationsOk() (*int32, bool)`

GetMinNumberOfFailingLocationsOk returns a tuple with the MinNumberOfFailingLocations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinNumberOfFailingLocations

`func (o *UpdateSyntheticTestRequestAlert) SetMinNumberOfFailingLocations(v int32)`

SetMinNumberOfFailingLocations sets MinNumberOfFailingLocations field to given value.


### GetNumberOfConsecutiveFailures

`func (o *UpdateSyntheticTestRequestAlert) GetNumberOfConsecutiveFailures() int32`

GetNumberOfConsecutiveFailures returns the NumberOfConsecutiveFailures field if non-nil, zero value otherwise.

### GetNumberOfConsecutiveFailuresOk

`func (o *UpdateSyntheticTestRequestAlert) GetNumberOfConsecutiveFailuresOk() (*int32, bool)`

GetNumberOfConsecutiveFailuresOk returns a tuple with the NumberOfConsecutiveFailures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNumberOfConsecutiveFailures

`func (o *UpdateSyntheticTestRequestAlert) SetNumberOfConsecutiveFailures(v int32)`

SetNumberOfConsecutiveFailures sets NumberOfConsecutiveFailures field to given value.


### GetMessage

`func (o *UpdateSyntheticTestRequestAlert) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *UpdateSyntheticTestRequestAlert) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *UpdateSyntheticTestRequestAlert) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *UpdateSyntheticTestRequestAlert) HasMessage() bool`

HasMessage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


