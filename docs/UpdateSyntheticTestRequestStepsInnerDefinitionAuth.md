# UpdateSyntheticTestRequestStepsInnerDefinitionAuth

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**Token** | **string** | Bearer token sent in the &#x60;Authorization&#x60; header. It can refer to a variable or an earlier output as &#x60;{{ NAME }}&#x60;. | 
**Username** | **string** | User name of HTTP basic authentication. It can refer to a variable or an earlier output as &#x60;{{ NAME }}&#x60;. | 
**Password** | **string** | Password of HTTP basic authentication. It can refer to a variable or an earlier output as &#x60;{{ NAME }}&#x60;. | 
**Key** | **string** | Name of the header that carries the API key. | 
**Value** | **string** | API key sent in the &#x60;key&#x60; header. It can refer to a variable or an earlier output as &#x60;{{ NAME }}&#x60;. | 
**TokenUrl** | **string** | URL of the OAuth 2.0 token endpoint the step gets its access token from. | 
**ClientId** | **string** | OAuth 2.0 client ID. It can refer to a variable or an earlier output as &#x60;{{ NAME }}&#x60;. | 
**ClientSecret** | **string** | OAuth 2.0 client secret. It can refer to a variable or an earlier output as &#x60;{{ NAME }}&#x60;. | 
**Scope** | Pointer to **string** | OAuth 2.0 scopes to request, separated by spaces. | [optional] 

## Methods

### NewUpdateSyntheticTestRequestStepsInnerDefinitionAuth

`func NewUpdateSyntheticTestRequestStepsInnerDefinitionAuth(type_ string, token string, username string, password string, key string, value string, tokenUrl string, clientId string, clientSecret string, ) *UpdateSyntheticTestRequestStepsInnerDefinitionAuth`

NewUpdateSyntheticTestRequestStepsInnerDefinitionAuth instantiates a new UpdateSyntheticTestRequestStepsInnerDefinitionAuth object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateSyntheticTestRequestStepsInnerDefinitionAuthWithDefaults

`func NewUpdateSyntheticTestRequestStepsInnerDefinitionAuthWithDefaults() *UpdateSyntheticTestRequestStepsInnerDefinitionAuth`

NewUpdateSyntheticTestRequestStepsInnerDefinitionAuthWithDefaults instantiates a new UpdateSyntheticTestRequestStepsInnerDefinitionAuth object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) SetType(v string)`

SetType sets Type field to given value.


### GetToken

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) SetToken(v string)`

SetToken sets Token field to given value.


### GetUsername

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) SetUsername(v string)`

SetUsername sets Username field to given value.


### GetPassword

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) SetPassword(v string)`

SetPassword sets Password field to given value.


### GetKey

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) SetKey(v string)`

SetKey sets Key field to given value.


### GetValue

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) SetValue(v string)`

SetValue sets Value field to given value.


### GetTokenUrl

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetTokenUrl() string`

GetTokenUrl returns the TokenUrl field if non-nil, zero value otherwise.

### GetTokenUrlOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetTokenUrlOk() (*string, bool)`

GetTokenUrlOk returns a tuple with the TokenUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTokenUrl

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) SetTokenUrl(v string)`

SetTokenUrl sets TokenUrl field to given value.


### GetClientId

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetClientSecret() string`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetClientSecretOk() (*string, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) SetClientSecret(v string)`

SetClientSecret sets ClientSecret field to given value.


### GetScope

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetScope() string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) GetScopeOk() (*string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) SetScope(v string)`

SetScope sets Scope field to given value.

### HasScope

`func (o *UpdateSyntheticTestRequestStepsInnerDefinitionAuth) HasScope() bool`

HasScope returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


