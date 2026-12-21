# UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**User** | **string** | Database user that Tsuga connects as. Grant it read-only access. | 
**Password** | Pointer to **string** | Password of the database user. Write-only: Tsuga stores it encrypted and never returns it. | [optional] 
**Host** | **string** | Host name or IP address of the database server, reachable from the cluster. | 
**Port** | **int32** | TCP port of the database server. | 
**DbName** | **string** | Name of the database to query. | 

## Methods

### NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2

`func NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2(type_ string, user string, host string, port int32, dbName string, ) *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2`

NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2 instantiates a new UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2WithDefaults

`func NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2WithDefaults() *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2`

NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2WithDefaults instantiates a new UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) SetType(v string)`

SetType sets Type field to given value.


### GetUser

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) SetUser(v string)`

SetUser sets User field to given value.


### GetPassword

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) SetPassword(v string)`

SetPassword sets Password field to given value.

### HasPassword

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) HasPassword() bool`

HasPassword returns a boolean if a field has been set.

### GetHost

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) SetHost(v string)`

SetHost sets Host field to given value.


### GetPort

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) SetPort(v int32)`

SetPort sets Port field to given value.


### GetDbName

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) GetDbName() string`

GetDbName returns the DbName field if non-nil, zero value otherwise.

### GetDbNameOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) GetDbNameOk() (*string, bool)`

GetDbNameOk returns a tuple with the DbName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbName

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf2) SetDbName(v string)`

SetDbName sets DbName field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


