# InputNotificationIntegrationJiraServiceManagementSetting

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Jira Service Management integration, which creates and closes alerts through an API integration. | 
**ApiKey** | **string** | API key of an API integration in Jira Service Management. Tsuga creates and closes alerts through that integration. | 

## Methods

### NewInputNotificationIntegrationJiraServiceManagementSetting

`func NewInputNotificationIntegrationJiraServiceManagementSetting(type_ string, apiKey string, ) *InputNotificationIntegrationJiraServiceManagementSetting`

NewInputNotificationIntegrationJiraServiceManagementSetting instantiates a new InputNotificationIntegrationJiraServiceManagementSetting object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInputNotificationIntegrationJiraServiceManagementSettingWithDefaults

`func NewInputNotificationIntegrationJiraServiceManagementSettingWithDefaults() *InputNotificationIntegrationJiraServiceManagementSetting`

NewInputNotificationIntegrationJiraServiceManagementSettingWithDefaults instantiates a new InputNotificationIntegrationJiraServiceManagementSetting object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *InputNotificationIntegrationJiraServiceManagementSetting) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *InputNotificationIntegrationJiraServiceManagementSetting) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *InputNotificationIntegrationJiraServiceManagementSetting) SetType(v string)`

SetType sets Type field to given value.


### GetApiKey

`func (o *InputNotificationIntegrationJiraServiceManagementSetting) GetApiKey() string`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *InputNotificationIntegrationJiraServiceManagementSetting) GetApiKeyOk() (*string, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *InputNotificationIntegrationJiraServiceManagementSetting) SetApiKey(v string)`

SetApiKey sets ApiKey field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


