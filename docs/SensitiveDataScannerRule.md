# SensitiveDataScannerRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **string** | Unique key of the rule in the Tsuga catalog of sensitive data scanner rules. | 
**Name** | **string** | Display name of the rule. | 
**Category** | **string** | Kind of sensitive data the rule detects. | 
**Example** | **string** | Sample value the rule matches. | 
**Regexp** | Pointer to **string** | Regular expression that detects the sensitive data. | [optional] 
**Logs** | [**SensitiveDataScannerRuleLogs**](SensitiveDataScannerRuleLogs.md) |  | 
**Spans** | [**SensitiveDataScannerRuleLogs**](SensitiveDataScannerRuleLogs.md) |  | 

## Methods

### NewSensitiveDataScannerRule

`func NewSensitiveDataScannerRule(key string, name string, category string, example string, logs SensitiveDataScannerRuleLogs, spans SensitiveDataScannerRuleLogs, ) *SensitiveDataScannerRule`

NewSensitiveDataScannerRule instantiates a new SensitiveDataScannerRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSensitiveDataScannerRuleWithDefaults

`func NewSensitiveDataScannerRuleWithDefaults() *SensitiveDataScannerRule`

NewSensitiveDataScannerRuleWithDefaults instantiates a new SensitiveDataScannerRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *SensitiveDataScannerRule) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *SensitiveDataScannerRule) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *SensitiveDataScannerRule) SetKey(v string)`

SetKey sets Key field to given value.


### GetName

`func (o *SensitiveDataScannerRule) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SensitiveDataScannerRule) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SensitiveDataScannerRule) SetName(v string)`

SetName sets Name field to given value.


### GetCategory

`func (o *SensitiveDataScannerRule) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *SensitiveDataScannerRule) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *SensitiveDataScannerRule) SetCategory(v string)`

SetCategory sets Category field to given value.


### GetExample

`func (o *SensitiveDataScannerRule) GetExample() string`

GetExample returns the Example field if non-nil, zero value otherwise.

### GetExampleOk

`func (o *SensitiveDataScannerRule) GetExampleOk() (*string, bool)`

GetExampleOk returns a tuple with the Example field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExample

`func (o *SensitiveDataScannerRule) SetExample(v string)`

SetExample sets Example field to given value.


### GetRegexp

`func (o *SensitiveDataScannerRule) GetRegexp() string`

GetRegexp returns the Regexp field if non-nil, zero value otherwise.

### GetRegexpOk

`func (o *SensitiveDataScannerRule) GetRegexpOk() (*string, bool)`

GetRegexpOk returns a tuple with the Regexp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegexp

`func (o *SensitiveDataScannerRule) SetRegexp(v string)`

SetRegexp sets Regexp field to given value.

### HasRegexp

`func (o *SensitiveDataScannerRule) HasRegexp() bool`

HasRegexp returns a boolean if a field has been set.

### GetLogs

`func (o *SensitiveDataScannerRule) GetLogs() SensitiveDataScannerRuleLogs`

GetLogs returns the Logs field if non-nil, zero value otherwise.

### GetLogsOk

`func (o *SensitiveDataScannerRule) GetLogsOk() (*SensitiveDataScannerRuleLogs, bool)`

GetLogsOk returns a tuple with the Logs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogs

`func (o *SensitiveDataScannerRule) SetLogs(v SensitiveDataScannerRuleLogs)`

SetLogs sets Logs field to given value.


### GetSpans

`func (o *SensitiveDataScannerRule) GetSpans() SensitiveDataScannerRuleLogs`

GetSpans returns the Spans field if non-nil, zero value otherwise.

### GetSpansOk

`func (o *SensitiveDataScannerRule) GetSpansOk() (*SensitiveDataScannerRuleLogs, bool)`

GetSpansOk returns a tuple with the Spans field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpans

`func (o *SensitiveDataScannerRule) SetSpans(v SensitiveDataScannerRuleLogs)`

SetSpans sets Spans field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


