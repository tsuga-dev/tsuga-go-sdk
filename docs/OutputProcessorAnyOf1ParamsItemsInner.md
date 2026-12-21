# OutputProcessorAnyOf1ParamsItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Query** | **string** | Query that determines whether logs enter this branch | 
**Processors** | [**[]OutputProcessor**](OutputProcessor.md) | Processors executed when the branch query matches | 

## Methods

### NewOutputProcessorAnyOf1ParamsItemsInner

`func NewOutputProcessorAnyOf1ParamsItemsInner(query string, processors []OutputProcessor, ) *OutputProcessorAnyOf1ParamsItemsInner`

NewOutputProcessorAnyOf1ParamsItemsInner instantiates a new OutputProcessorAnyOf1ParamsItemsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOutputProcessorAnyOf1ParamsItemsInnerWithDefaults

`func NewOutputProcessorAnyOf1ParamsItemsInnerWithDefaults() *OutputProcessorAnyOf1ParamsItemsInner`

NewOutputProcessorAnyOf1ParamsItemsInnerWithDefaults instantiates a new OutputProcessorAnyOf1ParamsItemsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetQuery

`func (o *OutputProcessorAnyOf1ParamsItemsInner) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *OutputProcessorAnyOf1ParamsItemsInner) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *OutputProcessorAnyOf1ParamsItemsInner) SetQuery(v string)`

SetQuery sets Query field to given value.


### GetProcessors

`func (o *OutputProcessorAnyOf1ParamsItemsInner) GetProcessors() []OutputProcessor`

GetProcessors returns the Processors field if non-nil, zero value otherwise.

### GetProcessorsOk

`func (o *OutputProcessorAnyOf1ParamsItemsInner) GetProcessorsOk() (*[]OutputProcessor, bool)`

GetProcessorsOk returns a tuple with the Processors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessors

`func (o *OutputProcessorAnyOf1ParamsItemsInner) SetProcessors(v []OutputProcessor)`

SetProcessors sets Processors field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


