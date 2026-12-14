# UpdateSensitiveDataScannerRuleRequestLogsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Full redaction: the whole match is replaced with &#x60;placeholder&#x60;. | 
**Placeholder** | **string** | Text that replaces the whole match. | 
**Subtype** | **string** | Part of the match left unmasked: its first characters (&#x60;leave-prefix&#x60;) or its last characters (&#x60;leave-suffix&#x60;). | 
**MaskLength** | **float32** | Number of characters of the match left unmasked, at its beginning or its end depending on &#x60;subtype&#x60;. Tsuga replaces the other characters with &#x60;*&#x60;. | 

## Methods

### NewUpdateSensitiveDataScannerRuleRequestLogsConfig

`func NewUpdateSensitiveDataScannerRuleRequestLogsConfig(type_ string, placeholder string, subtype string, maskLength float32, ) *UpdateSensitiveDataScannerRuleRequestLogsConfig`

NewUpdateSensitiveDataScannerRuleRequestLogsConfig instantiates a new UpdateSensitiveDataScannerRuleRequestLogsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateSensitiveDataScannerRuleRequestLogsConfigWithDefaults

`func NewUpdateSensitiveDataScannerRuleRequestLogsConfigWithDefaults() *UpdateSensitiveDataScannerRuleRequestLogsConfig`

NewUpdateSensitiveDataScannerRuleRequestLogsConfigWithDefaults instantiates a new UpdateSensitiveDataScannerRuleRequestLogsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *UpdateSensitiveDataScannerRuleRequestLogsConfig) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *UpdateSensitiveDataScannerRuleRequestLogsConfig) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *UpdateSensitiveDataScannerRuleRequestLogsConfig) SetType(v string)`

SetType sets Type field to given value.


### GetPlaceholder

`func (o *UpdateSensitiveDataScannerRuleRequestLogsConfig) GetPlaceholder() string`

GetPlaceholder returns the Placeholder field if non-nil, zero value otherwise.

### GetPlaceholderOk

`func (o *UpdateSensitiveDataScannerRuleRequestLogsConfig) GetPlaceholderOk() (*string, bool)`

GetPlaceholderOk returns a tuple with the Placeholder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlaceholder

`func (o *UpdateSensitiveDataScannerRuleRequestLogsConfig) SetPlaceholder(v string)`

SetPlaceholder sets Placeholder field to given value.


### GetSubtype

`func (o *UpdateSensitiveDataScannerRuleRequestLogsConfig) GetSubtype() string`

GetSubtype returns the Subtype field if non-nil, zero value otherwise.

### GetSubtypeOk

`func (o *UpdateSensitiveDataScannerRuleRequestLogsConfig) GetSubtypeOk() (*string, bool)`

GetSubtypeOk returns a tuple with the Subtype field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubtype

`func (o *UpdateSensitiveDataScannerRuleRequestLogsConfig) SetSubtype(v string)`

SetSubtype sets Subtype field to given value.


### GetMaskLength

`func (o *UpdateSensitiveDataScannerRuleRequestLogsConfig) GetMaskLength() float32`

GetMaskLength returns the MaskLength field if non-nil, zero value otherwise.

### GetMaskLengthOk

`func (o *UpdateSensitiveDataScannerRuleRequestLogsConfig) GetMaskLengthOk() (*float32, bool)`

GetMaskLengthOk returns a tuple with the MaskLength field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaskLength

`func (o *UpdateSensitiveDataScannerRuleRequestLogsConfig) SetMaskLength(v float32)`

SetMaskLength sets MaskLength field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


