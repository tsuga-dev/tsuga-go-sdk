# InputProcessorAnyOf1ParamsItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Query** | **string** | Query that determines whether logs enter this branch | 
**Processors** | [**[]InputProcessor**](InputProcessor.md) | Processors executed when the branch query matches | 

## Methods

### NewInputProcessorAnyOf1ParamsItemsInner

`func NewInputProcessorAnyOf1ParamsItemsInner(query string, processors []InputProcessor, ) *InputProcessorAnyOf1ParamsItemsInner`

NewInputProcessorAnyOf1ParamsItemsInner instantiates a new InputProcessorAnyOf1ParamsItemsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInputProcessorAnyOf1ParamsItemsInnerWithDefaults

`func NewInputProcessorAnyOf1ParamsItemsInnerWithDefaults() *InputProcessorAnyOf1ParamsItemsInner`

NewInputProcessorAnyOf1ParamsItemsInnerWithDefaults instantiates a new InputProcessorAnyOf1ParamsItemsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetQuery

`func (o *InputProcessorAnyOf1ParamsItemsInner) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *InputProcessorAnyOf1ParamsItemsInner) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *InputProcessorAnyOf1ParamsItemsInner) SetQuery(v string)`

SetQuery sets Query field to given value.


### GetProcessors

`func (o *InputProcessorAnyOf1ParamsItemsInner) GetProcessors() []InputProcessor`

GetProcessors returns the Processors field if non-nil, zero value otherwise.

### GetProcessorsOk

`func (o *InputProcessorAnyOf1ParamsItemsInner) GetProcessorsOk() (*[]InputProcessor, bool)`

GetProcessorsOk returns a tuple with the Processors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessors

`func (o *InputProcessorAnyOf1ParamsItemsInner) SetProcessors(v []InputProcessor)`

SetProcessors sets Processors field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


