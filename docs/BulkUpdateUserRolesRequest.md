# BulkUpdateUserRolesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Selection** | [**InputUsersSelectionIds**](InputUsersSelectionIds.md) | Users whose organization role changes, discriminated on &#x60;type&#x60;. | 
**Role** | [**InviteUsersRequestInnerUserRole**](InviteUsersRequestInnerUserRole.md) |  | 

## Methods

### NewBulkUpdateUserRolesRequest

`func NewBulkUpdateUserRolesRequest(selection InputUsersSelectionIds, role InviteUsersRequestInnerUserRole, ) *BulkUpdateUserRolesRequest`

NewBulkUpdateUserRolesRequest instantiates a new BulkUpdateUserRolesRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBulkUpdateUserRolesRequestWithDefaults

`func NewBulkUpdateUserRolesRequestWithDefaults() *BulkUpdateUserRolesRequest`

NewBulkUpdateUserRolesRequestWithDefaults instantiates a new BulkUpdateUserRolesRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSelection

`func (o *BulkUpdateUserRolesRequest) GetSelection() InputUsersSelectionIds`

GetSelection returns the Selection field if non-nil, zero value otherwise.

### GetSelectionOk

`func (o *BulkUpdateUserRolesRequest) GetSelectionOk() (*InputUsersSelectionIds, bool)`

GetSelectionOk returns a tuple with the Selection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelection

`func (o *BulkUpdateUserRolesRequest) SetSelection(v InputUsersSelectionIds)`

SetSelection sets Selection field to given value.


### GetRole

`func (o *BulkUpdateUserRolesRequest) GetRole() InviteUsersRequestInnerUserRole`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *BulkUpdateUserRolesRequest) GetRoleOk() (*InviteUsersRequestInnerUserRole, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *BulkUpdateUserRolesRequest) SetRole(v InviteUsersRequestInnerUserRole)`

SetRole sets Role field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


