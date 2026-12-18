# QueryIssuesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClusterId** | Pointer to **string** | Telemetry cluster that stores the issues. Required when the organization has multiple clusters; omit only for single-cluster organizations. | [optional] 
**From** | **int64** | Start of the query window as a Unix timestamp in seconds | 
**To** | **int64** | End of the query window as a Unix timestamp in seconds | 
**Filters** | Pointer to [**QueryIssuesRequestFilters**](QueryIssuesRequestFilters.md) |  | [optional] 
**Sort** | Pointer to [**QueryIssuesRequestSort**](QueryIssuesRequestSort.md) |  | [optional] 
**Limit** | Pointer to **int32** | Maximum number of issues to return in this page. Omit to get 20. | [optional] [default to 20]
**Offset** | Pointer to **int32** | Zero-based index of the first matching item to return. Increase it with &#x60;limit&#x60; to request later pages. If &#x60;limit&#x60; is provided without &#x60;offset&#x60;, the offset defaults to 0. | [optional] 

## Methods

### NewQueryIssuesRequest

`func NewQueryIssuesRequest(from int64, to int64, ) *QueryIssuesRequest`

NewQueryIssuesRequest instantiates a new QueryIssuesRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewQueryIssuesRequestWithDefaults

`func NewQueryIssuesRequestWithDefaults() *QueryIssuesRequest`

NewQueryIssuesRequestWithDefaults instantiates a new QueryIssuesRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClusterId

`func (o *QueryIssuesRequest) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *QueryIssuesRequest) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *QueryIssuesRequest) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.

### HasClusterId

`func (o *QueryIssuesRequest) HasClusterId() bool`

HasClusterId returns a boolean if a field has been set.

### GetFrom

`func (o *QueryIssuesRequest) GetFrom() int64`

GetFrom returns the From field if non-nil, zero value otherwise.

### GetFromOk

`func (o *QueryIssuesRequest) GetFromOk() (*int64, bool)`

GetFromOk returns a tuple with the From field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrom

`func (o *QueryIssuesRequest) SetFrom(v int64)`

SetFrom sets From field to given value.


### GetTo

`func (o *QueryIssuesRequest) GetTo() int64`

GetTo returns the To field if non-nil, zero value otherwise.

### GetToOk

`func (o *QueryIssuesRequest) GetToOk() (*int64, bool)`

GetToOk returns a tuple with the To field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTo

`func (o *QueryIssuesRequest) SetTo(v int64)`

SetTo sets To field to given value.


### GetFilters

`func (o *QueryIssuesRequest) GetFilters() QueryIssuesRequestFilters`

GetFilters returns the Filters field if non-nil, zero value otherwise.

### GetFiltersOk

`func (o *QueryIssuesRequest) GetFiltersOk() (*QueryIssuesRequestFilters, bool)`

GetFiltersOk returns a tuple with the Filters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilters

`func (o *QueryIssuesRequest) SetFilters(v QueryIssuesRequestFilters)`

SetFilters sets Filters field to given value.

### HasFilters

`func (o *QueryIssuesRequest) HasFilters() bool`

HasFilters returns a boolean if a field has been set.

### GetSort

`func (o *QueryIssuesRequest) GetSort() QueryIssuesRequestSort`

GetSort returns the Sort field if non-nil, zero value otherwise.

### GetSortOk

`func (o *QueryIssuesRequest) GetSortOk() (*QueryIssuesRequestSort, bool)`

GetSortOk returns a tuple with the Sort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSort

`func (o *QueryIssuesRequest) SetSort(v QueryIssuesRequestSort)`

SetSort sets Sort field to given value.

### HasSort

`func (o *QueryIssuesRequest) HasSort() bool`

HasSort returns a boolean if a field has been set.

### GetLimit

`func (o *QueryIssuesRequest) GetLimit() int32`

GetLimit returns the Limit field if non-nil, zero value otherwise.

### GetLimitOk

`func (o *QueryIssuesRequest) GetLimitOk() (*int32, bool)`

GetLimitOk returns a tuple with the Limit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimit

`func (o *QueryIssuesRequest) SetLimit(v int32)`

SetLimit sets Limit field to given value.

### HasLimit

`func (o *QueryIssuesRequest) HasLimit() bool`

HasLimit returns a boolean if a field has been set.

### GetOffset

`func (o *QueryIssuesRequest) GetOffset() int32`

GetOffset returns the Offset field if non-nil, zero value otherwise.

### GetOffsetOk

`func (o *QueryIssuesRequest) GetOffsetOk() (*int32, bool)`

GetOffsetOk returns a tuple with the Offset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffset

`func (o *QueryIssuesRequest) SetOffset(v int32)`

SetOffset sets Offset field to given value.

### HasOffset

`func (o *QueryIssuesRequest) HasOffset() bool`

HasOffset returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


