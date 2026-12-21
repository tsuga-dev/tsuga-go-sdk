# OngoingSyntheticTestAlertSyntheticTest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | ID of the synthetic test. | 
**Name** | **string** | Name of the synthetic test. | 
**Tags** | Pointer to [**[]Tag**](Tag.md) | Key/value tags applied to the resource. Use them to organize resources and to satisfy tag policies. | [optional] 
**Owner** | **string** | ID of the team that owns the synthetic test. | 
**Type** | **string** | Kind of synthetic test: &#x60;api&#x60; for a test that sends HTTP requests. | 
**Alert** | [**OngoingSyntheticTestAlertSyntheticTestAlert**](OngoingSyntheticTestAlertSyntheticTestAlert.md) |  | 

## Methods

### NewOngoingSyntheticTestAlertSyntheticTest

`func NewOngoingSyntheticTestAlertSyntheticTest(id string, name string, owner string, type_ string, alert OngoingSyntheticTestAlertSyntheticTestAlert, ) *OngoingSyntheticTestAlertSyntheticTest`

NewOngoingSyntheticTestAlertSyntheticTest instantiates a new OngoingSyntheticTestAlertSyntheticTest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOngoingSyntheticTestAlertSyntheticTestWithDefaults

`func NewOngoingSyntheticTestAlertSyntheticTestWithDefaults() *OngoingSyntheticTestAlertSyntheticTest`

NewOngoingSyntheticTestAlertSyntheticTestWithDefaults instantiates a new OngoingSyntheticTestAlertSyntheticTest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *OngoingSyntheticTestAlertSyntheticTest) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *OngoingSyntheticTestAlertSyntheticTest) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *OngoingSyntheticTestAlertSyntheticTest) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *OngoingSyntheticTestAlertSyntheticTest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *OngoingSyntheticTestAlertSyntheticTest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *OngoingSyntheticTestAlertSyntheticTest) SetName(v string)`

SetName sets Name field to given value.


### GetTags

`func (o *OngoingSyntheticTestAlertSyntheticTest) GetTags() []Tag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *OngoingSyntheticTestAlertSyntheticTest) GetTagsOk() (*[]Tag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *OngoingSyntheticTestAlertSyntheticTest) SetTags(v []Tag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *OngoingSyntheticTestAlertSyntheticTest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetOwner

`func (o *OngoingSyntheticTestAlertSyntheticTest) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *OngoingSyntheticTestAlertSyntheticTest) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *OngoingSyntheticTestAlertSyntheticTest) SetOwner(v string)`

SetOwner sets Owner field to given value.


### GetType

`func (o *OngoingSyntheticTestAlertSyntheticTest) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *OngoingSyntheticTestAlertSyntheticTest) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *OngoingSyntheticTestAlertSyntheticTest) SetType(v string)`

SetType sets Type field to given value.


### GetAlert

`func (o *OngoingSyntheticTestAlertSyntheticTest) GetAlert() OngoingSyntheticTestAlertSyntheticTestAlert`

GetAlert returns the Alert field if non-nil, zero value otherwise.

### GetAlertOk

`func (o *OngoingSyntheticTestAlertSyntheticTest) GetAlertOk() (*OngoingSyntheticTestAlertSyntheticTestAlert, bool)`

GetAlertOk returns a tuple with the Alert field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlert

`func (o *OngoingSyntheticTestAlertSyntheticTest) SetAlert(v OngoingSyntheticTestAlertSyntheticTestAlert)`

SetAlert sets Alert field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


