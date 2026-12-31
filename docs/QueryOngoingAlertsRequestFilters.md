# QueryOngoingAlertsRequestFilters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Owners** | Pointer to [**QueryOngoingAlertsRequestFiltersOwners**](QueryOngoingAlertsRequestFiltersOwners.md) |  | [optional] 
**SearchQuery** | Pointer to [**QueryOngoingAlertsRequestFiltersSearchQuery**](QueryOngoingAlertsRequestFiltersSearchQuery.md) |  | [optional] 
**Priorities** | Pointer to [**QueryOngoingAlertsRequestFiltersPriorities**](QueryOngoingAlertsRequestFiltersPriorities.md) |  | [optional] 
**ClusterIds** | Pointer to [**QueryOngoingAlertsRequestFiltersClusterIds**](QueryOngoingAlertsRequestFiltersClusterIds.md) |  | [optional] 
**TriggeredBy** | Pointer to [**QueryOngoingAlertsRequestFiltersTriggeredBy**](QueryOngoingAlertsRequestFiltersTriggeredBy.md) |  | [optional] 
**Types** | Pointer to [**QueryOngoingAlertsRequestFiltersTypes**](QueryOngoingAlertsRequestFiltersTypes.md) |  | [optional] 
**Tags** | Pointer to [**QueryOngoingAlertsRequestFiltersTags**](QueryOngoingAlertsRequestFiltersTags.md) |  | [optional] 

## Methods

### NewQueryOngoingAlertsRequestFilters

`func NewQueryOngoingAlertsRequestFilters() *QueryOngoingAlertsRequestFilters`

NewQueryOngoingAlertsRequestFilters instantiates a new QueryOngoingAlertsRequestFilters object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewQueryOngoingAlertsRequestFiltersWithDefaults

`func NewQueryOngoingAlertsRequestFiltersWithDefaults() *QueryOngoingAlertsRequestFilters`

NewQueryOngoingAlertsRequestFiltersWithDefaults instantiates a new QueryOngoingAlertsRequestFilters object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOwners

`func (o *QueryOngoingAlertsRequestFilters) GetOwners() QueryOngoingAlertsRequestFiltersOwners`

GetOwners returns the Owners field if non-nil, zero value otherwise.

### GetOwnersOk

`func (o *QueryOngoingAlertsRequestFilters) GetOwnersOk() (*QueryOngoingAlertsRequestFiltersOwners, bool)`

GetOwnersOk returns a tuple with the Owners field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwners

`func (o *QueryOngoingAlertsRequestFilters) SetOwners(v QueryOngoingAlertsRequestFiltersOwners)`

SetOwners sets Owners field to given value.

### HasOwners

`func (o *QueryOngoingAlertsRequestFilters) HasOwners() bool`

HasOwners returns a boolean if a field has been set.

### GetSearchQuery

`func (o *QueryOngoingAlertsRequestFilters) GetSearchQuery() QueryOngoingAlertsRequestFiltersSearchQuery`

GetSearchQuery returns the SearchQuery field if non-nil, zero value otherwise.

### GetSearchQueryOk

`func (o *QueryOngoingAlertsRequestFilters) GetSearchQueryOk() (*QueryOngoingAlertsRequestFiltersSearchQuery, bool)`

GetSearchQueryOk returns a tuple with the SearchQuery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearchQuery

`func (o *QueryOngoingAlertsRequestFilters) SetSearchQuery(v QueryOngoingAlertsRequestFiltersSearchQuery)`

SetSearchQuery sets SearchQuery field to given value.

### HasSearchQuery

`func (o *QueryOngoingAlertsRequestFilters) HasSearchQuery() bool`

HasSearchQuery returns a boolean if a field has been set.

### GetPriorities

`func (o *QueryOngoingAlertsRequestFilters) GetPriorities() QueryOngoingAlertsRequestFiltersPriorities`

GetPriorities returns the Priorities field if non-nil, zero value otherwise.

### GetPrioritiesOk

`func (o *QueryOngoingAlertsRequestFilters) GetPrioritiesOk() (*QueryOngoingAlertsRequestFiltersPriorities, bool)`

GetPrioritiesOk returns a tuple with the Priorities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriorities

`func (o *QueryOngoingAlertsRequestFilters) SetPriorities(v QueryOngoingAlertsRequestFiltersPriorities)`

SetPriorities sets Priorities field to given value.

### HasPriorities

`func (o *QueryOngoingAlertsRequestFilters) HasPriorities() bool`

HasPriorities returns a boolean if a field has been set.

### GetClusterIds

`func (o *QueryOngoingAlertsRequestFilters) GetClusterIds() QueryOngoingAlertsRequestFiltersClusterIds`

GetClusterIds returns the ClusterIds field if non-nil, zero value otherwise.

### GetClusterIdsOk

`func (o *QueryOngoingAlertsRequestFilters) GetClusterIdsOk() (*QueryOngoingAlertsRequestFiltersClusterIds, bool)`

GetClusterIdsOk returns a tuple with the ClusterIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterIds

`func (o *QueryOngoingAlertsRequestFilters) SetClusterIds(v QueryOngoingAlertsRequestFiltersClusterIds)`

SetClusterIds sets ClusterIds field to given value.

### HasClusterIds

`func (o *QueryOngoingAlertsRequestFilters) HasClusterIds() bool`

HasClusterIds returns a boolean if a field has been set.

### GetTriggeredBy

`func (o *QueryOngoingAlertsRequestFilters) GetTriggeredBy() QueryOngoingAlertsRequestFiltersTriggeredBy`

GetTriggeredBy returns the TriggeredBy field if non-nil, zero value otherwise.

### GetTriggeredByOk

`func (o *QueryOngoingAlertsRequestFilters) GetTriggeredByOk() (*QueryOngoingAlertsRequestFiltersTriggeredBy, bool)`

GetTriggeredByOk returns a tuple with the TriggeredBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriggeredBy

`func (o *QueryOngoingAlertsRequestFilters) SetTriggeredBy(v QueryOngoingAlertsRequestFiltersTriggeredBy)`

SetTriggeredBy sets TriggeredBy field to given value.

### HasTriggeredBy

`func (o *QueryOngoingAlertsRequestFilters) HasTriggeredBy() bool`

HasTriggeredBy returns a boolean if a field has been set.

### GetTypes

`func (o *QueryOngoingAlertsRequestFilters) GetTypes() QueryOngoingAlertsRequestFiltersTypes`

GetTypes returns the Types field if non-nil, zero value otherwise.

### GetTypesOk

`func (o *QueryOngoingAlertsRequestFilters) GetTypesOk() (*QueryOngoingAlertsRequestFiltersTypes, bool)`

GetTypesOk returns a tuple with the Types field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTypes

`func (o *QueryOngoingAlertsRequestFilters) SetTypes(v QueryOngoingAlertsRequestFiltersTypes)`

SetTypes sets Types field to given value.

### HasTypes

`func (o *QueryOngoingAlertsRequestFilters) HasTypes() bool`

HasTypes returns a boolean if a field has been set.

### GetTags

`func (o *QueryOngoingAlertsRequestFilters) GetTags() QueryOngoingAlertsRequestFiltersTags`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *QueryOngoingAlertsRequestFilters) GetTagsOk() (*QueryOngoingAlertsRequestFiltersTags, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *QueryOngoingAlertsRequestFilters) SetTags(v QueryOngoingAlertsRequestFiltersTags)`

SetTags sets Tags field to given value.

### HasTags

`func (o *QueryOngoingAlertsRequestFilters) HasTags() bool`

HasTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


