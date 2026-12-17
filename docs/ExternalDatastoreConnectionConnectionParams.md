# ExternalDatastoreConnectionConnectionParams

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**Auth** | [**ExternalDatastoreConnectionConnectionParamsOneOfAuth**](ExternalDatastoreConnectionConnectionParamsOneOfAuth.md) |  | 
**User** | **string** | Database user that Tsuga connects as. Grant it read-only access. | 
**Host** | **string** | Host name of the Databricks workspace, such as &#x60;dbc-1234abcd-5678.cloud.databricks.com&#x60;, without scheme. | 
**Port** | **int32** | TCP port of the database server. | 
**DbName** | **string** | Name of the database to query. | 
**SslRequire** | **bool** | Whether the connection must use TLS. | 
**WarehouseId** | **string** | ID of the Databricks SQL warehouse that runs the queries. | 
**ClientId** | **string** | OAuth client ID of the Databricks service principal. | 
**Catalog** | Pointer to **string** | Default Unity Catalog catalog of the queries. | [optional] 
**Schema** | Pointer to **string** | Default schema of the queries. | [optional] 

## Methods

### NewExternalDatastoreConnectionConnectionParams

`func NewExternalDatastoreConnectionConnectionParams(type_ string, auth ExternalDatastoreConnectionConnectionParamsOneOfAuth, user string, host string, port int32, dbName string, sslRequire bool, warehouseId string, clientId string, ) *ExternalDatastoreConnectionConnectionParams`

NewExternalDatastoreConnectionConnectionParams instantiates a new ExternalDatastoreConnectionConnectionParams object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExternalDatastoreConnectionConnectionParamsWithDefaults

`func NewExternalDatastoreConnectionConnectionParamsWithDefaults() *ExternalDatastoreConnectionConnectionParams`

NewExternalDatastoreConnectionConnectionParamsWithDefaults instantiates a new ExternalDatastoreConnectionConnectionParams object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *ExternalDatastoreConnectionConnectionParams) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ExternalDatastoreConnectionConnectionParams) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ExternalDatastoreConnectionConnectionParams) SetType(v string)`

SetType sets Type field to given value.


### GetAuth

`func (o *ExternalDatastoreConnectionConnectionParams) GetAuth() ExternalDatastoreConnectionConnectionParamsOneOfAuth`

GetAuth returns the Auth field if non-nil, zero value otherwise.

### GetAuthOk

`func (o *ExternalDatastoreConnectionConnectionParams) GetAuthOk() (*ExternalDatastoreConnectionConnectionParamsOneOfAuth, bool)`

GetAuthOk returns a tuple with the Auth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuth

`func (o *ExternalDatastoreConnectionConnectionParams) SetAuth(v ExternalDatastoreConnectionConnectionParamsOneOfAuth)`

SetAuth sets Auth field to given value.


### GetUser

`func (o *ExternalDatastoreConnectionConnectionParams) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *ExternalDatastoreConnectionConnectionParams) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *ExternalDatastoreConnectionConnectionParams) SetUser(v string)`

SetUser sets User field to given value.


### GetHost

`func (o *ExternalDatastoreConnectionConnectionParams) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *ExternalDatastoreConnectionConnectionParams) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *ExternalDatastoreConnectionConnectionParams) SetHost(v string)`

SetHost sets Host field to given value.


### GetPort

`func (o *ExternalDatastoreConnectionConnectionParams) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *ExternalDatastoreConnectionConnectionParams) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *ExternalDatastoreConnectionConnectionParams) SetPort(v int32)`

SetPort sets Port field to given value.


### GetDbName

`func (o *ExternalDatastoreConnectionConnectionParams) GetDbName() string`

GetDbName returns the DbName field if non-nil, zero value otherwise.

### GetDbNameOk

`func (o *ExternalDatastoreConnectionConnectionParams) GetDbNameOk() (*string, bool)`

GetDbNameOk returns a tuple with the DbName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbName

`func (o *ExternalDatastoreConnectionConnectionParams) SetDbName(v string)`

SetDbName sets DbName field to given value.


### GetSslRequire

`func (o *ExternalDatastoreConnectionConnectionParams) GetSslRequire() bool`

GetSslRequire returns the SslRequire field if non-nil, zero value otherwise.

### GetSslRequireOk

`func (o *ExternalDatastoreConnectionConnectionParams) GetSslRequireOk() (*bool, bool)`

GetSslRequireOk returns a tuple with the SslRequire field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslRequire

`func (o *ExternalDatastoreConnectionConnectionParams) SetSslRequire(v bool)`

SetSslRequire sets SslRequire field to given value.


### GetWarehouseId

`func (o *ExternalDatastoreConnectionConnectionParams) GetWarehouseId() string`

GetWarehouseId returns the WarehouseId field if non-nil, zero value otherwise.

### GetWarehouseIdOk

`func (o *ExternalDatastoreConnectionConnectionParams) GetWarehouseIdOk() (*string, bool)`

GetWarehouseIdOk returns a tuple with the WarehouseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarehouseId

`func (o *ExternalDatastoreConnectionConnectionParams) SetWarehouseId(v string)`

SetWarehouseId sets WarehouseId field to given value.


### GetClientId

`func (o *ExternalDatastoreConnectionConnectionParams) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *ExternalDatastoreConnectionConnectionParams) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *ExternalDatastoreConnectionConnectionParams) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetCatalog

`func (o *ExternalDatastoreConnectionConnectionParams) GetCatalog() string`

GetCatalog returns the Catalog field if non-nil, zero value otherwise.

### GetCatalogOk

`func (o *ExternalDatastoreConnectionConnectionParams) GetCatalogOk() (*string, bool)`

GetCatalogOk returns a tuple with the Catalog field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCatalog

`func (o *ExternalDatastoreConnectionConnectionParams) SetCatalog(v string)`

SetCatalog sets Catalog field to given value.

### HasCatalog

`func (o *ExternalDatastoreConnectionConnectionParams) HasCatalog() bool`

HasCatalog returns a boolean if a field has been set.

### GetSchema

`func (o *ExternalDatastoreConnectionConnectionParams) GetSchema() string`

GetSchema returns the Schema field if non-nil, zero value otherwise.

### GetSchemaOk

`func (o *ExternalDatastoreConnectionConnectionParams) GetSchemaOk() (*string, bool)`

GetSchemaOk returns a tuple with the Schema field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchema

`func (o *ExternalDatastoreConnectionConnectionParams) SetSchema(v string)`

SetSchema sets Schema field to given value.

### HasSchema

`func (o *ExternalDatastoreConnectionConnectionParams) HasSchema() bool`

HasSchema returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


