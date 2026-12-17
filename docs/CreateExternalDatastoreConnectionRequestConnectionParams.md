# CreateExternalDatastoreConnectionRequestConnectionParams

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**Auth** | [**CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuth**](CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuth.md) |  | 
**User** | **string** | Database user that Tsuga connects as. Grant it read-only access. | 
**Password** | **string** | Password of the database user. Write-only: Tsuga stores it encrypted and never returns it. | 
**Host** | **string** | Host name of the Databricks workspace, such as &#x60;dbc-1234abcd-5678.cloud.databricks.com&#x60;, without scheme. | 
**Port** | **int32** | TCP port of the database server. | 
**DbName** | **string** | Name of the database to query. | 
**SslRequire** | **bool** | Whether the connection must use TLS. | 
**WarehouseId** | **string** | ID of the Databricks SQL warehouse that runs the queries. | 
**ClientId** | **string** | OAuth client ID of the Databricks service principal. | 
**ClientSecret** | **string** | OAuth secret of the Databricks service principal. Write-only: Tsuga stores it encrypted and never returns it. | 
**Catalog** | Pointer to **string** | Default Unity Catalog catalog of the queries. | [optional] 
**Schema** | Pointer to **string** | Default schema of the queries. | [optional] 

## Methods

### NewCreateExternalDatastoreConnectionRequestConnectionParams

`func NewCreateExternalDatastoreConnectionRequestConnectionParams(type_ string, auth CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuth, user string, password string, host string, port int32, dbName string, sslRequire bool, warehouseId string, clientId string, clientSecret string, ) *CreateExternalDatastoreConnectionRequestConnectionParams`

NewCreateExternalDatastoreConnectionRequestConnectionParams instantiates a new CreateExternalDatastoreConnectionRequestConnectionParams object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateExternalDatastoreConnectionRequestConnectionParamsWithDefaults

`func NewCreateExternalDatastoreConnectionRequestConnectionParamsWithDefaults() *CreateExternalDatastoreConnectionRequestConnectionParams`

NewCreateExternalDatastoreConnectionRequestConnectionParamsWithDefaults instantiates a new CreateExternalDatastoreConnectionRequestConnectionParams object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) SetType(v string)`

SetType sets Type field to given value.


### GetAuth

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetAuth() CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuth`

GetAuth returns the Auth field if non-nil, zero value otherwise.

### GetAuthOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetAuthOk() (*CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuth, bool)`

GetAuthOk returns a tuple with the Auth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuth

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) SetAuth(v CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuth)`

SetAuth sets Auth field to given value.


### GetUser

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) SetUser(v string)`

SetUser sets User field to given value.


### GetPassword

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) SetPassword(v string)`

SetPassword sets Password field to given value.


### GetHost

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) SetHost(v string)`

SetHost sets Host field to given value.


### GetPort

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) SetPort(v int32)`

SetPort sets Port field to given value.


### GetDbName

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetDbName() string`

GetDbName returns the DbName field if non-nil, zero value otherwise.

### GetDbNameOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetDbNameOk() (*string, bool)`

GetDbNameOk returns a tuple with the DbName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbName

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) SetDbName(v string)`

SetDbName sets DbName field to given value.


### GetSslRequire

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetSslRequire() bool`

GetSslRequire returns the SslRequire field if non-nil, zero value otherwise.

### GetSslRequireOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetSslRequireOk() (*bool, bool)`

GetSslRequireOk returns a tuple with the SslRequire field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslRequire

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) SetSslRequire(v bool)`

SetSslRequire sets SslRequire field to given value.


### GetWarehouseId

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetWarehouseId() string`

GetWarehouseId returns the WarehouseId field if non-nil, zero value otherwise.

### GetWarehouseIdOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetWarehouseIdOk() (*string, bool)`

GetWarehouseIdOk returns a tuple with the WarehouseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarehouseId

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) SetWarehouseId(v string)`

SetWarehouseId sets WarehouseId field to given value.


### GetClientId

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetClientSecret() string`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetClientSecretOk() (*string, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) SetClientSecret(v string)`

SetClientSecret sets ClientSecret field to given value.


### GetCatalog

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetCatalog() string`

GetCatalog returns the Catalog field if non-nil, zero value otherwise.

### GetCatalogOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetCatalogOk() (*string, bool)`

GetCatalogOk returns a tuple with the Catalog field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCatalog

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) SetCatalog(v string)`

SetCatalog sets Catalog field to given value.

### HasCatalog

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) HasCatalog() bool`

HasCatalog returns a boolean if a field has been set.

### GetSchema

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetSchema() string`

GetSchema returns the Schema field if non-nil, zero value otherwise.

### GetSchemaOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) GetSchemaOk() (*string, bool)`

GetSchemaOk returns a tuple with the Schema field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchema

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) SetSchema(v string)`

SetSchema sets Schema field to given value.

### HasSchema

`func (o *CreateExternalDatastoreConnectionRequestConnectionParams) HasSchema() bool`

HasSchema returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


