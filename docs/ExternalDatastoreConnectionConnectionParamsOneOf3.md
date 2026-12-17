# ExternalDatastoreConnectionConnectionParamsOneOf3

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**Host** | **string** | Host name of the Databricks workspace, such as &#x60;dbc-1234abcd-5678.cloud.databricks.com&#x60;, without scheme. | 
**WarehouseId** | **string** | ID of the Databricks SQL warehouse that runs the queries. | 
**ClientId** | **string** | OAuth client ID of the Databricks service principal. | 
**Catalog** | Pointer to **string** | Default Unity Catalog catalog of the queries. | [optional] 
**Schema** | Pointer to **string** | Default schema of the queries. | [optional] 

## Methods

### NewExternalDatastoreConnectionConnectionParamsOneOf3

`func NewExternalDatastoreConnectionConnectionParamsOneOf3(type_ string, host string, warehouseId string, clientId string, ) *ExternalDatastoreConnectionConnectionParamsOneOf3`

NewExternalDatastoreConnectionConnectionParamsOneOf3 instantiates a new ExternalDatastoreConnectionConnectionParamsOneOf3 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExternalDatastoreConnectionConnectionParamsOneOf3WithDefaults

`func NewExternalDatastoreConnectionConnectionParamsOneOf3WithDefaults() *ExternalDatastoreConnectionConnectionParamsOneOf3`

NewExternalDatastoreConnectionConnectionParamsOneOf3WithDefaults instantiates a new ExternalDatastoreConnectionConnectionParamsOneOf3 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) SetType(v string)`

SetType sets Type field to given value.


### GetHost

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) SetHost(v string)`

SetHost sets Host field to given value.


### GetWarehouseId

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) GetWarehouseId() string`

GetWarehouseId returns the WarehouseId field if non-nil, zero value otherwise.

### GetWarehouseIdOk

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) GetWarehouseIdOk() (*string, bool)`

GetWarehouseIdOk returns a tuple with the WarehouseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarehouseId

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) SetWarehouseId(v string)`

SetWarehouseId sets WarehouseId field to given value.


### GetClientId

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetCatalog

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) GetCatalog() string`

GetCatalog returns the Catalog field if non-nil, zero value otherwise.

### GetCatalogOk

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) GetCatalogOk() (*string, bool)`

GetCatalogOk returns a tuple with the Catalog field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCatalog

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) SetCatalog(v string)`

SetCatalog sets Catalog field to given value.

### HasCatalog

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) HasCatalog() bool`

HasCatalog returns a boolean if a field has been set.

### GetSchema

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) GetSchema() string`

GetSchema returns the Schema field if non-nil, zero value otherwise.

### GetSchemaOk

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) GetSchemaOk() (*string, bool)`

GetSchemaOk returns a tuple with the Schema field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchema

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) SetSchema(v string)`

SetSchema sets Schema field to given value.

### HasSchema

`func (o *ExternalDatastoreConnectionConnectionParamsOneOf3) HasSchema() bool`

HasSchema returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


