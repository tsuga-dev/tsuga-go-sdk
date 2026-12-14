# SensitiveDataScannerRuleLogsConfigOneOf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Full redaction: the whole match is replaced with &#x60;placeholder&#x60;. | 
**Placeholder** | **string** | Text that replaces the whole match. | 

## Methods

### NewSensitiveDataScannerRuleLogsConfigOneOf

`func NewSensitiveDataScannerRuleLogsConfigOneOf(type_ string, placeholder string, ) *SensitiveDataScannerRuleLogsConfigOneOf`

NewSensitiveDataScannerRuleLogsConfigOneOf instantiates a new SensitiveDataScannerRuleLogsConfigOneOf object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSensitiveDataScannerRuleLogsConfigOneOfWithDefaults

`func NewSensitiveDataScannerRuleLogsConfigOneOfWithDefaults() *SensitiveDataScannerRuleLogsConfigOneOf`

NewSensitiveDataScannerRuleLogsConfigOneOfWithDefaults instantiates a new SensitiveDataScannerRuleLogsConfigOneOf object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *SensitiveDataScannerRuleLogsConfigOneOf) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SensitiveDataScannerRuleLogsConfigOneOf) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SensitiveDataScannerRuleLogsConfigOneOf) SetType(v string)`

SetType sets Type field to given value.


### GetPlaceholder

`func (o *SensitiveDataScannerRuleLogsConfigOneOf) GetPlaceholder() string`

GetPlaceholder returns the Placeholder field if non-nil, zero value otherwise.

### GetPlaceholderOk

`func (o *SensitiveDataScannerRuleLogsConfigOneOf) GetPlaceholderOk() (*string, bool)`

GetPlaceholderOk returns a tuple with the Placeholder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlaceholder

`func (o *SensitiveDataScannerRuleLogsConfigOneOf) SetPlaceholder(v string)`

SetPlaceholder sets Placeholder field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


