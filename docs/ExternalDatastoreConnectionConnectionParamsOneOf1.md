# ExternalDatastoreConnectionConnectionParamsOneOf1

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**User** | **string** | Database user that Tsuga connects as. Grant it read-only access. | 
**Host** | **string** | Host name or IP address of the database server, reachable from the cluster. | 
**Port** | **int32** | TCP port of the database server. | 
**DbName** | **string** | Name of the database to query. | 
**SslRequire** | **bool** | Whether the connection must use TLS. | 

## Methods

### NewExternalDatastoreConnectionConnectionParamsOneOf1

`func NewExternalDatastoreConnectionConnectionParamsOneOf1(type_ string, user string, host string, port int32, dbName string, sslRequire bool, ) *ExternalDatastoreConnectionConnectionParamsOneOf1`

NewExternalDatastoreConnectionConnectionParamsOneOf1 instantiates a new ExternalDatastoreConnectionConnectionParamsOneOf1 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExternalDatastoreConnectionConnectionParamsOneOf1WithDefaults

`func NewExternalDatastoreConnectionConnectionParamsOneOf1WithDefaults() *ExternalDatastoreConnectionConnectionParamsOneOf1`

NewExternalDatastoreConnectionConnectionParamsOneOf1WithDefaults instantiates a new ExternalDatastoreConnectionConnectionParamsOneOf1 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) SetType(v string)`

SetType sets Type field to given value.


### GetUser

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) SetUser(v string)`

SetUser sets User field to given value.


### GetHost

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) SetHost(v string)`

SetHost sets Host field to given value.


### GetPort

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) SetPort(v int32)`

SetPort sets Port field to given value.


### GetDbName

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) GetDbName() string`

GetDbName returns the DbName field if non-nil, zero value otherwise.

### GetDbNameOk

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) GetDbNameOk() (*string, bool)`

GetDbNameOk returns a tuple with the DbName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbName

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) SetDbName(v string)`

SetDbName sets DbName field to given value.


### GetSslRequire

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) GetSslRequire() bool`

GetSslRequire returns the SslRequire field if non-nil, zero value otherwise.

### GetSslRequireOk

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) GetSslRequireOk() (*bool, bool)`

GetSslRequireOk returns a tuple with the SslRequire field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslRequire

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf1) SetSslRequire(v bool)`

SetSslRequire sets SslRequire field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


