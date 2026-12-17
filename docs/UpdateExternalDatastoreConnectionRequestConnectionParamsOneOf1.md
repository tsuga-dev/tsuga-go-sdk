# UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1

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

### NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1

`func NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1(type_ string, user string, host string, port int32, dbName string, sslRequire bool, ) *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1`

NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1 instantiates a new UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1WithDefaults

`func NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1WithDefaults() *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1`

NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1WithDefaults instantiates a new UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) SetType(v string)`

SetType sets Type field to given value.


### GetUser

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) SetUser(v string)`

SetUser sets User field to given value.


### GetPassword

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) SetPassword(v string)`

SetPassword sets Password field to given value.

### HasPassword

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) HasPassword() bool`

HasPassword returns a boolean if a field has been set.

### GetHost

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) SetHost(v string)`

SetHost sets Host field to given value.


### GetPort

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) SetPort(v int32)`

SetPort sets Port field to given value.


### GetDbName

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetDbName() string`

GetDbName returns the DbName field if non-nil, zero value otherwise.

### GetDbNameOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetDbNameOk() (*string, bool)`

GetDbNameOk returns a tuple with the DbName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbName

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) SetDbName(v string)`

SetDbName sets DbName field to given value.


### GetSslRequire

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetSslRequire() bool`

GetSslRequire returns the SslRequire field if non-nil, zero value otherwise.

### GetSslRequireOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) GetSslRequireOk() (*bool, bool)`

GetSslRequireOk returns a tuple with the SslRequire field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslRequire

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf1) SetSslRequire(v bool)`

SetSslRequire sets SslRequire field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


