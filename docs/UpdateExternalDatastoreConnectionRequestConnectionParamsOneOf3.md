# UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**Host** | **string** | Host name of the Databricks workspace, such as &#x60;dbc-1234abcd-5678.cloud.databricks.com&#x60;, without scheme. | 
**WarehouseId** | **string** | ID of the Databricks SQL warehouse that runs the queries. | 
**ClientId** | **string** | OAuth client ID of the Databricks service principal. | 
**ClientSecret** | Pointer to **string** | OAuth secret of the Databricks service principal. Write-only: Tsuga stores it encrypted and never returns it. | [optional] 
**Catalog** | Pointer to **string** | Default Unity Catalog catalog of the queries. | [optional] 
**Schema** | Pointer to **string** | Default schema of the queries. | [optional] 

## Methods

### NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3

`func NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3(type_ string, host string, warehouseId string, clientId string, ) *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3`

NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3 instantiates a new UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3WithDefaults

`func NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3WithDefaults() *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3`

NewUpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3WithDefaults instantiates a new UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) SetType(v string)`

SetType sets Type field to given value.


### GetHost

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) SetHost(v string)`

SetHost sets Host field to given value.


### GetWarehouseId

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) GetWarehouseId() string`

GetWarehouseId returns the WarehouseId field if non-nil, zero value otherwise.

### GetWarehouseIdOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) GetWarehouseIdOk() (*string, bool)`

GetWarehouseIdOk returns a tuple with the WarehouseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarehouseId

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) SetWarehouseId(v string)`

SetWarehouseId sets WarehouseId field to given value.


### GetClientId

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) GetClientSecret() string`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) GetClientSecretOk() (*string, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) SetClientSecret(v string)`

SetClientSecret sets ClientSecret field to given value.

### HasClientSecret

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) HasClientSecret() bool`

HasClientSecret returns a boolean if a field has been set.

### GetCatalog

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) GetCatalog() string`

GetCatalog returns the Catalog field if non-nil, zero value otherwise.

### GetCatalogOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) GetCatalogOk() (*string, bool)`

GetCatalogOk returns a tuple with the Catalog field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCatalog

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) SetCatalog(v string)`

SetCatalog sets Catalog field to given value.

### HasCatalog

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) HasCatalog() bool`

HasCatalog returns a boolean if a field has been set.

### GetSchema

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) GetSchema() string`

GetSchema returns the Schema field if non-nil, zero value otherwise.

### GetSchemaOk

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) GetSchemaOk() (*string, bool)`

GetSchemaOk returns a tuple with the Schema field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchema

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) SetSchema(v string)`

SetSchema sets Schema field to given value.

### HasSchema

`func (o *UpdateExternalDatastoreConnectionRequestConnectionParamsOneOf3) HasSchema() bool`

HasSchema returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


