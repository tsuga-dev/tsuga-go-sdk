# UpdateSyntheticTestRequestStepsInnerAssertionsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Identifier of the assertion, unique within its step. Run results name the failed assertions by it. | 
**Source** | **string** | Part of the response the assertion checks: its status code, a header, its body, or its response time in milliseconds. | 
**Property** | Pointer to **string** | For a &#x60;header&#x60; source, the header name, which is required. For a &#x60;body&#x60; source, a JSONPath such as &#x60;$.data.status&#x60; to check one field instead of the whole body. | [optional] 
**Operator** | **string** | How the value read from the response compares with &#x60;target&#x60;. | 
**Target** | Pointer to **string** | Expected value, required and not empty except for &#x60;exists&#x60; and &#x60;not_exists&#x60;, which ignore it. It can refer to a variable or an earlier output as &#x60;{{ NAME }}&#x60;. | [optional] 

## Methods

### NewUpdateSyntheticTestRequestStepsInnerAssertionsInner

`func NewUpdateSyntheticTestRequestStepsInnerAssertionsInner(id string, source string, operator string, ) *UpdateSyntheticTestRequestStepsInnerAssertionsInner`

NewUpdateSyntheticTestRequestStepsInnerAssertionsInner instantiates a new UpdateSyntheticTestRequestStepsInnerAssertionsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateSyntheticTestRequestStepsInnerAssertionsInnerWithDefaults

`func NewUpdateSyntheticTestRequestStepsInnerAssertionsInnerWithDefaults() *UpdateSyntheticTestRequestStepsInnerAssertionsInner`

NewUpdateSyntheticTestRequestStepsInnerAssertionsInnerWithDefaults instantiates a new UpdateSyntheticTestRequestStepsInnerAssertionsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) SetId(v string)`

SetId sets Id field to given value.


### GetSource

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) SetSource(v string)`

SetSource sets Source field to given value.


### GetProperty

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) GetProperty() string`

GetProperty returns the Property field if non-nil, zero value otherwise.

### GetPropertyOk

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) GetPropertyOk() (*string, bool)`

GetPropertyOk returns a tuple with the Property field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProperty

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) SetProperty(v string)`

SetProperty sets Property field to given value.

### HasProperty

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) HasProperty() bool`

HasProperty returns a boolean if a field has been set.

### GetOperator

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) GetOperator() string`

GetOperator returns the Operator field if non-nil, zero value otherwise.

### GetOperatorOk

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) GetOperatorOk() (*string, bool)`

GetOperatorOk returns a tuple with the Operator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperator

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) SetOperator(v string)`

SetOperator sets Operator field to given value.


### GetTarget

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) GetTarget() string`

GetTarget returns the Target field if non-nil, zero value otherwise.

### GetTargetOk

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) GetTargetOk() (*string, bool)`

GetTargetOk returns a tuple with the Target field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTarget

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) SetTarget(v string)`

SetTarget sets Target field to given value.

### HasTarget

`func (o *UpdateSyntheticTestRequestStepsInnerAssertionsInner) HasTarget() bool`

HasTarget returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


