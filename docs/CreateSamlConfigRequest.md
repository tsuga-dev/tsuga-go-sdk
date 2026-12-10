# CreateSamlConfigRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Domains** | **[]string** | Email domains whose members sign in through this identity provider. Each domain must already be an allowed domain of the organization, and a domain can belong to only one SAML configuration. | 
**Provider** | **string** | Identity provider type. It only changes the setup help shown in the app; use &#x60;other&#x60; for any provider not listed. | 
**IdpEntityId** | **string** | Entity ID (issuer) of the identity provider, as shown in its SAML application metadata. | 
**SsoUrl** | **string** | HTTPS single sign-on URL of the identity provider, where Tsuga sends SAML authentication requests. | 
**Certificate** | **string** | Public X.509 signing certificate of the identity provider, used to verify SAML responses. It is not a secret. | 
**JitConfig** | [**CreateSamlConfigRequestJitConfig**](CreateSamlConfigRequestJitConfig.md) |  | 

## Methods

### NewCreateSamlConfigRequest

`func NewCreateSamlConfigRequest(domains []string, provider string, idpEntityId string, ssoUrl string, certificate string, jitConfig CreateSamlConfigRequestJitConfig, ) *CreateSamlConfigRequest`

NewCreateSamlConfigRequest instantiates a new CreateSamlConfigRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateSamlConfigRequestWithDefaults

`func NewCreateSamlConfigRequestWithDefaults() *CreateSamlConfigRequest`

NewCreateSamlConfigRequestWithDefaults instantiates a new CreateSamlConfigRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDomains

`func (o *CreateSamlConfigRequest) GetDomains() []string`

GetDomains returns the Domains field if non-nil, zero value otherwise.

### GetDomainsOk

`func (o *CreateSamlConfigRequest) GetDomainsOk() (*[]string, bool)`

GetDomainsOk returns a tuple with the Domains field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomains

`func (o *CreateSamlConfigRequest) SetDomains(v []string)`

SetDomains sets Domains field to given value.


### GetProvider

`func (o *CreateSamlConfigRequest) GetProvider() string`

GetProvider returns the Provider field if non-nil, zero value otherwise.

### GetProviderOk

`func (o *CreateSamlConfigRequest) GetProviderOk() (*string, bool)`

GetProviderOk returns a tuple with the Provider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvider

`func (o *CreateSamlConfigRequest) SetProvider(v string)`

SetProvider sets Provider field to given value.


### GetIdpEntityId

`func (o *CreateSamlConfigRequest) GetIdpEntityId() string`

GetIdpEntityId returns the IdpEntityId field if non-nil, zero value otherwise.

### GetIdpEntityIdOk

`func (o *CreateSamlConfigRequest) GetIdpEntityIdOk() (*string, bool)`

GetIdpEntityIdOk returns a tuple with the IdpEntityId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdpEntityId

`func (o *CreateSamlConfigRequest) SetIdpEntityId(v string)`

SetIdpEntityId sets IdpEntityId field to given value.


### GetSsoUrl

`func (o *CreateSamlConfigRequest) GetSsoUrl() string`

GetSsoUrl returns the SsoUrl field if non-nil, zero value otherwise.

### GetSsoUrlOk

`func (o *CreateSamlConfigRequest) GetSsoUrlOk() (*string, bool)`

GetSsoUrlOk returns a tuple with the SsoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSsoUrl

`func (o *CreateSamlConfigRequest) SetSsoUrl(v string)`

SetSsoUrl sets SsoUrl field to given value.


### GetCertificate

`func (o *CreateSamlConfigRequest) GetCertificate() string`

GetCertificate returns the Certificate field if non-nil, zero value otherwise.

### GetCertificateOk

`func (o *CreateSamlConfigRequest) GetCertificateOk() (*string, bool)`

GetCertificateOk returns a tuple with the Certificate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCertificate

`func (o *CreateSamlConfigRequest) SetCertificate(v string)`

SetCertificate sets Certificate field to given value.


### GetJitConfig

`func (o *CreateSamlConfigRequest) GetJitConfig() CreateSamlConfigRequestJitConfig`

GetJitConfig returns the JitConfig field if non-nil, zero value otherwise.

### GetJitConfigOk

`func (o *CreateSamlConfigRequest) GetJitConfigOk() (*CreateSamlConfigRequestJitConfig, bool)`

GetJitConfigOk returns a tuple with the JitConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJitConfig

`func (o *CreateSamlConfigRequest) SetJitConfig(v CreateSamlConfigRequestJitConfig)`

SetJitConfig sets JitConfig field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


