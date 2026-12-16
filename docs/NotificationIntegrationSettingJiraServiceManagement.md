# NotificationIntegrationSettingJiraServiceManagement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Jira Service Management integration, which creates and closes alerts through an API integration. | 
**ApiKeyLastChars** | **string** | Redacted API key: only its last 4 characters, masked as &#x60;****1234&#x60;. | 

## Methods

### NewNotificationIntegrationSettingJiraServiceManagement

`func NewNotificationIntegrationSettingJiraServiceManagement(type_ string, apiKeyLastChars string, ) *NotificationIntegrationSettingJiraServiceManagement`

NewNotificationIntegrationSettingJiraServiceManagement instantiates a new NotificationIntegrationSettingJiraServiceManagement object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationIntegrationSettingJiraServiceManagementWithDefaults

`func NewNotificationIntegrationSettingJiraServiceManagementWithDefaults() *NotificationIntegrationSettingJiraServiceManagement`

NewNotificationIntegrationSettingJiraServiceManagementWithDefaults instantiates a new NotificationIntegrationSettingJiraServiceManagement object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *NotificationIntegrationSettingJiraServiceManagement) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *NotificationIntegrationSettingJiraServiceManagement) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *NotificationIntegrationSettingJiraServiceManagement) SetType(v string)`

SetType sets Type field to given value.


### GetApiKeyLastChars

`func (o *NotificationIntegrationSettingJiraServiceManagement) GetApiKeyLastChars() string`

GetApiKeyLastChars returns the ApiKeyLastChars field if non-nil, zero value otherwise.

### GetApiKeyLastCharsOk

`func (o *NotificationIntegrationSettingJiraServiceManagement) GetApiKeyLastCharsOk() (*string, bool)`

GetApiKeyLastCharsOk returns a tuple with the ApiKeyLastChars field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKeyLastChars

`func (o *NotificationIntegrationSettingJiraServiceManagement) SetApiKeyLastChars(v string)`

SetApiKeyLastChars sets ApiKeyLastChars field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


