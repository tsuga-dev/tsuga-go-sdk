# UpdatePublicTokenRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Kebab-case name for the RUM public token. | 
**Owner** | **string** | Team ID that will own and manage the RUM public token. | 
**ApplicationType** | **string** | Kind of application the token is issued for. Only &#x60;web&#x60; telemetry is checked against &#x60;allowedUrlPrefixes&#x60;, since mobile applications do not send an &#x60;Origin&#x60; header. Fixed at creation: an update must resend the token&#39;s current value. | 
**AllowedUrlPrefixes** | **[]string** | URL prefixes which RUM telemetry data can be sent from. Supports wildcard matching. At least one prefix is required for &#x60;web&#x60; applications, and the array must be empty for &#x60;ios&#x60; and &#x60;android&#x60; applications. | 
**CollectClientIp** | Pointer to **bool** | Whether intake records the IP address each request comes from as &#x60;client.address&#x60; on RUM records, and derives the &#x60;geo&#x60; location from it. Defaults to false on creation. Omit it on update to keep the current value. | [optional] 
**Tags** | [**[]InputTag**](InputTag.md) | Key/value tags to apply to the resource. Tag policies may require specific keys or values. | 
**TeamOverrideFields** | **[]string** | Array form. | 
**EnvOverrideFields** | Pointer to **[]string** | Telemetry attribute names used to override the &#x60;env&#x60; tag of data sent with this token. The first attribute with a non-empty value wins; data without any keeps the token&#39;s &#x60;env&#x60; tag. Send null to clear existing override fields, or omit it on update to keep them. | [optional] 

## Methods

### NewUpdatePublicTokenRequest

`func NewUpdatePublicTokenRequest(name string, owner string, applicationType string, allowedUrlPrefixes []string, tags []InputTag, teamOverrideFields []string, ) *UpdatePublicTokenRequest`

NewUpdatePublicTokenRequest instantiates a new UpdatePublicTokenRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdatePublicTokenRequestWithDefaults

`func NewUpdatePublicTokenRequestWithDefaults() *UpdatePublicTokenRequest`

NewUpdatePublicTokenRequestWithDefaults instantiates a new UpdatePublicTokenRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *UpdatePublicTokenRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdatePublicTokenRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdatePublicTokenRequest) SetName(v string)`

SetName sets Name field to given value.


### GetOwner

`func (o *UpdatePublicTokenRequest) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *UpdatePublicTokenRequest) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *UpdatePublicTokenRequest) SetOwner(v string)`

SetOwner sets Owner field to given value.


### GetApplicationType

`func (o *UpdatePublicTokenRequest) GetApplicationType() string`

GetApplicationType returns the ApplicationType field if non-nil, zero value otherwise.

### GetApplicationTypeOk

`func (o *UpdatePublicTokenRequest) GetApplicationTypeOk() (*string, bool)`

GetApplicationTypeOk returns a tuple with the ApplicationType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationType

`func (o *UpdatePublicTokenRequest) SetApplicationType(v string)`

SetApplicationType sets ApplicationType field to given value.


### GetAllowedUrlPrefixes

`func (o *UpdatePublicTokenRequest) GetAllowedUrlPrefixes() []string`

GetAllowedUrlPrefixes returns the AllowedUrlPrefixes field if non-nil, zero value otherwise.

### GetAllowedUrlPrefixesOk

`func (o *UpdatePublicTokenRequest) GetAllowedUrlPrefixesOk() (*[]string, bool)`

GetAllowedUrlPrefixesOk returns a tuple with the AllowedUrlPrefixes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowedUrlPrefixes

`func (o *UpdatePublicTokenRequest) SetAllowedUrlPrefixes(v []string)`

SetAllowedUrlPrefixes sets AllowedUrlPrefixes field to given value.


### GetCollectClientIp

`func (o *UpdatePublicTokenRequest) GetCollectClientIp() bool`

GetCollectClientIp returns the CollectClientIp field if non-nil, zero value otherwise.

### GetCollectClientIpOk

`func (o *UpdatePublicTokenRequest) GetCollectClientIpOk() (*bool, bool)`

GetCollectClientIpOk returns a tuple with the CollectClientIp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCollectClientIp

`func (o *UpdatePublicTokenRequest) SetCollectClientIp(v bool)`

SetCollectClientIp sets CollectClientIp field to given value.

### HasCollectClientIp

`func (o *UpdatePublicTokenRequest) HasCollectClientIp() bool`

HasCollectClientIp returns a boolean if a field has been set.

### GetTags

`func (o *UpdatePublicTokenRequest) GetTags() []InputTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *UpdatePublicTokenRequest) GetTagsOk() (*[]InputTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *UpdatePublicTokenRequest) SetTags(v []InputTag)`

SetTags sets Tags field to given value.


### GetTeamOverrideFields

`func (o *UpdatePublicTokenRequest) GetTeamOverrideFields() []string`

GetTeamOverrideFields returns the TeamOverrideFields field if non-nil, zero value otherwise.

### GetTeamOverrideFieldsOk

`func (o *UpdatePublicTokenRequest) GetTeamOverrideFieldsOk() (*[]string, bool)`

GetTeamOverrideFieldsOk returns a tuple with the TeamOverrideFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeamOverrideFields

`func (o *UpdatePublicTokenRequest) SetTeamOverrideFields(v []string)`

SetTeamOverrideFields sets TeamOverrideFields field to given value.


### SetTeamOverrideFieldsNil

`func (o *UpdatePublicTokenRequest) SetTeamOverrideFieldsNil(b bool)`

 SetTeamOverrideFieldsNil sets the value for TeamOverrideFields to be an explicit nil

### UnsetTeamOverrideFields
`func (o *UpdatePublicTokenRequest) UnsetTeamOverrideFields()`

UnsetTeamOverrideFields ensures that no value is present for TeamOverrideFields, not even an explicit nil
### GetEnvOverrideFields

`func (o *UpdatePublicTokenRequest) GetEnvOverrideFields() []string`

GetEnvOverrideFields returns the EnvOverrideFields field if non-nil, zero value otherwise.

### GetEnvOverrideFieldsOk

`func (o *UpdatePublicTokenRequest) GetEnvOverrideFieldsOk() (*[]string, bool)`

GetEnvOverrideFieldsOk returns a tuple with the EnvOverrideFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvOverrideFields

`func (o *UpdatePublicTokenRequest) SetEnvOverrideFields(v []string)`

SetEnvOverrideFields sets EnvOverrideFields field to given value.

### HasEnvOverrideFields

`func (o *UpdatePublicTokenRequest) HasEnvOverrideFields() bool`

HasEnvOverrideFields returns a boolean if a field has been set.

### SetEnvOverrideFieldsNil

`func (o *UpdatePublicTokenRequest) SetEnvOverrideFieldsNil(b bool)`

 SetEnvOverrideFieldsNil sets the value for EnvOverrideFields to be an explicit nil

### UnsetEnvOverrideFields
`func (o *UpdatePublicTokenRequest) UnsetEnvOverrideFields()`

UnsetEnvOverrideFields ensures that no value is present for EnvOverrideFields, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


