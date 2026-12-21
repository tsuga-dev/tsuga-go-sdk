# InputRumProcessorAnyOf2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier of the processor within the route. Preserve it across updates for existing processors. | 
**Description** | Pointer to **string** | Optional processor note. | [optional] 
**Tags** | Pointer to [**[]InputTag**](InputTag.md) | Key/value tags to apply to the resource. Tag policies may require specific keys or values. | [optional] 
**UpdatedAt** | Pointer to **string** | Backend-maintained timestamp for this processor. Omit this field on create and update requests; Tsuga sets or preserves it based on processor changes. | [optional] 
**Params** | [**InputRumProcessorAnyOf2Params**](InputRumProcessorAnyOf2Params.md) |  | 
**Type** | **string** | Split processor. It sends each RUM event through the first matching conditional branch. | 

## Methods

### NewInputRumProcessorAnyOf2

`func NewInputRumProcessorAnyOf2(id string, params InputRumProcessorAnyOf2Params, type_ string, ) *InputRumProcessorAnyOf2`

NewInputRumProcessorAnyOf2 instantiates a new InputRumProcessorAnyOf2 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInputRumProcessorAnyOf2WithDefaults

`func NewInputRumProcessorAnyOf2WithDefaults() *InputRumProcessorAnyOf2`

NewInputRumProcessorAnyOf2WithDefaults instantiates a new InputRumProcessorAnyOf2 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *InputRumProcessorAnyOf2) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *InputRumProcessorAnyOf2) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *InputRumProcessorAnyOf2) SetId(v string)`

SetId sets Id field to given value.


### GetDescription

`func (o *InputRumProcessorAnyOf2) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *InputRumProcessorAnyOf2) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *InputRumProcessorAnyOf2) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *InputRumProcessorAnyOf2) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetTags

`func (o *InputRumProcessorAnyOf2) GetTags() []InputTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *InputRumProcessorAnyOf2) GetTagsOk() (*[]InputTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *InputRumProcessorAnyOf2) SetTags(v []InputTag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *InputRumProcessorAnyOf2) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *InputRumProcessorAnyOf2) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *InputRumProcessorAnyOf2) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *InputRumProcessorAnyOf2) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *InputRumProcessorAnyOf2) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetParams

`func (o *InputRumProcessorAnyOf2) GetParams() InputRumProcessorAnyOf2Params`

GetParams returns the Params field if non-nil, zero value otherwise.

### GetParamsOk

`func (o *InputRumProcessorAnyOf2) GetParamsOk() (*InputRumProcessorAnyOf2Params, bool)`

GetParamsOk returns a tuple with the Params field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParams

`func (o *InputRumProcessorAnyOf2) SetParams(v InputRumProcessorAnyOf2Params)`

SetParams sets Params field to given value.


### GetType

`func (o *InputRumProcessorAnyOf2) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *InputRumProcessorAnyOf2) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *InputRumProcessorAnyOf2) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


