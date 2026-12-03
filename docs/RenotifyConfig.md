# RenotifyConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Mode** | **string** | Renotification mode. &#x60;each&#x60; sends repeat notifications for each matching monitor alert that remains in a configured state. | 
**RenotificationStates** | **[]string** | Monitor alert states that trigger repeat notifications while the target remains configured for renotification. | 
**RenotifyIntervalMinutes** | **int32** | Minimum number of minutes to wait after the previous notification. | 

## Methods

### NewRenotifyConfig

`func NewRenotifyConfig(mode string, renotificationStates []string, renotifyIntervalMinutes int32, ) *RenotifyConfig`

NewRenotifyConfig instantiates a new RenotifyConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRenotifyConfigWithDefaults

`func NewRenotifyConfigWithDefaults() *RenotifyConfig`

NewRenotifyConfigWithDefaults instantiates a new RenotifyConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMode

`func (o *RenotifyConfig) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *RenotifyConfig) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *RenotifyConfig) SetMode(v string)`

SetMode sets Mode field to given value.


### GetRenotificationStates

`func (o *RenotifyConfig) GetRenotificationStates() []string`

GetRenotificationStates returns the RenotificationStates field if non-nil, zero value otherwise.

### GetRenotificationStatesOk

`func (o *RenotifyConfig) GetRenotificationStatesOk() (*[]string, bool)`

GetRenotificationStatesOk returns a tuple with the RenotificationStates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRenotificationStates

`func (o *RenotifyConfig) SetRenotificationStates(v []string)`

SetRenotificationStates sets RenotificationStates field to given value.


### GetRenotifyIntervalMinutes

`func (o *RenotifyConfig) GetRenotifyIntervalMinutes() int32`

GetRenotifyIntervalMinutes returns the RenotifyIntervalMinutes field if non-nil, zero value otherwise.

### GetRenotifyIntervalMinutesOk

`func (o *RenotifyConfig) GetRenotifyIntervalMinutesOk() (*int32, bool)`

GetRenotifyIntervalMinutesOk returns a tuple with the RenotifyIntervalMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRenotifyIntervalMinutes

`func (o *RenotifyConfig) SetRenotifyIntervalMinutes(v int32)`

SetRenotifyIntervalMinutes sets RenotifyIntervalMinutes field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


