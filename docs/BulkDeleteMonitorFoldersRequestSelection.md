# BulkDeleteMonitorFoldersRequestSelection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**Ids** | **[]string** | IDs of the folders to check for deletion. | 
**Name** | **string** | Select all folders the caller can delete with this exact, case-sensitive name. | 

## Methods

### NewBulkDeleteMonitorFoldersRequestSelection

`func NewBulkDeleteMonitorFoldersRequestSelection(type_ string, ids []string, name string, ) *BulkDeleteMonitorFoldersRequestSelection`

NewBulkDeleteMonitorFoldersRequestSelection instantiates a new BulkDeleteMonitorFoldersRequestSelection object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBulkDeleteMonitorFoldersRequestSelectionWithDefaults

`func NewBulkDeleteMonitorFoldersRequestSelectionWithDefaults() *BulkDeleteMonitorFoldersRequestSelection`

NewBulkDeleteMonitorFoldersRequestSelectionWithDefaults instantiates a new BulkDeleteMonitorFoldersRequestSelection object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *BulkDeleteMonitorFoldersRequestSelection) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *BulkDeleteMonitorFoldersRequestSelection) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *BulkDeleteMonitorFoldersRequestSelection) SetType(v string)`

SetType sets Type field to given value.


### GetIds

`func (o *BulkDeleteMonitorFoldersRequestSelection) GetIds() []string`

GetIds returns the Ids field if non-nil, zero value otherwise.

### GetIdsOk

`func (o *BulkDeleteMonitorFoldersRequestSelection) GetIdsOk() (*[]string, bool)`

GetIdsOk returns a tuple with the Ids field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIds

`func (o *BulkDeleteMonitorFoldersRequestSelection) SetIds(v []string)`

SetIds sets Ids field to given value.


### GetName

`func (o *BulkDeleteMonitorFoldersRequestSelection) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BulkDeleteMonitorFoldersRequestSelection) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BulkDeleteMonitorFoldersRequestSelection) SetName(v string)`

SetName sets Name field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


