# OutputProcessorAnyOf1Params

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]OutputProcessorAnyOf1ParamsItemsInner**](OutputProcessorAnyOf1ParamsItemsInner.md) | Branches evaluated in order; only the first matching branch runs. A final branch with an empty query matches all remaining events. If no branch matches, the event is unchanged. | 

## Methods

### NewOutputProcessorAnyOf1Params

`func NewOutputProcessorAnyOf1Params(items []OutputProcessorAnyOf1ParamsItemsInner, ) *OutputProcessorAnyOf1Params`

NewOutputProcessorAnyOf1Params instantiates a new OutputProcessorAnyOf1Params object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOutputProcessorAnyOf1ParamsWithDefaults

`func NewOutputProcessorAnyOf1ParamsWithDefaults() *OutputProcessorAnyOf1Params`

NewOutputProcessorAnyOf1ParamsWithDefaults instantiates a new OutputProcessorAnyOf1Params object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *OutputProcessorAnyOf1Params) GetItems() []OutputProcessorAnyOf1ParamsItemsInner`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *OutputProcessorAnyOf1Params) GetItemsOk() (*[]OutputProcessorAnyOf1ParamsItemsInner, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *OutputProcessorAnyOf1Params) SetItems(v []OutputProcessorAnyOf1ParamsItemsInner)`

SetItems sets Items field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


