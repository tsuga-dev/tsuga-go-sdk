# GetSyntheticVariableResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | ID of the synthetic variable. | 
**Name** | **string** | Name the synthetic tests of the team give the variable when they use it. | 
**Owner** | **string** | ID of the team that owns the variable. Only the synthetic tests of this team can use it. | 
**IsSecret** | **bool** | Whether the value is secret: reads never return a secret value, and a secret variable cannot become non-secret. | 
**CreatedAt** | **string** | When the variable was created, in ISO 8601. | 
**UpdatedAt** | **string** | When the variable was last updated, in ISO 8601. | 
**Value** | **string** | Value of the variable. | 

## Methods

### NewGetSyntheticVariableResponseData

`func NewGetSyntheticVariableResponseData(id string, name string, owner string, isSecret bool, createdAt string, updatedAt string, value string, ) *GetSyntheticVariableResponseData`

NewGetSyntheticVariableResponseData instantiates a new GetSyntheticVariableResponseData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetSyntheticVariableResponseDataWithDefaults

`func NewGetSyntheticVariableResponseDataWithDefaults() *GetSyntheticVariableResponseData`

NewGetSyntheticVariableResponseDataWithDefaults instantiates a new GetSyntheticVariableResponseData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GetSyntheticVariableResponseData) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetSyntheticVariableResponseData) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetSyntheticVariableResponseData) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *GetSyntheticVariableResponseData) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetSyntheticVariableResponseData) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetSyntheticVariableResponseData) SetName(v string)`

SetName sets Name field to given value.


### GetOwner

`func (o *GetSyntheticVariableResponseData) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *GetSyntheticVariableResponseData) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *GetSyntheticVariableResponseData) SetOwner(v string)`

SetOwner sets Owner field to given value.


### GetIsSecret

`func (o *GetSyntheticVariableResponseData) GetIsSecret() bool`

GetIsSecret returns the IsSecret field if non-nil, zero value otherwise.

### GetIsSecretOk

`func (o *GetSyntheticVariableResponseData) GetIsSecretOk() (*bool, bool)`

GetIsSecretOk returns a tuple with the IsSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSecret

`func (o *GetSyntheticVariableResponseData) SetIsSecret(v bool)`

SetIsSecret sets IsSecret field to given value.


### GetCreatedAt

`func (o *GetSyntheticVariableResponseData) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *GetSyntheticVariableResponseData) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *GetSyntheticVariableResponseData) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *GetSyntheticVariableResponseData) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *GetSyntheticVariableResponseData) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *GetSyntheticVariableResponseData) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetValue

`func (o *GetSyntheticVariableResponseData) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *GetSyntheticVariableResponseData) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *GetSyntheticVariableResponseData) SetValue(v string)`

SetValue sets Value field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


