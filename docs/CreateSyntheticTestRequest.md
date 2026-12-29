# CreateSyntheticTestRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name of the synthetic test. | 
**Tags** | Pointer to [**[]InputTag**](InputTag.md) | Key/value tags to apply to the resource. Tag policies may require specific keys or values. | [optional] 
**Owner** | **string** | ID of the team that owns the synthetic test. | 
**Type** | **string** | Kind of synthetic test: &#x60;api&#x60; for a test that sends HTTP requests. | 
**Steps** | [**[]UpdateSyntheticTestRequestStepsInner**](UpdateSyntheticTestRequestStepsInner.md) | Requests the test sends, in order, at each run. | 
**Variables** | [**[]UpdateSyntheticTestRequestVariablesInner**](UpdateSyntheticTestRequestVariablesInner.md) | Variables of the test: &#x60;local&#x60; ones hold their value, &#x60;global&#x60; ones stand for a synthetic variable of the test team. | 
**Locations** | **[]string** | Tsuga locations the test runs from, each on its own, as &#x60;aws:&lt;region&gt;&#x60;. | 
**Scheduling** | [**UpdateSyntheticTestRequestScheduling**](UpdateSyntheticTestRequestScheduling.md) |  | 
**Retry** | [**UpdateSyntheticTestRequestRetry**](UpdateSyntheticTestRequestRetry.md) |  | 
**Alert** | [**UpdateSyntheticTestRequestAlert**](UpdateSyntheticTestRequestAlert.md) |  | 

## Methods

### NewCreateSyntheticTestRequest

`func NewCreateSyntheticTestRequest(name string, owner string, type_ string, steps []UpdateSyntheticTestRequestStepsInner, variables []UpdateSyntheticTestRequestVariablesInner, locations []string, scheduling UpdateSyntheticTestRequestScheduling, retry UpdateSyntheticTestRequestRetry, alert UpdateSyntheticTestRequestAlert, ) *CreateSyntheticTestRequest`

NewCreateSyntheticTestRequest instantiates a new CreateSyntheticTestRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateSyntheticTestRequestWithDefaults

`func NewCreateSyntheticTestRequestWithDefaults() *CreateSyntheticTestRequest`

NewCreateSyntheticTestRequestWithDefaults instantiates a new CreateSyntheticTestRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateSyntheticTestRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateSyntheticTestRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateSyntheticTestRequest) SetName(v string)`

SetName sets Name field to given value.


### GetTags

`func (o *CreateSyntheticTestRequest) GetTags() []InputTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *CreateSyntheticTestRequest) GetTagsOk() (*[]InputTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *CreateSyntheticTestRequest) SetTags(v []InputTag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *CreateSyntheticTestRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetOwner

`func (o *CreateSyntheticTestRequest) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *CreateSyntheticTestRequest) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *CreateSyntheticTestRequest) SetOwner(v string)`

SetOwner sets Owner field to given value.


### GetType

`func (o *CreateSyntheticTestRequest) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CreateSyntheticTestRequest) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CreateSyntheticTestRequest) SetType(v string)`

SetType sets Type field to given value.


### GetSteps

`func (o *CreateSyntheticTestRequest) GetSteps() []UpdateSyntheticTestRequestStepsInner`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *CreateSyntheticTestRequest) GetStepsOk() (*[]UpdateSyntheticTestRequestStepsInner, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *CreateSyntheticTestRequest) SetSteps(v []UpdateSyntheticTestRequestStepsInner)`

SetSteps sets Steps field to given value.


### GetVariables

`func (o *CreateSyntheticTestRequest) GetVariables() []UpdateSyntheticTestRequestVariablesInner`

GetVariables returns the Variables field if non-nil, zero value otherwise.

### GetVariablesOk

`func (o *CreateSyntheticTestRequest) GetVariablesOk() (*[]UpdateSyntheticTestRequestVariablesInner, bool)`

GetVariablesOk returns a tuple with the Variables field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariables

`func (o *CreateSyntheticTestRequest) SetVariables(v []UpdateSyntheticTestRequestVariablesInner)`

SetVariables sets Variables field to given value.


### GetLocations

`func (o *CreateSyntheticTestRequest) GetLocations() []string`

GetLocations returns the Locations field if non-nil, zero value otherwise.

### GetLocationsOk

`func (o *CreateSyntheticTestRequest) GetLocationsOk() (*[]string, bool)`

GetLocationsOk returns a tuple with the Locations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocations

`func (o *CreateSyntheticTestRequest) SetLocations(v []string)`

SetLocations sets Locations field to given value.


### GetScheduling

`func (o *CreateSyntheticTestRequest) GetScheduling() UpdateSyntheticTestRequestScheduling`

GetScheduling returns the Scheduling field if non-nil, zero value otherwise.

### GetSchedulingOk

`func (o *CreateSyntheticTestRequest) GetSchedulingOk() (*UpdateSyntheticTestRequestScheduling, bool)`

GetSchedulingOk returns a tuple with the Scheduling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduling

`func (o *CreateSyntheticTestRequest) SetScheduling(v UpdateSyntheticTestRequestScheduling)`

SetScheduling sets Scheduling field to given value.


### GetRetry

`func (o *CreateSyntheticTestRequest) GetRetry() UpdateSyntheticTestRequestRetry`

GetRetry returns the Retry field if non-nil, zero value otherwise.

### GetRetryOk

`func (o *CreateSyntheticTestRequest) GetRetryOk() (*UpdateSyntheticTestRequestRetry, bool)`

GetRetryOk returns a tuple with the Retry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetry

`func (o *CreateSyntheticTestRequest) SetRetry(v UpdateSyntheticTestRequestRetry)`

SetRetry sets Retry field to given value.


### GetAlert

`func (o *CreateSyntheticTestRequest) GetAlert() UpdateSyntheticTestRequestAlert`

GetAlert returns the Alert field if non-nil, zero value otherwise.

### GetAlertOk

`func (o *CreateSyntheticTestRequest) GetAlertOk() (*UpdateSyntheticTestRequestAlert, bool)`

GetAlertOk returns a tuple with the Alert field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlert

`func (o *CreateSyntheticTestRequest) SetAlert(v UpdateSyntheticTestRequestAlert)`

SetAlert sets Alert field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


