# UpdateSyntheticTestRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name of the synthetic test. | 
**Tags** | [**[]InputTag**](InputTag.md) | Key/value tags to apply to the resource. Tag policies may require specific keys or values. | 
**Owner** | **string** | ID of the team that owns the synthetic test. | 
**Type** | **string** | Kind of synthetic test: &#x60;api&#x60; for a test that sends HTTP requests. | 
**Steps** | [**[]UpdateSyntheticTestRequestStepsInner**](UpdateSyntheticTestRequestStepsInner.md) | Requests the test sends, in order, at each run. | 
**Variables** | [**[]UpdateSyntheticTestRequestVariablesInner**](UpdateSyntheticTestRequestVariablesInner.md) | Variables of the test: &#x60;local&#x60; ones hold their value, &#x60;global&#x60; ones stand for a synthetic variable of the test team. | 
**Locations** | **[]string** | Tsuga locations the test runs from, each on its own, as &#x60;aws:&lt;region&gt;&#x60;. | 
**Scheduling** | [**UpdateSyntheticTestRequestScheduling**](UpdateSyntheticTestRequestScheduling.md) |  | 
**Retry** | [**UpdateSyntheticTestRequestRetry**](UpdateSyntheticTestRequestRetry.md) |  | 
**Alert** | [**UpdateSyntheticTestRequestAlert**](UpdateSyntheticTestRequestAlert.md) |  | 

## Methods

### NewUpdateSyntheticTestRequest

`func NewUpdateSyntheticTestRequest(name string, tags []InputTag, owner string, type_ string, steps []UpdateSyntheticTestRequestStepsInner, variables []UpdateSyntheticTestRequestVariablesInner, locations []string, scheduling UpdateSyntheticTestRequestScheduling, retry UpdateSyntheticTestRequestRetry, alert UpdateSyntheticTestRequestAlert, ) *UpdateSyntheticTestRequest`

NewUpdateSyntheticTestRequest instantiates a new UpdateSyntheticTestRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateSyntheticTestRequestWithDefaults

`func NewUpdateSyntheticTestRequestWithDefaults() *UpdateSyntheticTestRequest`

NewUpdateSyntheticTestRequestWithDefaults instantiates a new UpdateSyntheticTestRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *UpdateSyntheticTestRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateSyntheticTestRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateSyntheticTestRequest) SetName(v string)`

SetName sets Name field to given value.


### GetTags

`func (o *UpdateSyntheticTestRequest) GetTags() []InputTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *UpdateSyntheticTestRequest) GetTagsOk() (*[]InputTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *UpdateSyntheticTestRequest) SetTags(v []InputTag)`

SetTags sets Tags field to given value.


### GetOwner

`func (o *UpdateSyntheticTestRequest) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *UpdateSyntheticTestRequest) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *UpdateSyntheticTestRequest) SetOwner(v string)`

SetOwner sets Owner field to given value.


### GetType

`func (o *UpdateSyntheticTestRequest) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *UpdateSyntheticTestRequest) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *UpdateSyntheticTestRequest) SetType(v string)`

SetType sets Type field to given value.


### GetSteps

`func (o *UpdateSyntheticTestRequest) GetSteps() []UpdateSyntheticTestRequestStepsInner`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *UpdateSyntheticTestRequest) GetStepsOk() (*[]UpdateSyntheticTestRequestStepsInner, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *UpdateSyntheticTestRequest) SetSteps(v []UpdateSyntheticTestRequestStepsInner)`

SetSteps sets Steps field to given value.


### GetVariables

`func (o *UpdateSyntheticTestRequest) GetVariables() []UpdateSyntheticTestRequestVariablesInner`

GetVariables returns the Variables field if non-nil, zero value otherwise.

### GetVariablesOk

`func (o *UpdateSyntheticTestRequest) GetVariablesOk() (*[]UpdateSyntheticTestRequestVariablesInner, bool)`

GetVariablesOk returns a tuple with the Variables field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariables

`func (o *UpdateSyntheticTestRequest) SetVariables(v []UpdateSyntheticTestRequestVariablesInner)`

SetVariables sets Variables field to given value.


### GetLocations

`func (o *UpdateSyntheticTestRequest) GetLocations() []string`

GetLocations returns the Locations field if non-nil, zero value otherwise.

### GetLocationsOk

`func (o *UpdateSyntheticTestRequest) GetLocationsOk() (*[]string, bool)`

GetLocationsOk returns a tuple with the Locations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocations

`func (o *UpdateSyntheticTestRequest) SetLocations(v []string)`

SetLocations sets Locations field to given value.


### GetScheduling

`func (o *UpdateSyntheticTestRequest) GetScheduling() UpdateSyntheticTestRequestScheduling`

GetScheduling returns the Scheduling field if non-nil, zero value otherwise.

### GetSchedulingOk

`func (o *UpdateSyntheticTestRequest) GetSchedulingOk() (*UpdateSyntheticTestRequestScheduling, bool)`

GetSchedulingOk returns a tuple with the Scheduling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduling

`func (o *UpdateSyntheticTestRequest) SetScheduling(v UpdateSyntheticTestRequestScheduling)`

SetScheduling sets Scheduling field to given value.


### GetRetry

`func (o *UpdateSyntheticTestRequest) GetRetry() UpdateSyntheticTestRequestRetry`

GetRetry returns the Retry field if non-nil, zero value otherwise.

### GetRetryOk

`func (o *UpdateSyntheticTestRequest) GetRetryOk() (*UpdateSyntheticTestRequestRetry, bool)`

GetRetryOk returns a tuple with the Retry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetry

`func (o *UpdateSyntheticTestRequest) SetRetry(v UpdateSyntheticTestRequestRetry)`

SetRetry sets Retry field to given value.


### GetAlert

`func (o *UpdateSyntheticTestRequest) GetAlert() UpdateSyntheticTestRequestAlert`

GetAlert returns the Alert field if non-nil, zero value otherwise.

### GetAlertOk

`func (o *UpdateSyntheticTestRequest) GetAlertOk() (*UpdateSyntheticTestRequestAlert, bool)`

GetAlertOk returns a tuple with the Alert field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlert

`func (o *UpdateSyntheticTestRequest) SetAlert(v UpdateSyntheticTestRequestAlert)`

SetAlert sets Alert field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


