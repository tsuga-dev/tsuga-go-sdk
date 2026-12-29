# SyntheticTestStepsInnerDefinitionBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Format of the body, which also sets the &#x60;Content-Type&#x60; header. | 
**Value** | **string** | Body to send, written in the format of &#x60;type&#x60;. It can refer to a variable or an earlier output as &#x60;{{ NAME }}&#x60;. | 

## Methods

### NewSyntheticTestStepsInnerDefinitionBody

`func NewSyntheticTestStepsInnerDefinitionBody(type_ string, value string, ) *SyntheticTestStepsInnerDefinitionBody`

NewSyntheticTestStepsInnerDefinitionBody instantiates a new SyntheticTestStepsInnerDefinitionBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSyntheticTestStepsInnerDefinitionBodyWithDefaults

`func NewSyntheticTestStepsInnerDefinitionBodyWithDefaults() *SyntheticTestStepsInnerDefinitionBody`

NewSyntheticTestStepsInnerDefinitionBodyWithDefaults instantiates a new SyntheticTestStepsInnerDefinitionBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *SyntheticTestStepsInnerDefinitionBody) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SyntheticTestStepsInnerDefinitionBody) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SyntheticTestStepsInnerDefinitionBody) SetType(v string)`

SetType sets Type field to given value.


### GetValue

`func (o *SyntheticTestStepsInnerDefinitionBody) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *SyntheticTestStepsInnerDefinitionBody) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *SyntheticTestStepsInnerDefinitionBody) SetValue(v string)`

SetValue sets Value field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


