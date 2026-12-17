# UpdateExternalDatastoreConnectionRequestConnectionParams

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**Auth** | [**CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuth**](CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuth.md) |  | 
**User** | **string** | Database user that Tsuga connects as. Grant it read-only access. | 
**Password** | Pointer to **string** | Password of the database user. Write-only: Tsuga stores it encrypted and never returns it. | [optional] 
**Host** | **string** | Host name of the Databricks workspace, such as &#x60;dbc-1234abcd-5678.cloud.databricks.com&#x60;, without scheme. | 
**Port** | **int32** | TCP port of the database server. | 
**DbName** | **string** | Name of the database to query. | 
**SslRequire** | **bool** | Whether the connection must use TLS. | 
**WarehouseId** | **string** | ID of the Databricks SQL warehouse that runs the queries. | 
**ClientId** | **string** | OAuth client ID of the Databricks service principal. | 
**ClientSecret** | Pointer to **string** | OAuth secret of the Databricks service principal. Write-only: Tsuga stores it encrypted and never returns it. | [optional] 
**Catalog** | Pointer to **string** | Default Unity Catalog catalog of the queries. | [optional] 
**Schema** | Pointer to **string** | Default schema of the queries. | [optional] 

## Methods

### NewUpdateExternalDatastoreConnectionRequestConnectionParams

`func NewUpdateExternalDatastoreConnectionRequestConnectionParams(type_ string, auth CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuth, user string, host string, port int32, dbName string, sslRequire bool, warehouseId string, clientId string, ) *UpdateExternalDatastoreConnectionRequestConnectionParams`

NewUpdateExternalDatastoreConnectionRequestConnectionParams instantiates a new UpdateExternalDatastoreConnectionRequestConnectionParams object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateExternalDatastoreConnectionRequestConnectionParamsWithDefaults

`func NewUpdateExternalDatastoreConnectionRequestConnectionParamsWithDefaults() *UpdateExternalDatastoreConnectionRequestConnectionParams`

NewUpdateExternalDatastoreConnectionRequestConnectionParamsWithDefaults instantiates a new UpdateExternalDatastoreConnectionRequestConnectionParams object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) SetType(v string)`

SetType sets Type field to given value.


### GetAuth

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetAuth() CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuth`

GetAuth returns the Auth field if non-nil, zero value otherwise.

### GetAuthOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetAuthOk() (*CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuth, bool)`

GetAuthOk returns a tuple with the Auth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuth

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) SetAuth(v CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuth)`

SetAuth sets Auth field to given value.


### GetUser

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) SetUser(v string)`

SetUser sets User field to given value.


### GetPassword

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) SetPassword(v string)`

SetPassword sets Password field to given value.

### HasPassword

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) HasPassword() bool`

HasPassword returns a boolean if a field has been set.

### GetHost

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) SetHost(v string)`

SetHost sets Host field to given value.


### GetPort

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) SetPort(v int32)`

SetPort sets Port field to given value.


### GetDbName

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetDbName() string`

GetDbName returns the DbName field if non-nil, zero value otherwise.

### GetDbNameOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetDbNameOk() (*string, bool)`

GetDbNameOk returns a tuple with the DbName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbName

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) SetDbName(v string)`

SetDbName sets DbName field to given value.


### GetSslRequire

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetSslRequire() bool`

GetSslRequire returns the SslRequire field if non-nil, zero value otherwise.

### GetSslRequireOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetSslRequireOk() (*bool, bool)`

GetSslRequireOk returns a tuple with the SslRequire field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslRequire

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) SetSslRequire(v bool)`

SetSslRequire sets SslRequire field to given value.


### GetWarehouseId

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetWarehouseId() string`

GetWarehouseId returns the WarehouseId field if non-nil, zero value otherwise.

### GetWarehouseIdOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetWarehouseIdOk() (*string, bool)`

GetWarehouseIdOk returns a tuple with the WarehouseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarehouseId

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) SetWarehouseId(v string)`

SetWarehouseId sets WarehouseId field to given value.


### GetClientId

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetClientSecret() string`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetClientSecretOk() (*string, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) SetClientSecret(v string)`

SetClientSecret sets ClientSecret field to given value.

### HasClientSecret

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) HasClientSecret() bool`

HasClientSecret returns a boolean if a field has been set.

### GetCatalog

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetCatalog() string`

GetCatalog returns the Catalog field if non-nil, zero value otherwise.

### GetCatalogOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetCatalogOk() (*string, bool)`

GetCatalogOk returns a tuple with the Catalog field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCatalog

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) SetCatalog(v string)`

SetCatalog sets Catalog field to given value.

### HasCatalog

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) HasCatalog() bool`

HasCatalog returns a boolean if a field has been set.

### GetSchema

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetSchema() string`

GetSchema returns the Schema field if non-nil, zero value otherwise.

### GetSchemaOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) GetSchemaOk() (*string, bool)`

GetSchemaOk returns a tuple with the Schema field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchema

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) SetSchema(v string)`

SetSchema sets Schema field to given value.

### HasSchema

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParams) HasSchema() bool`

HasSchema returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


