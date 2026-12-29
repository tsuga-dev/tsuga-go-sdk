# UpdateSyntheticTestRequestStepsInnerDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Method** | **string** | HTTP method of the request. | 
**Endpoint** | **string** | URL the step sends its request to. It can refer to a variable or an earlier output as &#x60;{{ NAME }}&#x60;. | 
**Headers** | [**map[string]UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue**](UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue.md) | Request headers, by header name. | 
**Cookie** | [**map[string]UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue**](UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue.md) | Cookies to send with the request, by cookie name. | 
**Auth** | Pointer to [**UpdateSyntheticTestRequestStepsInnerDefinitionAuth**](UpdateSyntheticTestRequestStepsInnerDefinitionAuth.md) |  | [optional] 
**Body** | Pointer to [**UpdateSyntheticTestRequestStepsInnerDefinitionBody**](UpdateSyntheticTestRequestStepsInnerDefinitionBody.md) |  | [optional] 

## Methods

### NewUpdateSyntheticTestRequestStepsInnerDefinition

`func NewUpdateSyntheticTestRequestStepsInnerDefinition(method string, endpoint string, headers map[string]UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue, cookie map[string]UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue, ) *UpdateSyntheticTestRequestStepsInnerDefinition`

NewUpdateSyntheticTestRequestStepsInnerDefinition instantiates a new UpdateSyntheticTestRequestStepsInnerDefinition object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateSyntheticTestRequestStepsInnerDefinitionWithDefaults

`func NewUpdateSyntheticTestRequestStepsInnerDefinitionWithDefaults() *UpdateSyntheticTestRequestStepsInnerDefinition`

NewUpdateSyntheticTestRequestStepsInnerDefinitionWithDefaults instantiates a new UpdateSyntheticTestRequestStepsInnerDefinition object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMethod

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) GetMethod() string`

GetMethod returns the Method field if non-nil, zero value otherwise.

### GetMethodOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) GetMethodOk() (*string, bool)`

GetMethodOk returns a tuple with the Method field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMethod

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) SetMethod(v string)`

SetMethod sets Method field to given value.


### GetEndpoint

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) GetEndpoint() string`

GetEndpoint returns the Endpoint field if non-nil, zero value otherwise.

### GetEndpointOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) GetEndpointOk() (*string, bool)`

GetEndpointOk returns a tuple with the Endpoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndpoint

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) SetEndpoint(v string)`

SetEndpoint sets Endpoint field to given value.


### GetHeaders

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) GetHeaders() map[string]UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue`

GetHeaders returns the Headers field if non-nil, zero value otherwise.

### GetHeadersOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) GetHeadersOk() (*map[string]UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue, bool)`

GetHeadersOk returns a tuple with the Headers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeaders

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) SetHeaders(v map[string]UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue)`

SetHeaders sets Headers field to given value.


### GetCookie

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) GetCookie() map[string]UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue`

GetCookie returns the Cookie field if non-nil, zero value otherwise.

### GetCookieOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) GetCookieOk() (*map[string]UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue, bool)`

GetCookieOk returns a tuple with the Cookie field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCookie

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) SetCookie(v map[string]UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue)`

SetCookie sets Cookie field to given value.


### GetAuth

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) GetAuth() UpdateSyntheticTestRequestStepsInnerDefinitionAuth`

GetAuth returns the Auth field if non-nil, zero value otherwise.

### GetAuthOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) GetAuthOk() (*UpdateSyntheticTestRequestStepsInnerDefinitionAuth, bool)`

GetAuthOk returns a tuple with the Auth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuth

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) SetAuth(v UpdateSyntheticTestRequestStepsInnerDefinitionAuth)`

SetAuth sets Auth field to given value.

### HasAuth

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) HasAuth() bool`

HasAuth returns a boolean if a field has been set.

### GetBody

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) GetBody() UpdateSyntheticTestRequestStepsInnerDefinitionBody`

GetBody returns the Body field if non-nil, zero value otherwise.

### GetBodyOk

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) GetBodyOk() (*UpdateSyntheticTestRequestStepsInnerDefinitionBody, bool)`

GetBodyOk returns a tuple with the Body field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBody

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) SetBody(v UpdateSyntheticTestRequestStepsInnerDefinitionBody)`

SetBody sets Body field to given value.

### HasBody

`func (o *UpdateSyntheticTestRequestStepsInnerDefinition) HasBody() bool`

HasBody returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


