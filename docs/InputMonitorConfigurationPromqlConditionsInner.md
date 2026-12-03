# InputMonitorConfigurationPromqlConditionsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Operator** | **string** | Comparison operator applied to the PromQL query&#39;s result. | 
**Threshold** | **float32** | Numeric threshold value used by the comparison. May be negative when the query&#39;s result can be below zero. | 

## Methods

### NewInputMonitorConfigurationPromqlConditionsInner

`func NewInputMonitorConfigurationPromqlConditionsInner(operator string, threshold float32, ) *InputMonitorConfigurationPromqlConditionsInner`

NewInputMonitorConfigurationPromqlConditionsInner instantiates a new InputMonitorConfigurationPromqlConditionsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInputMonitorConfigurationPromqlConditionsInnerWithDefaults

`func NewInputMonitorConfigurationPromqlConditionsInnerWithDefaults() *InputMonitorConfigurationPromqlConditionsInner`

NewInputMonitorConfigurationPromqlConditionsInnerWithDefaults instantiates a new InputMonitorConfigurationPromqlConditionsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOperator

`func (o *InputMonitorConfigurationPromqlConditionsInner) GetOperator() string`

GetOperator returns the Operator field if non-nil, zero value otherwise.

### GetOperatorOk

`func (o *InputMonitorConfigurationPromqlConditionsInner) GetOperatorOk() (*string, bool)`

GetOperatorOk returns a tuple with the Operator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperator

`func (o *InputMonitorConfigurationPromqlConditionsInner) SetOperator(v string)`

SetOperator sets Operator field to given value.


### GetThreshold

`func (o *InputMonitorConfigurationPromqlConditionsInner) GetThreshold() float32`

GetThreshold returns the Threshold field if non-nil, zero value otherwise.

### GetThresholdOk

`func (o *InputMonitorConfigurationPromqlConditionsInner) GetThresholdOk() (*float32, bool)`

GetThresholdOk returns a tuple with the Threshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThreshold

`func (o *InputMonitorConfigurationPromqlConditionsInner) SetThreshold(v float32)`

SetThreshold sets Threshold field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


