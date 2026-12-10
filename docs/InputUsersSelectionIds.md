# InputUsersSelectionIds

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Selects the users listed in &#x60;ids&#x60;. | 
**Ids** | **[]string** | Users to select. The request changes no role when one of them does not exist. | 

## Methods

### NewInputUsersSelectionIds

`func NewInputUsersSelectionIds(type_ string, ids []string, ) *InputUsersSelectionIds`

NewInputUsersSelectionIds instantiates a new InputUsersSelectionIds object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInputUsersSelectionIdsWithDefaults

`func NewInputUsersSelectionIdsWithDefaults() *InputUsersSelectionIds`

NewInputUsersSelectionIdsWithDefaults instantiates a new InputUsersSelectionIds object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *InputUsersSelectionIds) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *InputUsersSelectionIds) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *InputUsersSelectionIds) SetType(v string)`

SetType sets Type field to given value.


### GetIds

`func (o *InputUsersSelectionIds) GetIds() []string`

GetIds returns the Ids field if non-nil, zero value otherwise.

### GetIdsOk

`func (o *InputUsersSelectionIds) GetIdsOk() (*[]string, bool)`

GetIdsOk returns a tuple with the Ids field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIds

`func (o *InputUsersSelectionIds) SetIds(v []string)`

SetIds sets Ids field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


