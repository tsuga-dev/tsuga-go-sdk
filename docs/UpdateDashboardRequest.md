# UpdateDashboardRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Display name of the dashboard. | [optional] 
**Owner** | Pointer to **string** | ID of the team that owns the dashboard. Required and used for dashboard access control. | [optional] 
**Graphs** | Pointer to [**[]InputGraph**](InputGraph.md) | Ordered widgets that compose the dashboard | [optional] 
**Filters** | Pointer to [**[]UpdateDashboardRequestFiltersInner**](UpdateDashboardRequestFiltersInner.md) | Dashboard-wide filters applied to every widget on the dashboard. | [optional] 
**Tabs** | Pointer to [**[]UpdateDashboardRequestTabsInner**](UpdateDashboardRequestTabsInner.md) | Ordered tabs splitting the dashboard widgets into separate pages. When omitted or empty, the dashboard shows all its widgets on a single page. Omit on update to keep the current tabs, or pass an empty array to remove them. | [optional] 
**Tags** | Pointer to [**[]InputTag**](InputTag.md) | Key/value tags to apply to the resource. Tag policies may require specific keys or values. | [optional] 
**TimePreset** | Pointer to **string** | Relative time preset used when opening the dashboard. Optional; create defaults to &#x60;past-30-minutes&#x60; when omitted, and update omission preserves the current value. | [optional] 
**ClusterIds** | Pointer to **[]string** | IDs of the clusters to query, without duplicates. Mutually exclusive with &#x60;clusterId&#x60;. Omit both to use the default cluster. | [optional] 
**FolderId** | Pointer to **NullableString** | Folder filter for dashboard query results. Optional; pass a folder ID to return dashboards in that folder, or null to return only dashboards that are not in any folder. | [optional] 

## Methods

### NewUpdateDashboardRequest

`func NewUpdateDashboardRequest() *UpdateDashboardRequest`

NewUpdateDashboardRequest instantiates a new UpdateDashboardRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateDashboardRequestWithDefaults

`func NewUpdateDashboardRequestWithDefaults() *UpdateDashboardRequest`

NewUpdateDashboardRequestWithDefaults instantiates a new UpdateDashboardRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *UpdateDashboardRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateDashboardRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateDashboardRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *UpdateDashboardRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetOwner

`func (o *UpdateDashboardRequest) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *UpdateDashboardRequest) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *UpdateDashboardRequest) SetOwner(v string)`

SetOwner sets Owner field to given value.

### HasOwner

`func (o *UpdateDashboardRequest) HasOwner() bool`

HasOwner returns a boolean if a field has been set.

### GetGraphs

`func (o *UpdateDashboardRequest) GetGraphs() []InputGraph`

GetGraphs returns the Graphs field if non-nil, zero value otherwise.

### GetGraphsOk

`func (o *UpdateDashboardRequest) GetGraphsOk() (*[]InputGraph, bool)`

GetGraphsOk returns a tuple with the Graphs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGraphs

`func (o *UpdateDashboardRequest) SetGraphs(v []InputGraph)`

SetGraphs sets Graphs field to given value.

### HasGraphs

`func (o *UpdateDashboardRequest) HasGraphs() bool`

HasGraphs returns a boolean if a field has been set.

### GetFilters

`func (o *UpdateDashboardRequest) GetFilters() []UpdateDashboardRequestFiltersInner`

GetFilters returns the Filters field if non-nil, zero value otherwise.

### GetFiltersOk

`func (o *UpdateDashboardRequest) GetFiltersOk() (*[]UpdateDashboardRequestFiltersInner, bool)`

GetFiltersOk returns a tuple with the Filters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilters

`func (o *UpdateDashboardRequest) SetFilters(v []UpdateDashboardRequestFiltersInner)`

SetFilters sets Filters field to given value.

### HasFilters

`func (o *UpdateDashboardRequest) HasFilters() bool`

HasFilters returns a boolean if a field has been set.

### GetTabs

`func (o *UpdateDashboardRequest) GetTabs() []UpdateDashboardRequestTabsInner`

GetTabs returns the Tabs field if non-nil, zero value otherwise.

### GetTabsOk

`func (o *UpdateDashboardRequest) GetTabsOk() (*[]UpdateDashboardRequestTabsInner, bool)`

GetTabsOk returns a tuple with the Tabs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTabs

`func (o *UpdateDashboardRequest) SetTabs(v []UpdateDashboardRequestTabsInner)`

SetTabs sets Tabs field to given value.

### HasTabs

`func (o *UpdateDashboardRequest) HasTabs() bool`

HasTabs returns a boolean if a field has been set.

### GetTags

`func (o *UpdateDashboardRequest) GetTags() []InputTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *UpdateDashboardRequest) GetTagsOk() (*[]InputTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *UpdateDashboardRequest) SetTags(v []InputTag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *UpdateDashboardRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetTimePreset

`func (o *UpdateDashboardRequest) GetTimePreset() string`

GetTimePreset returns the TimePreset field if non-nil, zero value otherwise.

### GetTimePresetOk

`func (o *UpdateDashboardRequest) GetTimePresetOk() (*string, bool)`

GetTimePresetOk returns a tuple with the TimePreset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimePreset

`func (o *UpdateDashboardRequest) SetTimePreset(v string)`

SetTimePreset sets TimePreset field to given value.

### HasTimePreset

`func (o *UpdateDashboardRequest) HasTimePreset() bool`

HasTimePreset returns a boolean if a field has been set.

### GetClusterIds

`func (o *UpdateDashboardRequest) GetClusterIds() []*string`

GetClusterIds returns the ClusterIds field if non-nil, zero value otherwise.

### GetClusterIdsOk

`func (o *UpdateDashboardRequest) GetClusterIdsOk() (*[]*string, bool)`

GetClusterIdsOk returns a tuple with the ClusterIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterIds

`func (o *UpdateDashboardRequest) SetClusterIds(v []*string)`

SetClusterIds sets ClusterIds field to given value.

### HasClusterIds

`func (o *UpdateDashboardRequest) HasClusterIds() bool`

HasClusterIds returns a boolean if a field has been set.

### SetClusterIdsNil

`func (o *UpdateDashboardRequest) SetClusterIdsNil(b bool)`

 SetClusterIdsNil sets the value for ClusterIds to be an explicit nil

### UnsetClusterIds
`func (o *UpdateDashboardRequest) UnsetClusterIds()`

UnsetClusterIds ensures that no value is present for ClusterIds, not even an explicit nil
### GetFolderId

`func (o *UpdateDashboardRequest) GetFolderId() string`

GetFolderId returns the FolderId field if non-nil, zero value otherwise.

### GetFolderIdOk

`func (o *UpdateDashboardRequest) GetFolderIdOk() (*string, bool)`

GetFolderIdOk returns a tuple with the FolderId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFolderId

`func (o *UpdateDashboardRequest) SetFolderId(v string)`

SetFolderId sets FolderId field to given value.

### HasFolderId

`func (o *UpdateDashboardRequest) HasFolderId() bool`

HasFolderId returns a boolean if a field has been set.

### SetFolderIdNil

`func (o *UpdateDashboardRequest) SetFolderIdNil(b bool)`

 SetFolderIdNil sets the value for FolderId to be an explicit nil

### UnsetFolderId
`func (o *UpdateDashboardRequest) UnsetFolderId()`

UnsetFolderId ensures that no value is present for FolderId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


