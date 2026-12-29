# UpdateSyntheticTestRequestStepsInnerDefinitionBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Format of the body, which also sets the &#x60;Content-Type&#x60; header. | 
**Value** | **string** | Body to send, written in the format of &#x60;type&#x60;. It can refer to a variable or an earlier output as &#x60;{{ NAME }}&#x60;. | 

## Methods

### NewUpdateSyntheticTestRequestStepsInnerDefinitionBody

`func NewUpdateSyntheticTestRequestStepsInnerDefinitionBody(type_ string, value string, ) *UpdateSyntheticTestRequestStepsInnerDefinitionBody`

NewUpdateSyntheticTestRequestStepsInnerDefinitionBody instantiates a new UpdateSyntheticTestRequestStepsInnerDefinitionBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateSyntheticTestRequestStepsInnerDefinitionBodyWithDefaults

`func NewUpdateSyntheticTestRequestStepsInnerDefinitionBodyWithDefaults() *UpdateSyntheticTestRequestStepsInnerDefinitionBody`

NewUpdateSyntheticTestRequestStepsInnerDefinitionBodyWithDefaults instantiates a new UpdateSyntheticTestRequestStepsInnerDefinitionBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionBody) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionBody) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionBody) SetType(v string)`

SetType sets Type field to given value.


### GetValue

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionBody) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionBody) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionBody) SetValue(v string)`

SetValue sets Value field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


