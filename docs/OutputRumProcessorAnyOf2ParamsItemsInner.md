# OutputRumProcessorAnyOf2ParamsItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Query** | **string** | Query that determines whether RUM events enter this branch | 
**Processors** | [**[]OutputRumProcessor**](OutputRumProcessor.md) | Processors executed when the branch query matches | 

## Methods

### NewOutputRumProcessorAnyOf2ParamsItemsInner

`func NewOutputRumProcessorAnyOf2ParamsItemsInner(query string, processors []OutputRumProcessor, ) *OutputRumProcessorAnyOf2ParamsItemsInner`

NewOutputRumProcessorAnyOf2ParamsItemsInner instantiates a new OutputRumProcessorAnyOf2ParamsItemsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOutputRumProcessorAnyOf2ParamsItemsInnerWithDefaults

`func NewOutputRumProcessorAnyOf2ParamsItemsInnerWithDefaults() *OutputRumProcessorAnyOf2ParamsItemsInner`

NewOutputRumProcessorAnyOf2ParamsItemsInnerWithDefaults instantiates a new OutputRumProcessorAnyOf2ParamsItemsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetQuery

`func (o *OutputRumProcessorAnyOf2ParamsItemsInner) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *OutputRumProcessorAnyOf2ParamsItemsInner) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *OutputRumProcessorAnyOf2ParamsItemsInner) SetQuery(v string)`

SetQuery sets Query field to given value.


### GetProcessors

`func (o *OutputRumProcessorAnyOf2ParamsItemsInner) GetProcessors() []OutputRumProcessor`

GetProcessors returns the Processors field if non-nil, zero value otherwise.

### GetProcessorsOk

`func (o *OutputRumProcessorAnyOf2ParamsItemsInner) GetProcessorsOk() (*[]OutputRumProcessor, bool)`

GetProcessorsOk returns a tuple with the Processors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessors

`func (o *OutputRumProcessorAnyOf2ParamsItemsInner) SetProcessors(v []OutputRumProcessor)`

SetProcessors sets Processors field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


