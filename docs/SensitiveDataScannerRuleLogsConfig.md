# SensitiveDataScannerRuleLogsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Full redaction: the whole match is replaced with &#x60;placeholder&#x60;. | 
**Placeholder** | **string** | Text that replaces the whole match. | 
**Subtype** | **string** | Part of the match left unmasked: its first characters (&#x60;leave-prefix&#x60;) or its last characters (&#x60;leave-suffix&#x60;). | 
**MaskLength** | **float32** | Number of characters of the match left unmasked, at its beginning or its end depending on &#x60;subtype&#x60;. Tsuga replaces the other characters with &#x60;*&#x60;. | 

## Methods

### NewSensitiveDataScannerRuleLogsConfig

`func NewSensitiveDataScannerRuleLogsConfig(type_ string, placeholder string, subtype string, maskLength float32, ) *SensitiveDataScannerRuleLogsConfig`

NewSensitiveDataScannerRuleLogsConfig instantiates a new SensitiveDataScannerRuleLogsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSensitiveDataScannerRuleLogsConfigWithDefaults

`func NewSensitiveDataScannerRuleLogsConfigWithDefaults() *SensitiveDataScannerRuleLogsConfig`

NewSensitiveDataScannerRuleLogsConfigWithDefaults instantiates a new SensitiveDataScannerRuleLogsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *SensitiveDataScannerRuleLogsConfig) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SensitiveDataScannerRuleLogsConfig) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SensitiveDataScannerRuleLogsConfig) SetType(v string)`

SetType sets Type field to given value.


### GetPlaceholder

`func (o *SensitiveDataScannerRuleLogsConfig) GetPlaceholder() string`

GetPlaceholder returns the Placeholder field if non-nil, zero value otherwise.

### GetPlaceholderOk

`func (o *SensitiveDataScannerRuleLogsConfig) GetPlaceholderOk() (*string, bool)`

GetPlaceholderOk returns a tuple with the Placeholder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlaceholder

`func (o *SensitiveDataScannerRuleLogsConfig) SetPlaceholder(v string)`

SetPlaceholder sets Placeholder field to given value.


### GetSubtype

`func (o *SensitiveDataScannerRuleLogsConfig) GetSubtype() string`

GetSubtype returns the Subtype field if non-nil, zero value otherwise.

### GetSubtypeOk

`func (o *SensitiveDataScannerRuleLogsConfig) GetSubtypeOk() (*string, bool)`

GetSubtypeOk returns a tuple with the Subtype field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubtype

`func (o *SensitiveDataScannerRuleLogsConfig) SetSubtype(v string)`

SetSubtype sets Subtype field to given value.


### GetMaskLength

`func (o *SensitiveDataScannerRuleLogsConfig) GetMaskLength() float32`

GetMaskLength returns the MaskLength field if non-nil, zero value otherwise.

### GetMaskLengthOk

`func (o *SensitiveDataScannerRuleLogsConfig) GetMaskLengthOk() (*float32, bool)`

GetMaskLengthOk returns a tuple with the MaskLength field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaskLength

`func (o *SensitiveDataScannerRuleLogsConfig) SetMaskLength(v float32)`

SetMaskLength sets MaskLength field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


