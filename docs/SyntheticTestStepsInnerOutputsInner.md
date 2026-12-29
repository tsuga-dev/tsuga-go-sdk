# SyntheticTestStepsInnerOutputsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name the later steps refer to the extracted value by, as &#x60;{{ NAME }}&#x60;, like a variable of the test. | 
**Source** | **string** |  | 
**Property** | **string** | Name of the header to extract, such as &#x60;location&#x60;. | 
**Parser** | [**SyntheticTestStepsInnerOutputsInnerOneOf1Parser**](SyntheticTestStepsInnerOutputsInnerOneOf1Parser.md) |  | 

## Methods

### NewSyntheticTestStepsInnerOutputsInner

`func NewSyntheticTestStepsInnerOutputsInner(name string, source string, property string, parser SyntheticTestStepsInnerOutputsInnerOneOf1Parser, ) *SyntheticTestStepsInnerOutputsInner`

NewSyntheticTestStepsInnerOutputsInner instantiates a new SyntheticTestStepsInnerOutputsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSyntheticTestStepsInnerOutputsInnerWithDefaults

`func NewSyntheticTestStepsInnerOutputsInnerWithDefaults() *SyntheticTestStepsInnerOutputsInner`

NewSyntheticTestStepsInnerOutputsInnerWithDefaults instantiates a new SyntheticTestStepsInnerOutputsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *SyntheticTestStepsInnerOutputsInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SyntheticTestStepsInnerOutputsInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SyntheticTestStepsInnerOutputsInner) SetName(v string)`

SetName sets Name field to given value.


### GetSource

`func (o *SyntheticTestStepsInnerOutputsInner) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *SyntheticTestStepsInnerOutputsInner) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *SyntheticTestStepsInnerOutputsInner) SetSource(v string)`

SetSource sets Source field to given value.


### GetProperty

`func (o *SyntheticTestStepsInnerOutputsInner) GetProperty() string`

GetProperty returns the Property field if non-nil, zero value otherwise.

### GetPropertyOk

`func (o *SyntheticTestStepsInnerOutputsInner) GetPropertyOk() (*string, bool)`

GetPropertyOk returns a tuple with the Property field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProperty

`func (o *SyntheticTestStepsInnerOutputsInner) SetProperty(v string)`

SetProperty sets Property field to given value.


### GetParser

`func (o *SyntheticTestStepsInnerOutputsInner) GetParser() SyntheticTestStepsInnerOutputsInnerOneOf1Parser`

GetParser returns the Parser field if non-nil, zero value otherwise.

### GetParserOk

`func (o *SyntheticTestStepsInnerOutputsInner) GetParserOk() (*SyntheticTestStepsInnerOutputsInnerOneOf1Parser, bool)`

GetParserOk returns a tuple with the Parser field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParser

`func (o *SyntheticTestStepsInnerOutputsInner) SetParser(v SyntheticTestStepsInnerOutputsInnerOneOf1Parser)`

SetParser sets Parser field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


