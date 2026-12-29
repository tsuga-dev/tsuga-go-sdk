# UpdateSyntheticTestRequestStepsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Identifier of the step, unique within its test. Run results name the steps by it. | 
**Name** | Pointer to **string** | Name of the step, shown in run results. Absent when the step has none. | [optional] 
**Type** | **string** |  | 
**Definition** | [**UpdateSyntheticTestRequestStepsInnerDefinition**](UpdateSyntheticTestRequestStepsInnerDefinition.md) |  | 
**TimeoutMs** | **int32** | Time the step may take, in milliseconds, all its attempts together. A step that runs out of time fails. | 
**Retry** | Pointer to [**UpdateSyntheticTestRequestStepsInnerRetry**](UpdateSyntheticTestRequestStepsInnerRetry.md) |  | [optional] 
**Assertions** | [**[]UpdateSyntheticTestRequestStepsInnerAssertionsInner**](UpdateSyntheticTestRequestStepsInnerAssertionsInner.md) | Checks of the response. | 
**Outputs** | [**[]UpdateSyntheticTestRequestStepsInnerOutputsInner**](UpdateSyntheticTestRequestStepsInnerOutputsInner.md) | Values the step extracts from its response for the steps after it. | 

## Methods

### NewUpdateSyntheticTestRequestStepsInner

`func NewUpdateSyntheticTestRequestStepsInner(id string, type_ string, definition UpdateSyntheticTestRequestStepsInnerDefinition, timeoutMs int32, assertions []UpdateSyntheticTestRequestStepsInnerAssertionsInner, outputs []UpdateSyntheticTestRequestStepsInnerOutputsInner, ) *UpdateSyntheticTestRequestStepsInner`

NewUpdateSyntheticTestRequestStepsInner instantiates a new UpdateSyntheticTestRequestStepsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateSyntheticTestRequestStepsInnerWithDefaults

`func NewUpdateSyntheticTestRequestStepsInnerWithDefaults() *UpdateSyntheticTestRequestStepsInner`

NewUpdateSyntheticTestRequestStepsInnerWithDefaults instantiates a new UpdateSyntheticTestRequestStepsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *UpdateSyntheticTestRequestStepsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *UpdateSyntheticTestRequestStepsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *UpdateSyntheticTestRequestStepsInner) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *UpdateSyntheticTestRequestStepsInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateSyntheticTestRequestStepsInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateSyntheticTestRequestStepsInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *UpdateSyntheticTestRequestStepsInner) HasName() bool`

HasName returns a boolean if a field has been set.

### GetType

`func (o *UpdateSyntheticTestRequestStepsInner) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *UpdateSyntheticTestRequestStepsInner) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *UpdateSyntheticTestRequestStepsInner) SetType(v string)`

SetType sets Type field to given value.


### GetDefinition

`func (o *UpdateSyntheticTestRequestStepsInner) GetDefinition() UpdateSyntheticTestRequestStepsInnerDefinition`

GetDefinition returns the Definition field if non-nil, zero value otherwise.

### GetDefinitionOk

`func (o *UpdateSyntheticTestRequestStepsInner) GetDefinitionOk() (*UpdateSyntheticTestRequestStepsInnerDefinition, bool)`

GetDefinitionOk returns a tuple with the Definition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefinition

`func (o *UpdateSyntheticTestRequestStepsInner) SetDefinition(v UpdateSyntheticTestRequestStepsInnerDefinition)`

SetDefinition sets Definition field to given value.


### GetTimeoutMs

`func (o *UpdateSyntheticTestRequestStepsInner) GetTimeoutMs() int32`

GetTimeoutMs returns the TimeoutMs field if non-nil, zero value otherwise.

### GetTimeoutMsOk

`func (o *UpdateSyntheticTestRequestStepsInner) GetTimeoutMsOk() (*int32, bool)`

GetTimeoutMsOk returns a tuple with the TimeoutMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeoutMs

`func (o *UpdateSyntheticTestRequestStepsInner) SetTimeoutMs(v int32)`

SetTimeoutMs sets TimeoutMs field to given value.


### GetRetry

`func (o *UpdateSyntheticTestRequestStepsInner) GetRetry() UpdateSyntheticTestRequestStepsInnerRetry`

GetRetry returns the Retry field if non-nil, zero value otherwise.

### GetRetryOk

`func (o *UpdateSyntheticTestRequestStepsInner) GetRetryOk() (*UpdateSyntheticTestRequestStepsInnerRetry, bool)`

GetRetryOk returns a tuple with the Retry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetry

`func (o *UpdateSyntheticTestRequestStepsInner) SetRetry(v UpdateSyntheticTestRequestStepsInnerRetry)`

SetRetry sets Retry field to given value.

### HasRetry

`func (o *UpdateSyntheticTestRequestStepsInner) HasRetry() bool`

HasRetry returns a boolean if a field has been set.

### GetAssertions

`func (o *UpdateSyntheticTestRequestStepsInner) GetAssertions() []UpdateSyntheticTestRequestStepsInnerAssertionsInner`

GetAssertions returns the Assertions field if non-nil, zero value otherwise.

### GetAssertionsOk

`func (o *UpdateSyntheticTestRequestStepsInner) GetAssertionsOk() (*[]UpdateSyntheticTestRequestStepsInnerAssertionsInner, bool)`

GetAssertionsOk returns a tuple with the Assertions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssertions

`func (o *UpdateSyntheticTestRequestStepsInner) SetAssertions(v []UpdateSyntheticTestRequestStepsInnerAssertionsInner)`

SetAssertions sets Assertions field to given value.


### GetOutputs

`func (o *UpdateSyntheticTestRequestStepsInner) GetOutputs() []UpdateSyntheticTestRequestStepsInnerOutputsInner`

GetOutputs returns the Outputs field if non-nil, zero value otherwise.

### GetOutputsOk

`func (o *UpdateSyntheticTestRequestStepsInner) GetOutputsOk() (*[]UpdateSyntheticTestRequestStepsInnerOutputsInner, bool)`

GetOutputsOk returns a tuple with the Outputs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutputs

`func (o *UpdateSyntheticTestRequestStepsInner) SetOutputs(v []UpdateSyntheticTestRequestStepsInnerOutputsInner)`

SetOutputs sets Outputs field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


