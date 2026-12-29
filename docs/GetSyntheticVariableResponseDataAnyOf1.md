# GetSyntheticVariableResponseDataAnyOf1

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

### NewGetSyntheticVariableResponseDataAnyOf1

`func NewGetSyntheticVariableResponseDataAnyOf1(id string, name string, owner string, isSecret bool, createdAt string, updatedAt string, value string, ) *GetSyntheticVariableResponseDataAnyOf1`

NewGetSyntheticVariableResponseDataAnyOf1 instantiates a new GetSyntheticVariableResponseDataAnyOf1 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetSyntheticVariableResponseDataAnyOf1WithDefaults

`func NewGetSyntheticVariableResponseDataAnyOf1WithDefaults() *GetSyntheticVariableResponseDataAnyOf1`

NewGetSyntheticVariableResponseDataAnyOf1WithDefaults instantiates a new GetSyntheticVariableResponseDataAnyOf1 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GetSyntheticVariableResponseDataAnyOf1) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetSyntheticVariableResponseDataAnyOf1) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetSyntheticVariableResponseDataAnyOf1) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *GetSyntheticVariableResponseDataAnyOf1) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetSyntheticVariableResponseDataAnyOf1) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetSyntheticVariableResponseDataAnyOf1) SetName(v string)`

SetName sets Name field to given value.


### GetOwner

`func (o *GetSyntheticVariableResponseDataAnyOf1) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *GetSyntheticVariableResponseDataAnyOf1) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *GetSyntheticVariableResponseDataAnyOf1) SetOwner(v string)`

SetOwner sets Owner field to given value.


### GetIsSecret

`func (o *GetSyntheticVariableResponseDataAnyOf1) GetIsSecret() bool`

GetIsSecret returns the IsSecret field if non-nil, zero value otherwise.

### GetIsSecretOk

`func (o *GetSyntheticVariableResponseDataAnyOf1) GetIsSecretOk() (*bool, bool)`

GetIsSecretOk returns a tuple with the IsSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSecret

`func (o *GetSyntheticVariableResponseDataAnyOf1) SetIsSecret(v bool)`

SetIsSecret sets IsSecret field to given value.


### GetCreatedAt

`func (o *GetSyntheticVariableResponseDataAnyOf1) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *GetSyntheticVariableResponseDataAnyOf1) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *GetSyntheticVariableResponseDataAnyOf1) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *GetSyntheticVariableResponseDataAnyOf1) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *GetSyntheticVariableResponseDataAnyOf1) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *GetSyntheticVariableResponseDataAnyOf1) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetValue

`func (o *GetSyntheticVariableResponseDataAnyOf1) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *GetSyntheticVariableResponseDataAnyOf1) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *GetSyntheticVariableResponseDataAnyOf1) SetValue(v string)`

SetValue sets Value field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


