# SensitiveDataScannerRuleLogsConfigOneOf1

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Partial redaction: the match is masked with &#x60;*&#x60;, except for the characters that &#x60;subtype&#x60; and &#x60;maskLength&#x60; leave unmasked. | 
**Subtype** | **string** | Part of the match left unmasked: its first characters (&#x60;leave-prefix&#x60;) or its last characters (&#x60;leave-suffix&#x60;). | 
**MaskLength** | **float32** | Number of characters of the match left unmasked, at its beginning or its end depending on &#x60;subtype&#x60;. Tsuga replaces the other characters with &#x60;*&#x60;. | 

## Methods

### NewSensitiveDataScannerRuleLogsConfigOneOf1

`func NewSensitiveDataScannerRuleLogsConfigOneOf1(type_ string, subtype string, maskLength float32, ) *SensitiveDataScannerRuleLogsConfigOneOf1`

NewSensitiveDataScannerRuleLogsConfigOneOf1 instantiates a new SensitiveDataScannerRuleLogsConfigOneOf1 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSensitiveDataScannerRuleLogsConfigOneOf1WithDefaults

`func NewSensitiveDataScannerRuleLogsConfigOneOf1WithDefaults() *SensitiveDataScannerRuleLogsConfigOneOf1`

NewSensitiveDataScannerRuleLogsConfigOneOf1WithDefaults instantiates a new SensitiveDataScannerRuleLogsConfigOneOf1 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *SensitiveDataScannerRuleLogsConfigOneOf1) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SensitiveDataScannerRuleLogsConfigOneOf1) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SensitiveDataScannerRuleLogsConfigOneOf1) SetType(v string)`

SetType sets Type field to given value.


### GetSubtype

`func (o *SensitiveDataScannerRuleLogsConfigOneOf1) GetSubtype() string`

GetSubtype returns the Subtype field if non-nil, zero value otherwise.

### GetSubtypeOk

`func (o *SensitiveDataScannerRuleLogsConfigOneOf1) GetSubtypeOk() (*string, bool)`

GetSubtypeOk returns a tuple with the Subtype field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubtype

`func (o *SensitiveDataScannerRuleLogsConfigOneOf1) SetSubtype(v string)`

SetSubtype sets Subtype field to given value.


### GetMaskLength

`func (o *SensitiveDataScannerRuleLogsConfigOneOf1) GetMaskLength() float32`

GetMaskLength returns the MaskLength field if non-nil, zero value otherwise.

### GetMaskLengthOk

`func (o *SensitiveDataScannerRuleLogsConfigOneOf1) GetMaskLengthOk() (*float32, bool)`

GetMaskLengthOk returns a tuple with the MaskLength field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaskLength

`func (o *SensitiveDataScannerRuleLogsConfigOneOf1) SetMaskLength(v float32)`

SetMaskLength sets MaskLength field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


