# RuleTargetConfigRootly

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Rootly target backed by a configured Rootly integration. | 
**IntegrationId** | **string** | Identifier of the Rootly integration to use | 
**IntegrationName** | **string** | Human readable name of the Rootly integration | 
**RenotifyConfig** | Pointer to [**RenotifyConfig**](RenotifyConfig.md) |  | [optional] 

## Methods

### NewRuleTargetConfigRootly

`func NewRuleTargetConfigRootly(type_ string, integrationId string, integrationName string, ) *RuleTargetConfigRootly`

NewRuleTargetConfigRootly instantiates a new RuleTargetConfigRootly object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRuleTargetConfigRootlyWithDefaults

`func NewRuleTargetConfigRootlyWithDefaults() *RuleTargetConfigRootly`

NewRuleTargetConfigRootlyWithDefaults instantiates a new RuleTargetConfigRootly object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *RuleTargetConfigRootly) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *RuleTargetConfigRootly) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *RuleTargetConfigRootly) SetType(v string)`

SetType sets Type field to given value.


### GetIntegrationId

`func (o *RuleTargetConfigRootly) GetIntegrationId() string`

GetIntegrationId returns the IntegrationId field if non-nil, zero value otherwise.

### GetIntegrationIdOk

`func (o *RuleTargetConfigRootly) GetIntegrationIdOk() (*string, bool)`

GetIntegrationIdOk returns a tuple with the IntegrationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntegrationId

`func (o *RuleTargetConfigRootly) SetIntegrationId(v string)`

SetIntegrationId sets IntegrationId field to given value.


### GetIntegrationName

`func (o *RuleTargetConfigRootly) GetIntegrationName() string`

GetIntegrationName returns the IntegrationName field if non-nil, zero value otherwise.

### GetIntegrationNameOk

`func (o *RuleTargetConfigRootly) GetIntegrationNameOk() (*string, bool)`

GetIntegrationNameOk returns a tuple with the IntegrationName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntegrationName

`func (o *RuleTargetConfigRootly) SetIntegrationName(v string)`

SetIntegrationName sets IntegrationName field to given value.


### GetRenotifyConfig

`func (o *RuleTargetConfigRootly) GetRenotifyConfig() RenotifyConfig`

GetRenotifyConfig returns the RenotifyConfig field if non-nil, zero value otherwise.

### GetRenotifyConfigOk

`func (o *RuleTargetConfigRootly) GetRenotifyConfigOk() (*RenotifyConfig, bool)`

GetRenotifyConfigOk returns a tuple with the RenotifyConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRenotifyConfig

`func (o *RuleTargetConfigRootly) SetRenotifyConfig(v RenotifyConfig)`

SetRenotifyConfig sets RenotifyConfig field to given value.

### HasRenotifyConfig

`func (o *RuleTargetConfigRootly) HasRenotifyConfig() bool`

HasRenotifyConfig returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


