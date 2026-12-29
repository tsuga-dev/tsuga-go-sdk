# CreateSyntheticVariableRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name the synthetic tests of the team give the variable when they use it. | 
**Owner** | **string** | ID of the team that owns the variable. Only the synthetic tests of this team can use it. | 
**IsSecret** | **bool** | Whether the value is secret: reads never return a secret value, and a secret variable cannot become non-secret. | 
**Value** | **string** | Value of the variable. | 

## Methods

### NewCreateSyntheticVariableRequest

`func NewCreateSyntheticVariableRequest(name string, owner string, isSecret bool, value string, ) *CreateSyntheticVariableRequest`

NewCreateSyntheticVariableRequest instantiates a new CreateSyntheticVariableRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateSyntheticVariableRequestWithDefaults

`func NewCreateSyntheticVariableRequestWithDefaults() *CreateSyntheticVariableRequest`

NewCreateSyntheticVariableRequestWithDefaults instantiates a new CreateSyntheticVariableRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateSyntheticVariableRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateSyntheticVariableRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateSyntheticVariableRequest) SetName(v string)`

SetName sets Name field to given value.


### GetOwner

`func (o *CreateSyntheticVariableRequest) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *CreateSyntheticVariableRequest) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *CreateSyntheticVariableRequest) SetOwner(v string)`

SetOwner sets Owner field to given value.


### GetIsSecret

`func (o *CreateSyntheticVariableRequest) GetIsSecret() bool`

GetIsSecret returns the IsSecret field if non-nil, zero value otherwise.

### GetIsSecretOk

`func (o *CreateSyntheticVariableRequest) GetIsSecretOk() (*bool, bool)`

GetIsSecretOk returns a tuple with the IsSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSecret

`func (o *CreateSyntheticVariableRequest) SetIsSecret(v bool)`

SetIsSecret sets IsSecret field to given value.


### GetValue

`func (o *CreateSyntheticVariableRequest) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *CreateSyntheticVariableRequest) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *CreateSyntheticVariableRequest) SetValue(v string)`

SetValue sets Value field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


