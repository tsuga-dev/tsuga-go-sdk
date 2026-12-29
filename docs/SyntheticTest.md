# SyntheticTest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | ID of the synthetic test. | 
**Name** | **string** | Name of the synthetic test. | 
**Tags** | Pointer to [**[]Tag**](Tag.md) | Key/value tags applied to the resource. Use them to organize resources and to satisfy tag policies. | [optional] 
**Owner** | **string** | ID of the team that owns the synthetic test. | 
**Type** | **string** | Kind of synthetic test: &#x60;api&#x60; for a test that sends HTTP requests. | 
**Steps** | [**[]SyntheticTestStepsInner**](SyntheticTestStepsInner.md) | Requests the test sends, in order, at each run. | 
**Locations** | **[]string** | Tsuga locations the test runs from, each on its own, as &#x60;aws:&lt;region&gt;&#x60;. | 
**Scheduling** | [**UpdateSyntheticTestRequestScheduling**](UpdateSyntheticTestRequestScheduling.md) |  | 
**Retry** | [**SyntheticTestRetry**](SyntheticTestRetry.md) |  | 
**Alert** | [**SyntheticTestAlert**](SyntheticTestAlert.md) |  | 
**MonitorStatus** | Pointer to **string** | Latest alert state of the test: &#x60;ok&#x60;, &#x60;alert&#x60; while enough locations fail, or &#x60;no-data&#x60; when it did not run. Absent until the test&#39;s first evaluation. | [optional] 
**CreatedAt** | **string** | When the test was created, in ISO 8601. | 
**UpdatedAt** | **string** | When the test was last updated, in ISO 8601. | 

## Methods

### NewSyntheticTest

`func NewSyntheticTest(id string, name string, owner string, type_ string, steps []SyntheticTestStepsInner, locations []string, scheduling UpdateSyntheticTestRequestScheduling, retry SyntheticTestRetry, alert SyntheticTestAlert, createdAt string, updatedAt string, ) *SyntheticTest`

NewSyntheticTest instantiates a new SyntheticTest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSyntheticTestWithDefaults

`func NewSyntheticTestWithDefaults() *SyntheticTest`

NewSyntheticTestWithDefaults instantiates a new SyntheticTest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *SyntheticTest) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SyntheticTest) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SyntheticTest) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *SyntheticTest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SyntheticTest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SyntheticTest) SetName(v string)`

SetName sets Name field to given value.


### GetTags

`func (o *SyntheticTest) GetTags() []Tag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *SyntheticTest) GetTagsOk() (*[]Tag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *SyntheticTest) SetTags(v []Tag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *SyntheticTest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetOwner

`func (o *SyntheticTest) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *SyntheticTest) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *SyntheticTest) SetOwner(v string)`

SetOwner sets Owner field to given value.


### GetType

`func (o *SyntheticTest) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SyntheticTest) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SyntheticTest) SetType(v string)`

SetType sets Type field to given value.


### GetSteps

`func (o *SyntheticTest) GetSteps() []SyntheticTestStepsInner`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *SyntheticTest) GetStepsOk() (*[]SyntheticTestStepsInner, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *SyntheticTest) SetSteps(v []SyntheticTestStepsInner)`

SetSteps sets Steps field to given value.


### GetLocations

`func (o *SyntheticTest) GetLocations() []string`

GetLocations returns the Locations field if non-nil, zero value otherwise.

### GetLocationsOk

`func (o *SyntheticTest) GetLocationsOk() (*[]string, bool)`

GetLocationsOk returns a tuple with the Locations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocations

`func (o *SyntheticTest) SetLocations(v []string)`

SetLocations sets Locations field to given value.


### GetScheduling

`func (o *SyntheticTest) GetScheduling() UpdateSyntheticTestRequestScheduling`

GetScheduling returns the Scheduling field if non-nil, zero value otherwise.

### GetSchedulingOk

`func (o *SyntheticTest) GetSchedulingOk() (*UpdateSyntheticTestRequestScheduling, bool)`

GetSchedulingOk returns a tuple with the Scheduling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduling

`func (o *SyntheticTest) SetScheduling(v UpdateSyntheticTestRequestScheduling)`

SetScheduling sets Scheduling field to given value.


### GetRetry

`func (o *SyntheticTest) GetRetry() SyntheticTestRetry`

GetRetry returns the Retry field if non-nil, zero value otherwise.

### GetRetryOk

`func (o *SyntheticTest) GetRetryOk() (*SyntheticTestRetry, bool)`

GetRetryOk returns a tuple with the Retry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetry

`func (o *SyntheticTest) SetRetry(v SyntheticTestRetry)`

SetRetry sets Retry field to given value.


### GetAlert

`func (o *SyntheticTest) GetAlert() SyntheticTestAlert`

GetAlert returns the Alert field if non-nil, zero value otherwise.

### GetAlertOk

`func (o *SyntheticTest) GetAlertOk() (*SyntheticTestAlert, bool)`

GetAlertOk returns a tuple with the Alert field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlert

`func (o *SyntheticTest) SetAlert(v SyntheticTestAlert)`

SetAlert sets Alert field to given value.


### GetMonitorStatus

`func (o *SyntheticTest) GetMonitorStatus() string`

GetMonitorStatus returns the MonitorStatus field if non-nil, zero value otherwise.

### GetMonitorStatusOk

`func (o *SyntheticTest) GetMonitorStatusOk() (*string, bool)`

GetMonitorStatusOk returns a tuple with the MonitorStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonitorStatus

`func (o *SyntheticTest) SetMonitorStatus(v string)`

SetMonitorStatus sets MonitorStatus field to given value.

### HasMonitorStatus

`func (o *SyntheticTest) HasMonitorStatus() bool`

HasMonitorStatus returns a boolean if a field has been set.

### GetCreatedAt

`func (o *SyntheticTest) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *SyntheticTest) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *SyntheticTest) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *SyntheticTest) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *SyntheticTest) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *SyntheticTest) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


