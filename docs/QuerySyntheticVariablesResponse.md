# QuerySyntheticVariablesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RequestId** | **string** | Identifier used to trace the lifecycle of this API request | 
**Data** | [**[]SyntheticVariable**](SyntheticVariable.md) |  | 
**Metadata** | Pointer to [**ResponseMetadata**](ResponseMetadata.md) |  | [optional] 

## Methods

### NewQuerySyntheticVariablesResponse

`func NewQuerySyntheticVariablesResponse(requestId string, data []SyntheticVariable, ) *QuerySyntheticVariablesResponse`

NewQuerySyntheticVariablesResponse instantiates a new QuerySyntheticVariablesResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewQuerySyntheticVariablesResponseWithDefaults

`func NewQuerySyntheticVariablesResponseWithDefaults() *QuerySyntheticVariablesResponse`

NewQuerySyntheticVariablesResponseWithDefaults instantiates a new QuerySyntheticVariablesResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRequestId

`func (o *QuerySyntheticVariablesResponse) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *QuerySyntheticVariablesResponse) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *QuerySyntheticVariablesResponse) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.


### GetData

`func (o *QuerySyntheticVariablesResponse) GetData() []SyntheticVariable`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *QuerySyntheticVariablesResponse) GetDataOk() (*[]SyntheticVariable, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *QuerySyntheticVariablesResponse) SetData(v []SyntheticVariable)`

SetData sets Data field to given value.


### GetMetadata

`func (o *QuerySyntheticVariablesResponse) GetMetadata() ResponseMetadata`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *QuerySyntheticVariablesResponse) GetMetadataOk() (*ResponseMetadata, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *QuerySyntheticVariablesResponse) SetMetadata(v ResponseMetadata)`

SetMetadata sets Metadata field to given value.

### HasMetadata

`func (o *QuerySyntheticVariablesResponse) HasMetadata() bool`

HasMetadata returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


