# UpdateIssueResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RequestId** | **string** | Identifier used to trace the lifecycle of this API request | 
**Data** | [**UpdateIssueResponseData**](UpdateIssueResponseData.md) |  | 

## Methods

### NewUpdateIssueResponse

`func NewUpdateIssueResponse(requestId string, data UpdateIssueResponseData, ) *UpdateIssueResponse`

NewUpdateIssueResponse instantiates a new UpdateIssueResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateIssueResponseWithDefaults

`func NewUpdateIssueResponseWithDefaults() *UpdateIssueResponse`

NewUpdateIssueResponseWithDefaults instantiates a new UpdateIssueResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRequestId

`func (o *UpdateIssueResponse) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *UpdateIssueResponse) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *UpdateIssueResponse) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.


### GetData

`func (o *UpdateIssueResponse) GetData() UpdateIssueResponseData`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *UpdateIssueResponse) GetDataOk() (*UpdateIssueResponseData, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *UpdateIssueResponse) SetData(v UpdateIssueResponseData)`

SetData sets Data field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


