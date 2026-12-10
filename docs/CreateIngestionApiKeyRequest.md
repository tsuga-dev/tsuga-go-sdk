# CreateIngestionApiKeyRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Kebab-case name for the ingestion API key. | 
**Owner** | **string** | Team ID that will own and manage the ingestion API key. | 
**Tags** | [**[]InputTag**](InputTag.md) | Key/value tags to apply to the resource. Tag policies may require specific keys or values. | 
**TeamOverrideFields** | **[]string** | Array form. | 
**EnvOverrideFields** | Pointer to **[]string** | Telemetry attribute names used to override the &#x60;env&#x60; tag of data sent with this key. The first attribute with a non-empty value wins; data without any keeps the key&#39;s &#x60;env&#x60; tag. Send null to clear existing override fields, or omit it on update to keep them. | [optional] 

## Methods

### NewCreateIngestionApiKeyRequest

`func NewCreateIngestionApiKeyRequest(name string, owner string, tags []InputTag, teamOverrideFields []*string, ) *CreateIngestionApiKeyRequest`

NewCreateIngestionApiKeyRequest instantiates a new CreateIngestionApiKeyRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateIngestionApiKeyRequestWithDefaults

`func NewCreateIngestionApiKeyRequestWithDefaults() *CreateIngestionApiKeyRequest`

NewCreateIngestionApiKeyRequestWithDefaults instantiates a new CreateIngestionApiKeyRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateIngestionApiKeyRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateIngestionApiKeyRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateIngestionApiKeyRequest) SetName(v string)`

SetName sets Name field to given value.


### GetOwner

`func (o *CreateIngestionApiKeyRequest) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *CreateIngestionApiKeyRequest) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *CreateIngestionApiKeyRequest) SetOwner(v string)`

SetOwner sets Owner field to given value.


### GetTags

`func (o *CreateIngestionApiKeyRequest) GetTags() []InputTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *CreateIngestionApiKeyRequest) GetTagsOk() (*[]InputTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *CreateIngestionApiKeyRequest) SetTags(v []InputTag)`

SetTags sets Tags field to given value.


### GetTeamOverrideFields

`func (o *CreateIngestionApiKeyRequest) GetTeamOverrideFields() []*string`

GetTeamOverrideFields returns the TeamOverrideFields field if non-nil, zero value otherwise.

### GetTeamOverrideFieldsOk

`func (o *CreateIngestionApiKeyRequest) GetTeamOverrideFieldsOk() (*[]*string, bool)`

GetTeamOverrideFieldsOk returns a tuple with the TeamOverrideFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeamOverrideFields

`func (o *CreateIngestionApiKeyRequest) SetTeamOverrideFields(v []*string)`

SetTeamOverrideFields sets TeamOverrideFields field to given value.


### SetTeamOverrideFieldsNil

`func (o *CreateIngestionApiKeyRequest) SetTeamOverrideFieldsNil(b bool)`

 SetTeamOverrideFieldsNil sets the value for TeamOverrideFields to be an explicit nil

### UnsetTeamOverrideFields
`func (o *CreateIngestionApiKeyRequest) UnsetTeamOverrideFields()`

UnsetTeamOverrideFields ensures that no value is present for TeamOverrideFields, not even an explicit nil
### GetEnvOverrideFields

`func (o *CreateIngestionApiKeyRequest) GetEnvOverrideFields() []string`

GetEnvOverrideFields returns the EnvOverrideFields field if non-nil, zero value otherwise.

### GetEnvOverrideFieldsOk

`func (o *CreateIngestionApiKeyRequest) GetEnvOverrideFieldsOk() (*[]string, bool)`

GetEnvOverrideFieldsOk returns a tuple with the EnvOverrideFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvOverrideFields

`func (o *CreateIngestionApiKeyRequest) SetEnvOverrideFields(v []string)`

SetEnvOverrideFields sets EnvOverrideFields field to given value.

### HasEnvOverrideFields

`func (o *CreateIngestionApiKeyRequest) HasEnvOverrideFields() bool`

HasEnvOverrideFields returns a boolean if a field has been set.

### SetEnvOverrideFieldsNil

`func (o *CreateIngestionApiKeyRequest) SetEnvOverrideFieldsNil(b bool)`

 SetEnvOverrideFieldsNil sets the value for EnvOverrideFields to be an explicit nil

### UnsetEnvOverrideFields
`func (o *CreateIngestionApiKeyRequest) UnsetEnvOverrideFields()`

UnsetEnvOverrideFields ensures that no value is present for EnvOverrideFields, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


