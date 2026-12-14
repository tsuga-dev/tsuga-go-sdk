# SensitiveDataScannerRuleLogs

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IsEnabled** | **bool** | Whether the rule scans this data source. | 
**Config** | [**SensitiveDataScannerRuleLogsConfig**](SensitiveDataScannerRuleLogsConfig.md) |  | 

## Methods

### NewSensitiveDataScannerRuleLogs

`func NewSensitiveDataScannerRuleLogs(isEnabled bool, config SensitiveDataScannerRuleLogsConfig, ) *SensitiveDataScannerRuleLogs`

NewSensitiveDataScannerRuleLogs instantiates a new SensitiveDataScannerRuleLogs object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSensitiveDataScannerRuleLogsWithDefaults

`func NewSensitiveDataScannerRuleLogsWithDefaults() *SensitiveDataScannerRuleLogs`

NewSensitiveDataScannerRuleLogsWithDefaults instantiates a new SensitiveDataScannerRuleLogs object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIsEnabled

`func (o *SensitiveDataScannerRuleLogs) GetIsEnabled() bool`

GetIsEnabled returns the IsEnabled field if non-nil, zero value otherwise.

### GetIsEnabledOk

`func (o *SensitiveDataScannerRuleLogs) GetIsEnabledOk() (*bool, bool)`

GetIsEnabledOk returns a tuple with the IsEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsEnabled

`func (o *SensitiveDataScannerRuleLogs) SetIsEnabled(v bool)`

SetIsEnabled sets IsEnabled field to given value.


### GetConfig

`func (o *SensitiveDataScannerRuleLogs) GetConfig() SensitiveDataScannerRuleLogsConfig`

GetConfig returns the Config field if non-nil, zero value otherwise.

### GetConfigOk

`func (o *SensitiveDataScannerRuleLogs) GetConfigOk() (*SensitiveDataScannerRuleLogsConfig, bool)`

GetConfigOk returns a tuple with the Config field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfig

`func (o *SensitiveDataScannerRuleLogs) SetConfig(v SensitiveDataScannerRuleLogsConfig)`

SetConfig sets Config field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


