# SyntheticTestStepsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Identifier of the step, unique within its test. Run results name the steps by it. | 
**Name** | Pointer to **string** | Name of the step, shown in run results. Absent when the step has none. | [optional] 
**Type** | **string** |  | 
**Definition** | [**SyntheticTestStepsInnerDefinition**](SyntheticTestStepsInnerDefinition.md) |  | 
**TimeoutMs** | **float32** | Time the step may take, in milliseconds, all its attempts together. A step that runs out of time fails. | 
**Retry** | Pointer to [**SyntheticTestStepsInnerRetry**](SyntheticTestStepsInnerRetry.md) |  | [optional] 
**Assertions** | [**[]SyntheticTestStepsInnerAssertionsInner**](SyntheticTestStepsInnerAssertionsInner.md) | Checks of the response. | 
**Outputs** | [**[]SyntheticTestStepsInnerOutputsInner**](SyntheticTestStepsInnerOutputsInner.md) | Values the step extracts from its response for the steps after it. | 

## Methods

### NewSyntheticTestStepsInner

`func NewSyntheticTestStepsInner(id string, type_ string, definition SyntheticTestStepsInnerDefinition, timeoutMs float32, assertions []SyntheticTestStepsInnerAssertionsInner, outputs []SyntheticTestStepsInnerOutputsInner, ) *SyntheticTestStepsInner`

NewSyntheticTestStepsInner instantiates a new SyntheticTestStepsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSyntheticTestStepsInnerWithDefaults

`func NewSyntheticTestStepsInnerWithDefaults() *SyntheticTestStepsInner`

NewSyntheticTestStepsInnerWithDefaults instantiates a new SyntheticTestStepsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *SyntheticTestStepsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SyntheticTestStepsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SyntheticTestStepsInner) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *SyntheticTestStepsInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SyntheticTestStepsInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SyntheticTestStepsInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *SyntheticTestStepsInner) HasName() bool`

HasName returns a boolean if a field has been set.

### GetType

`func (o *SyntheticTestStepsInner) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SyntheticTestStepsInner) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SyntheticTestStepsInner) SetType(v string)`

SetType sets Type field to given value.


### GetDefinition

`func (o *SyntheticTestStepsInner) GetDefinition() SyntheticTestStepsInnerDefinition`

GetDefinition returns the Definition field if non-nil, zero value otherwise.

### GetDefinitionOk

`func (o *SyntheticTestStepsInner) GetDefinitionOk() (*SyntheticTestStepsInnerDefinition, bool)`

GetDefinitionOk returns a tuple with the Definition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefinition

`func (o *SyntheticTestStepsInner) SetDefinition(v SyntheticTestStepsInnerDefinition)`

SetDefinition sets Definition field to given value.


### GetTimeoutMs

`func (o *SyntheticTestStepsInner) GetTimeoutMs() float32`

GetTimeoutMs returns the TimeoutMs field if non-nil, zero value otherwise.

### GetTimeoutMsOk

`func (o *SyntheticTestStepsInner) GetTimeoutMsOk() (*float32, bool)`

GetTimeoutMsOk returns a tuple with the TimeoutMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeoutMs

`func (o *SyntheticTestStepsInner) SetTimeoutMs(v float32)`

SetTimeoutMs sets TimeoutMs field to given value.


### GetRetry

`func (o *SyntheticTestStepsInner) GetRetry() SyntheticTestStepsInnerRetry`

GetRetry returns the Retry field if non-nil, zero value otherwise.

### GetRetryOk

`func (o *SyntheticTestStepsInner) GetRetryOk() (*SyntheticTestStepsInnerRetry, bool)`

GetRetryOk returns a tuple with the Retry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetry

`func (o *SyntheticTestStepsInner) SetRetry(v SyntheticTestStepsInnerRetry)`

SetRetry sets Retry field to given value.

### HasRetry

`func (o *SyntheticTestStepsInner) HasRetry() bool`

HasRetry returns a boolean if a field has been set.

### GetAssertions

`func (o *SyntheticTestStepsInner) GetAssertions() []SyntheticTestStepsInnerAssertionsInner`

GetAssertions returns the Assertions field if non-nil, zero value otherwise.

### GetAssertionsOk

`func (o *SyntheticTestStepsInner) GetAssertionsOk() (*[]SyntheticTestStepsInnerAssertionsInner, bool)`

GetAssertionsOk returns a tuple with the Assertions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssertions

`func (o *SyntheticTestStepsInner) SetAssertions(v []SyntheticTestStepsInnerAssertionsInner)`

SetAssertions sets Assertions field to given value.


### GetOutputs

`func (o *SyntheticTestStepsInner) GetOutputs() []SyntheticTestStepsInnerOutputsInner`

GetOutputs returns the Outputs field if non-nil, zero value otherwise.

### GetOutputsOk

`func (o *SyntheticTestStepsInner) GetOutputsOk() (*[]SyntheticTestStepsInnerOutputsInner, bool)`

GetOutputsOk returns a tuple with the Outputs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutputs

`func (o *SyntheticTestStepsInner) SetOutputs(v []SyntheticTestStepsInnerOutputsInner)`

SetOutputs sets Outputs field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


