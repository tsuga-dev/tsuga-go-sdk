# UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**User** | **string** | Database user that Tsuga connects as. Grant it read-only access. | 
**Password** | Pointer to **string** | Password of the database user. Write-only: Tsuga stores it encrypted and never returns it. | [optional] 
**Host** | **string** | Host name or IP address of the database server, reachable from the cluster. | 
**Port** | **int32** | TCP port of the database server. | 
**DbName** | **string** | Name of the database to query. | 
**SslRequire** | **bool** | Whether the connection must use TLS. | 

## Methods

### NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf

`func NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf(type_ string, user string, host string, port int32, dbName string, sslRequire bool, ) *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf`

NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf instantiates a new UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOfWithDefaults

`func NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOfWithDefaults() *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf`

NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOfWithDefaults instantiates a new UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) SetType(v string)`

SetType sets Type field to given value.


### GetUser

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) SetUser(v string)`

SetUser sets User field to given value.


### GetPassword

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) SetPassword(v string)`

SetPassword sets Password field to given value.

### HasPassword

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) HasPassword() bool`

HasPassword returns a boolean if a field has been set.

### GetHost

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) SetHost(v string)`

SetHost sets Host field to given value.


### GetPort

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) SetPort(v int32)`

SetPort sets Port field to given value.


### GetDbName

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) GetDbName() string`

GetDbName returns the DbName field if non-nil, zero value otherwise.

### GetDbNameOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) GetDbNameOk() (*string, bool)`

GetDbNameOk returns a tuple with the DbName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbName

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) SetDbName(v string)`

SetDbName sets DbName field to given value.


### GetSslRequire

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) GetSslRequire() bool`

GetSslRequire returns the SslRequire field if non-nil, zero value otherwise.

### GetSslRequireOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) GetSslRequireOk() (*bool, bool)`

GetSslRequireOk returns a tuple with the SslRequire field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslRequire

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf) SetSslRequire(v bool)`

SetSslRequire sets SslRequire field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


