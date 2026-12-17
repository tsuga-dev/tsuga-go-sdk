# UpdateExternalDatastoreConnectionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Display name of the connection. | 
**ConnectionParams** | Pointer to [**UpdateExternalDatastoreConnectionRequestConnectionParams**](UpdateExternalDatastoreConnectionRequestConnectionParams.md) |  | [optional] 
**ClusterId** | **string** | ID of the Tsuga cluster that runs the queries and must reach the database. | 
**Owner** | **string** | ID of the team that owns the connection. | 
**EnabledForAggregationWidgets** | **bool** | Whether dashboard widgets can chart the results of SQL queries on this connection. | 

## Methods

### NewUpdateExternalDatastoreConnectionRequest

`func NewUpdateExternalDatastoreConnectionRequest(name string, clusterId string, owner string, enabledForAggregationWidgets bool, ) *UpdateExternalDatastoreConnectionRequest`

NewUpdateExternalDatastoreConnectionRequest instantiates a new UpdateExternalDatastoreConnectionRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateExternalDatastoreConnectionRequestWithDefaults

`func NewUpdateExternalDatastoreConnectionRequestWithDefaults() *UpdateExternalDatastoreConnectionRequest`

NewUpdateExternalDatastoreConnectionRequestWithDefaults instantiates a new UpdateExternalDatastoreConnectionRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *UpdateExternalDatastoreConnectionRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateExternalDatastoreConnectionRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateExternalDatastoreConnectionRequest) SetName(v string)`

SetName sets Name field to given value.


### GetConnectionParams

`func (o *UpdateExternalDatastoreConnectionRequest) GetConnectionParams() UpdateExternalDatastoreConnectionRequestConnectionParams`

GetConnectionParams returns the ConnectionParams field if non-nil, zero value otherwise.

### GetConnectionParamsOk

`func (o *UpdateExternalDatastoreConnectionRequest) GetConnectionParamsOk() (*UpdateExternalDatastoreConnectionRequestConnectionParams, bool)`

GetConnectionParamsOk returns a tuple with the ConnectionParams field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionParams

`func (o *UpdateExternalDatastoreConnectionRequest) SetConnectionParams(v UpdateExternalDatastoreConnectionRequestConnectionParams)`

SetConnectionParams sets ConnectionParams field to given value.

### HasConnectionParams

`func (o *UpdateExternalDatastoreConnectionRequest) HasConnectionParams() bool`

HasConnectionParams returns a boolean if a field has been set.

### GetClusterId

`func (o *UpdateExternalDatastoreConnectionRequest) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *UpdateExternalDatastoreConnectionRequest) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *UpdateExternalDatastoreConnectionRequest) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### GetOwner

`func (o *UpdateExternalDatastoreConnectionRequest) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *UpdateExternalDatastoreConnectionRequest) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *UpdateExternalDatastoreConnectionRequest) SetOwner(v string)`

SetOwner sets Owner field to given value.


### GetEnabledForAggregationWidgets

`func (o *UpdateExternalDatastoreConnectionRequest) GetEnabledForAggregationWidgets() bool`

GetEnabledForAggregationWidgets returns the EnabledForAggregationWidgets field if non-nil, zero value otherwise.

### GetEnabledForAggregationWidgetsOk

`func (o *UpdateExternalDatastoreConnectionRequest) GetEnabledForAggregationWidgetsOk() (*bool, bool)`

GetEnabledForAggregationWidgetsOk returns a tuple with the EnabledForAggregationWidgets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabledForAggregationWidgets

`func (o *UpdateExternalDatastoreConnectionRequest) SetEnabledForAggregationWidgets(v bool)`

SetEnabledForAggregationWidgets sets EnabledForAggregationWidgets field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


