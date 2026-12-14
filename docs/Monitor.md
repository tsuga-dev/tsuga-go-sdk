# Monitor

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Tsuga-generated monitor ID assigned when the monitor is created. | 
**Name** | **string** | Display name of the monitor and alert source. | 
**Owner** | **string** | Team ID that owns and manages the monitor. | 
**Message** | Pointer to **string** | Caller-supplied message included in notifications triggered by this monitor. Omitted when the monitor was created or last updated without one. | [optional] 
**Tags** | Pointer to [**[]Tag**](Tag.md) | Key/value tags applied to the resource. Use them to organize resources and to satisfy tag policies. | [optional] 
**Configuration** | [**MonitorConfiguration**](MonitorConfiguration.md) |  | 
**Priority** | **int32** | Monitor priority from 1 through 5, where 1 is highest priority. | 
**Permissions** | **string** | &#x60;all&#x60; allows the resource to query all permitted telemetry, &#x60;owning-team-and-public&#x60; limits it to the owning team plus public data, and &#x60;owning-team-only&#x60; limits it to the owning team. | 
**DashboardId** | Pointer to **string** | ID of the dashboard linked to this monitor for context when investigating alerts: the dashboard of its first dashboard link, except on a monitor that kept its dashboard with no room left for its link. Omitted when no dashboard is linked. | [optional] 
**FolderId** | Pointer to **string** | ID of the monitor folder containing this monitor. Omitted for unfiled monitors. | [optional] 
**PauseUntil** | Pointer to **string** | Timestamp until which the monitor is snoozed. Omitted when the monitor is not snoozed. | [optional] 
**ClusterIds** | **[]string** | Cluster IDs where the monitor is deployed. Empty means all eligible clusters. | 

## Methods

### NewMonitor

`func NewMonitor(id string, name string, owner string, configuration MonitorConfiguration, priority int32, permissions string, clusterIds []string, ) *Monitor`

NewMonitor instantiates a new Monitor object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMonitorWithDefaults

`func NewMonitorWithDefaults() *Monitor`

NewMonitorWithDefaults instantiates a new Monitor object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Monitor) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Monitor) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Monitor) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *Monitor) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *Monitor) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *Monitor) SetName(v string)`

SetName sets Name field to given value.


### GetOwner

`func (o *Monitor) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *Monitor) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *Monitor) SetOwner(v string)`

SetOwner sets Owner field to given value.


### GetMessage

`func (o *Monitor) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *Monitor) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *Monitor) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *Monitor) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetTags

`func (o *Monitor) GetTags() []Tag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *Monitor) GetTagsOk() (*[]Tag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *Monitor) SetTags(v []Tag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *Monitor) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetConfiguration

`func (o *Monitor) GetConfiguration() MonitorConfiguration`

GetConfiguration returns the Configuration field if non-nil, zero value otherwise.

### GetConfigurationOk

`func (o *Monitor) GetConfigurationOk() (*MonitorConfiguration, bool)`

GetConfigurationOk returns a tuple with the Configuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfiguration

`func (o *Monitor) SetConfiguration(v MonitorConfiguration)`

SetConfiguration sets Configuration field to given value.


### GetPriority

`func (o *Monitor) GetPriority() int32`

GetPriority returns the Priority field if non-nil, zero value otherwise.

### GetPriorityOk

`func (o *Monitor) GetPriorityOk() (*int32, bool)`

GetPriorityOk returns a tuple with the Priority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriority

`func (o *Monitor) SetPriority(v int32)`

SetPriority sets Priority field to given value.


### GetPermissions

`func (o *Monitor) GetPermissions() string`

GetPermissions returns the Permissions field if non-nil, zero value otherwise.

### GetPermissionsOk

`func (o *Monitor) GetPermissionsOk() (*string, bool)`

GetPermissionsOk returns a tuple with the Permissions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPermissions

`func (o *Monitor) SetPermissions(v string)`

SetPermissions sets Permissions field to given value.


### GetDashboardId

`func (o *Monitor) GetDashboardId() string`

GetDashboardId returns the DashboardId field if non-nil, zero value otherwise.

### GetDashboardIdOk

`func (o *Monitor) GetDashboardIdOk() (*string, bool)`

GetDashboardIdOk returns a tuple with the DashboardId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDashboardId

`func (o *Monitor) SetDashboardId(v string)`

SetDashboardId sets DashboardId field to given value.

### HasDashboardId

`func (o *Monitor) HasDashboardId() bool`

HasDashboardId returns a boolean if a field has been set.

### GetFolderId

`func (o *Monitor) GetFolderId() string`

GetFolderId returns the FolderId field if non-nil, zero value otherwise.

### GetFolderIdOk

`func (o *Monitor) GetFolderIdOk() (*string, bool)`

GetFolderIdOk returns a tuple with the FolderId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFolderId

`func (o *Monitor) SetFolderId(v string)`

SetFolderId sets FolderId field to given value.

### HasFolderId

`func (o *Monitor) HasFolderId() bool`

HasFolderId returns a boolean if a field has been set.

### GetPauseUntil

`func (o *Monitor) GetPauseUntil() string`

GetPauseUntil returns the PauseUntil field if non-nil, zero value otherwise.

### GetPauseUntilOk

`func (o *Monitor) GetPauseUntilOk() (*string, bool)`

GetPauseUntilOk returns a tuple with the PauseUntil field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPauseUntil

`func (o *Monitor) SetPauseUntil(v string)`

SetPauseUntil sets PauseUntil field to given value.

### HasPauseUntil

`func (o *Monitor) HasPauseUntil() bool`

HasPauseUntil returns a boolean if a field has been set.

### GetClusterIds

`func (o *Monitor) GetClusterIds() []string`

GetClusterIds returns the ClusterIds field if non-nil, zero value otherwise.

### GetClusterIdsOk

`func (o *Monitor) GetClusterIdsOk() (*[]string, bool)`

GetClusterIdsOk returns a tuple with the ClusterIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterIds

`func (o *Monitor) SetClusterIds(v []string)`

SetClusterIds sets ClusterIds field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


