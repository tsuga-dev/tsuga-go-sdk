# FindLogContrastSetsRequestBaselineGroup

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Filter** | **string** | Tsuga query selecting the baseline logs. Terms are ANDed by whitespace, as in &#x60;context.service.name:checkout level:error&#x60;. | 
**TimeRange** | [**InputTimeRange**](InputTimeRange.md) |  | 

## Methods

### NewFindLogContrastSetsRequestBaselineGroup

`func NewFindLogContrastSetsRequestBaselineGroup(filter string, timeRange InputTimeRange, ) *FindLogContrastSetsRequestBaselineGroup`

NewFindLogContrastSetsRequestBaselineGroup instantiates a new FindLogContrastSetsRequestBaselineGroup object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFindLogContrastSetsRequestBaselineGroupWithDefaults

`func NewFindLogContrastSetsRequestBaselineGroupWithDefaults() *FindLogContrastSetsRequestBaselineGroup`

NewFindLogContrastSetsRequestBaselineGroupWithDefaults instantiates a new FindLogContrastSetsRequestBaselineGroup object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFilter

`func (o *FindLogContrastSetsRequestBaselineGroup) GetFilter() string`

GetFilter returns the Filter field if non-nil, zero value otherwise.

### GetFilterOk

`func (o *FindLogContrastSetsRequestBaselineGroup) GetFilterOk() (*string, bool)`

GetFilterOk returns a tuple with the Filter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilter

`func (o *FindLogContrastSetsRequestBaselineGroup) SetFilter(v string)`

SetFilter sets Filter field to given value.


### GetTimeRange

`func (o *FindLogContrastSetsRequestBaselineGroup) GetTimeRange() InputTimeRange`

GetTimeRange returns the TimeRange field if non-nil, zero value otherwise.

### GetTimeRangeOk

`func (o *FindLogContrastSetsRequestBaselineGroup) GetTimeRangeOk() (*InputTimeRange, bool)`

GetTimeRangeOk returns a tuple with the TimeRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeRange

`func (o *FindLogContrastSetsRequestBaselineGroup) SetTimeRange(v InputTimeRange)`

SetTimeRange sets TimeRange field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


