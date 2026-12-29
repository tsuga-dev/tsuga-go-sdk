# UpdateSyntheticVariableResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RequestId** | **string** | Identifier used to trace the lifecycle of this API request | 
**Data** | [**SyntheticVariable**](SyntheticVariable.md) |  | 

## Methods

### NewUpdateSyntheticVariableResponse

`func NewUpdateSyntheticVariableResponse(requestId string, data SyntheticVariable, ) *UpdateSyntheticVariableResponse`

NewUpdateSyntheticVariableResponse instantiates a new UpdateSyntheticVariableResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateSyntheticVariableResponseWithDefaults

`func NewUpdateSyntheticVariableResponseWithDefaults() *UpdateSyntheticVariableResponse`

NewUpdateSyntheticVariableResponseWithDefaults instantiates a new UpdateSyntheticVariableResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRequestId

`func (o *UpdateSyntheticVariableResponse) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *UpdateSyntheticVariableResponse) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *UpdateSyntheticVariableResponse) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.


### GetData

`func (o *UpdateSyntheticVariableResponse) GetData() SyntheticVariable`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *UpdateSyntheticVariableResponse) GetDataOk() (*SyntheticVariable, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *UpdateSyntheticVariableResponse) SetData(v SyntheticVariable)`

SetData sets Data field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


