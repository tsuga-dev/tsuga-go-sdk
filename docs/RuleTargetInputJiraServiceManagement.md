# RuleTargetInputJiraServiceManagement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Jira Service Management target backed by a configured Jira Service Management integration. It creates an alert while the Tsuga alert fires and closes it on recovery. | 
**IntegrationId** | **string** | Identifier of the Jira Service Management integration to use | 
**RenotifyConfig** | Pointer to [**InputRenotifyConfig**](InputRenotifyConfig.md) |  | [optional] 

## Methods

### NewRuleTargetInputJiraServiceManagement

`func NewRuleTargetInputJiraServiceManagement(type_ string, integrationId string, ) *RuleTargetInputJiraServiceManagement`

NewRuleTargetInputJiraServiceManagement instantiates a new RuleTargetInputJiraServiceManagement object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRuleTargetInputJiraServiceManagementWithDefaults

`func NewRuleTargetInputJiraServiceManagementWithDefaults() *RuleTargetInputJiraServiceManagement`

NewRuleTargetInputJiraServiceManagementWithDefaults instantiates a new RuleTargetInputJiraServiceManagement object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *RuleTargetInputJiraServiceManagement) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *RuleTargetInputJiraServiceManagement) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *RuleTargetInputJiraServiceManagement) SetType(v string)`

SetType sets Type field to given value.


### GetIntegrationId

`func (o *RuleTargetInputJiraServiceManagement) GetIntegrationId() string`

GetIntegrationId returns the IntegrationId field if non-nil, zero value otherwise.

### GetIntegrationIdOk

`func (o *RuleTargetInputJiraServiceManagement) GetIntegrationIdOk() (*string, bool)`

GetIntegrationIdOk returns a tuple with the IntegrationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntegrationId

`func (o *RuleTargetInputJiraServiceManagement) SetIntegrationId(v string)`

SetIntegrationId sets IntegrationId field to given value.


### GetRenotifyConfig

`func (o *RuleTargetInputJiraServiceManagement) GetRenotifyConfig() InputRenotifyConfig`

GetRenotifyConfig returns the RenotifyConfig field if non-nil, zero value otherwise.

### GetRenotifyConfigOk

`func (o *RuleTargetInputJiraServiceManagement) GetRenotifyConfigOk() (*InputRenotifyConfig, bool)`

GetRenotifyConfigOk returns a tuple with the RenotifyConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRenotifyConfig

`func (o *RuleTargetInputJiraServiceManagement) SetRenotifyConfig(v InputRenotifyConfig)`

SetRenotifyConfig sets RenotifyConfig field to given value.

### HasRenotifyConfig

`func (o *RuleTargetInputJiraServiceManagement) HasRenotifyConfig() bool`

HasRenotifyConfig returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


