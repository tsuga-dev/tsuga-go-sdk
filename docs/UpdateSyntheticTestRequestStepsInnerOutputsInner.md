# UpdateSyntheticTestRequestStepsInnerOutputsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name the later steps refer to the extracted value by, as &#x60;{{ NAME }}&#x60;, like a variable of the test. | 
**Source** | **string** |  | 
**Property** | **string** | Name of the header to extract, such as &#x60;location&#x60;. | 
**Parser** | [**UpdateSyntheticTestRequestStepsInnerOutputsInnerOneOf1Parser**](UpdateSyntheticTestRequestStepsInnerOutputsInnerOneOf1Parser.md) |  | 

## Methods

### NewUpdateSyntheticTestRequestStepsInnerOutputsInner

`func NewUpdateSyntheticTestRequestStepsInnerOutputsInner(name string, source string, property string, parser UpdateSyntheticTestRequestStepsInnerOutputsInnerOneOf1Parser, ) *UpdateSyntheticTestRequestStepsInnerOutputsInner`

NewUpdateSyntheticTestRequestStepsInnerOutputsInner instantiates a new UpdateSyntheticTestRequestStepsInnerOutputsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateSyntheticTestRequestStepsInnerOutputsInnerWithDefaults

`func NewUpdateSyntheticTestRequestStepsInnerOutputsInnerWithDefaults() *UpdateSyntheticTestRequestStepsInnerOutputsInner`

NewUpdateSyntheticTestRequestStepsInnerOutputsInnerWithDefaults instantiates a new UpdateSyntheticTestRequestStepsInnerOutputsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *UpdateSyntheticTestRequestStepsInnerOutputsInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateSyntheticTestRequestStepsInnerOutputsInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateSyntheticTestRequestStepsInnerOutputsInner) SetName(v string)`

SetName sets Name field to given value.


### GetSource

`func (o *UpdateSyntheticTestRequestStepsInnerOutputsInner) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *UpdateSyntheticTestRequestStepsInnerOutputsInner) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *UpdateSyntheticTestRequestStepsInnerOutputsInner) SetSource(v string)`

SetSource sets Source field to given value.


### GetProperty

`func (o *UpdateSyntheticTestRequestStepsInnerOutputsInner) GetProperty() string`

GetProperty returns the Property field if non-nil, zero value otherwise.

### GetPropertyOk

`func (o *UpdateSyntheticTestRequestStepsInnerOutputsInner) GetPropertyOk() (*string, bool)`

GetPropertyOk returns a tuple with the Property field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProperty

`func (o *UpdateSyntheticTestRequestStepsInnerOutputsInner) SetProperty(v string)`

SetProperty sets Property field to given value.


### GetParser

`func (o *UpdateSyntheticTestRequestStepsInnerOutputsInner) GetParser() UpdateSyntheticTestRequestStepsInnerOutputsInnerOneOf1Parser`

GetParser returns the Parser field if non-nil, zero value otherwise.

### GetParserOk

`func (o *UpdateSyntheticTestRequestStepsInnerOutputsInner) GetParserOk() (*UpdateSyntheticTestRequestStepsInnerOutputsInnerOneOf1Parser, bool)`

GetParserOk returns a tuple with the Parser field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParser

`func (o *UpdateSyntheticTestRequestStepsInnerOutputsInner) SetParser(v UpdateSyntheticTestRequestStepsInnerOutputsInnerOneOf1Parser)`

SetParser sets Parser field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


