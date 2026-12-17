# CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**User** | **string** | Database user that Tsuga connects as. Grant it read-only access. | 
**Password** | **string** | Password of the database user. Write-only: Tsuga stores it encrypted and never returns it. | 
**Host** | **string** | Host name or IP address of the database server, reachable from the cluster. | 
**Port** | **int32** | TCP port of the database server. | 
**DbName** | **string** | Name of the database to query. | 
**SslRequire** | **bool** | Whether the connection must use TLS. | 

## Methods

### NewCreateExternalDatastoreConnectionRequestConnectionParamsOneOf1

`func NewCreateExternalDatastoreConnectionRequestConnectionParamsOneOf1(type_ string, user string, password string, host string, port int32, dbName string, sslRequire bool, ) *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1`

NewCreateExternalDatastoreConnectionRequestConnectionParamsOneOf1 instantiates a new CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateExternalDatastoreConnectionRequestConnectionParamsOneOf1WithDefaults

`func NewCreateExternalDatastoreConnectionRequestConnectionParamsOneOf1WithDefaults() *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1`

NewCreateExternalDatastoreConnectionRequestConnectionParamsOneOf1WithDefaults instantiates a new CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) SetType(v string)`

SetType sets Type field to given value.


### GetUser

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) SetUser(v string)`

SetUser sets User field to given value.


### GetPassword

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) SetPassword(v string)`

SetPassword sets Password field to given value.


### GetHost

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) SetHost(v string)`

SetHost sets Host field to given value.


### GetPort

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) SetPort(v int32)`

SetPort sets Port field to given value.


### GetDbName

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetDbName() string`

GetDbName returns the DbName field if non-nil, zero value otherwise.

### GetDbNameOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetDbNameOk() (*string, bool)`

GetDbNameOk returns a tuple with the DbName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbName

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) SetDbName(v string)`

SetDbName sets DbName field to given value.


### GetSslRequire

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetSslRequire() bool`

GetSslRequire returns the SslRequire field if non-nil, zero value otherwise.

### GetSslRequireOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetSslRequireOk() (*bool, bool)`

GetSslRequireOk returns a tuple with the SslRequire field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslRequire

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOf1) SetSslRequire(v bool)`

SetSslRequire sets SslRequire field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


