# BulkDeleteDashboardFoldersResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DeletedIds** | **[]string** | IDs of the folders deleted. | 
**NonEmptyIds** | **[]string** | IDs of the selected folders that still contain assets or child folders. | 

## Methods

### NewBulkDeleteDashboardFoldersResponseData

`func NewBulkDeleteDashboardFoldersResponseData(deletedIds []string, nonEmptyIds []string, ) *BulkDeleteDashboardFoldersResponseData`

NewBulkDeleteDashboardFoldersResponseData instantiates a new BulkDeleteDashboardFoldersResponseData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBulkDeleteDashboardFoldersResponseDataWithDefaults

`func NewBulkDeleteDashboardFoldersResponseDataWithDefaults() *BulkDeleteDashboardFoldersResponseData`

NewBulkDeleteDashboardFoldersResponseDataWithDefaults instantiates a new BulkDeleteDashboardFoldersResponseData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDeletedIds

`func (o *BulkDeleteDashboardFoldersResponseData) GetDeletedIds() []string`

GetDeletedIds returns the DeletedIds field if non-nil, zero value otherwise.

### GetDeletedIdsOk

`func (o *BulkDeleteDashboardFoldersResponseData) GetDeletedIdsOk() (*[]string, bool)`

GetDeletedIdsOk returns a tuple with the DeletedIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeletedIds

`func (o *BulkDeleteDashboardFoldersResponseData) SetDeletedIds(v []string)`

SetDeletedIds sets DeletedIds field to given value.


### GetNonEmptyIds

`func (o *BulkDeleteDashboardFoldersResponseData) GetNonEmptyIds() []string`

GetNonEmptyIds returns the NonEmptyIds field if non-nil, zero value otherwise.

### GetNonEmptyIdsOk

`func (o *BulkDeleteDashboardFoldersResponseData) GetNonEmptyIdsOk() (*[]string, bool)`

GetNonEmptyIdsOk returns a tuple with the NonEmptyIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNonEmptyIds

`func (o *BulkDeleteDashboardFoldersResponseData) SetNonEmptyIds(v []string)`

SetNonEmptyIds sets NonEmptyIds field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


