# CreateExternalDatastoreConnectionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Display name of the connection. | 
**ConnectionParams** | [**CreateExternalDatastoreConnectionRequestConnectionParams**](CreateExternalDatastoreConnectionRequestConnectionParams.md) |  | 
**ClusterId** | **string** | ID of the Tsuga cluster that runs the queries and must reach the database. | 
**Owner** | **string** | ID of the team that owns the connection. | 
**EnabledForAggregationWidgets** | **bool** | Whether dashboard widgets can chart the results of SQL queries on this connection. | 

## Methods

### NewCreateExternalDatastoreConnectionRequest

`func NewCreateExternalDatastoreConnectionRequest(name string, connectionParams CreateExternalDatastoreConnectionRequestConnectionParams, clusterId string, owner string, enabledForAggregationWidgets bool, ) *CreateExternalDatastoreConnectionRequest`

NewCreateExternalDatastoreConnectionRequest instantiates a new CreateExternalDatastoreConnectionRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateExternalDatastoreConnectionRequestWithDefaults

`func NewCreateExternalDatastoreConnectionRequestWithDefaults() *CreateExternalDatastoreConnectionRequest`

NewCreateExternalDatastoreConnectionRequestWithDefaults instantiates a new CreateExternalDatastoreConnectionRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateExternalDatastoreConnectionRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateExternalDatastoreConnectionRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateExternalDatastoreConnectionRequest) SetName(v string)`

SetName sets Name field to given value.


### GetConnectionParams

`func (o *CreateExternalDatastoreConnectionRequest) GetConnectionParams() CreateExternalDatastoreConnectionRequestConnectionParams`

GetConnectionParams returns the ConnectionParams field if non-nil, zero value otherwise.

### GetConnectionParamsOk

`func (o *CreateExternalDatastoreConnectionRequest) GetConnectionParamsOk() (*CreateExternalDatastoreConnectionRequestConnectionParams, bool)`

GetConnectionParamsOk returns a tuple with the ConnectionParams field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionParams

`func (o *CreateExternalDatastoreConnectionRequest) SetConnectionParams(v CreateExternalDatastoreConnectionRequestConnectionParams)`

SetConnectionParams sets ConnectionParams field to given value.


### GetClusterId

`func (o *CreateExternalDatastoreConnectionRequest) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *CreateExternalDatastoreConnectionRequest) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *CreateExternalDatastoreConnectionRequest) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.


### GetOwner

`func (o *CreateExternalDatastoreConnectionRequest) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *CreateExternalDatastoreConnectionRequest) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *CreateExternalDatastoreConnectionRequest) SetOwner(v string)`

SetOwner sets Owner field to given value.


### GetEnabledForAggregationWidgets

`func (o *CreateExternalDatastoreConnectionRequest) GetEnabledForAggregationWidgets() bool`

GetEnabledForAggregationWidgets returns the EnabledForAggregationWidgets field if non-nil, zero value otherwise.

### GetEnabledForAggregationWidgetsOk

`func (o *CreateExternalDatastoreConnectionRequest) GetEnabledForAggregationWidgetsOk() (*bool, bool)`

GetEnabledForAggregationWidgetsOk returns a tuple with the EnabledForAggregationWidgets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabledForAggregationWidgets

`func (o *CreateExternalDatastoreConnectionRequest) SetEnabledForAggregationWidgets(v bool)`

SetEnabledForAggregationWidgets sets EnabledForAggregationWidgets field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


