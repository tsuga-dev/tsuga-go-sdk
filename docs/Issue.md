# Issue

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IssueId** | **string** | Identifier of the issue, unique within its cluster | 
**Team** | **string** | Team of the issue&#39;s exceptions: every exception of an issue has the same team | 
**Env** | **string** | Environment of the issue&#39;s exceptions | 
**Service** | **string** | Service of the issue&#39;s exceptions | 
**Title** | **string** | &#x60;&lt;type&gt;: &lt;message&gt;&#x60; of the issue&#39;s first exception | 
**GroupingInformation** | Pointer to [**IssueGroupingInformation**](IssueGroupingInformation.md) |  | [optional] 
**SampleExceptionMessage** | **string** | First stored example of the issue&#39;s exception messages, empty when there is none | 
**GenericExceptionMessage** | Pointer to [**[]TokenOutput**](TokenOutput.md) | Pattern generalizing the issue&#39;s exception messages, without the exception type. Absent when the issue has a single distinct message | [optional] 
**FirstSeenAt** | **float32** | Unix timestamp in milliseconds of the issue&#39;s first exception, whatever the requested period | 
**LastSeenAt** | **float32** | Unix timestamp in milliseconds of the issue&#39;s latest exception, whatever the requested period | 
**ExceptionCount** | **float32** | Exceptions of the issue in the period that the caller can read | 
**TimeDistribution** | Pointer to **[]float32** | Exception counts over consecutive intervals of the period: 10 on a list, 30 on a single issue. Covers the 20 most frequent fingerprints only, absent when it could not be computed | [optional] 
**Sources** | **[]string** | Telemetry that the issue&#39;s exceptions come from | 
**State** | **string** | &#x60;open&#x60; until a caller sets another state | 

## Methods

### NewIssue

`func NewIssue(issueId string, team string, env string, service string, title string, sampleExceptionMessage string, firstSeenAt float32, lastSeenAt float32, exceptionCount float32, sources []string, state string, ) *Issue`

NewIssue instantiates a new Issue object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIssueWithDefaults

`func NewIssueWithDefaults() *Issue`

NewIssueWithDefaults instantiates a new Issue object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIssueId

`func (o *Issue) GetIssueId() string`

GetIssueId returns the IssueId field if non-nil, zero value otherwise.

### GetIssueIdOk

`func (o *Issue) GetIssueIdOk() (*string, bool)`

GetIssueIdOk returns a tuple with the IssueId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssueId

`func (o *Issue) SetIssueId(v string)`

SetIssueId sets IssueId field to given value.


### GetTeam

`func (o *Issue) GetTeam() string`

GetTeam returns the Team field if non-nil, zero value otherwise.

### GetTeamOk

`func (o *Issue) GetTeamOk() (*string, bool)`

GetTeamOk returns a tuple with the Team field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeam

`func (o *Issue) SetTeam(v string)`

SetTeam sets Team field to given value.


### GetEnv

`func (o *Issue) GetEnv() string`

GetEnv returns the Env field if non-nil, zero value otherwise.

### GetEnvOk

`func (o *Issue) GetEnvOk() (*string, bool)`

GetEnvOk returns a tuple with the Env field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnv

`func (o *Issue) SetEnv(v string)`

SetEnv sets Env field to given value.


### GetService

`func (o *Issue) GetService() string`

GetService returns the Service field if non-nil, zero value otherwise.

### GetServiceOk

`func (o *Issue) GetServiceOk() (*string, bool)`

GetServiceOk returns a tuple with the Service field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetService

`func (o *Issue) SetService(v string)`

SetService sets Service field to given value.


### GetTitle

`func (o *Issue) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *Issue) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *Issue) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetGroupingInformation

`func (o *Issue) GetGroupingInformation() IssueGroupingInformation`

GetGroupingInformation returns the GroupingInformation field if non-nil, zero value otherwise.

### GetGroupingInformationOk

`func (o *Issue) GetGroupingInformationOk() (*IssueGroupingInformation, bool)`

GetGroupingInformationOk returns a tuple with the GroupingInformation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupingInformation

`func (o *Issue) SetGroupingInformation(v IssueGroupingInformation)`

SetGroupingInformation sets GroupingInformation field to given value.

### HasGroupingInformation

`func (o *Issue) HasGroupingInformation() bool`

HasGroupingInformation returns a boolean if a field has been set.

### GetSampleExceptionMessage

`func (o *Issue) GetSampleExceptionMessage() string`

GetSampleExceptionMessage returns the SampleExceptionMessage field if non-nil, zero value otherwise.

### GetSampleExceptionMessageOk

`func (o *Issue) GetSampleExceptionMessageOk() (*string, bool)`

GetSampleExceptionMessageOk returns a tuple with the SampleExceptionMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSampleExceptionMessage

`func (o *Issue) SetSampleExceptionMessage(v string)`

SetSampleExceptionMessage sets SampleExceptionMessage field to given value.


### GetGenericExceptionMessage

`func (o *Issue) GetGenericExceptionMessage() []TokenOutput`

GetGenericExceptionMessage returns the GenericExceptionMessage field if non-nil, zero value otherwise.

### GetGenericExceptionMessageOk

`func (o *Issue) GetGenericExceptionMessageOk() (*[]TokenOutput, bool)`

GetGenericExceptionMessageOk returns a tuple with the GenericExceptionMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGenericExceptionMessage

`func (o *Issue) SetGenericExceptionMessage(v []TokenOutput)`

SetGenericExceptionMessage sets GenericExceptionMessage field to given value.

### HasGenericExceptionMessage

`func (o *Issue) HasGenericExceptionMessage() bool`

HasGenericExceptionMessage returns a boolean if a field has been set.

### GetFirstSeenAt

`func (o *Issue) GetFirstSeenAt() float32`

GetFirstSeenAt returns the FirstSeenAt field if non-nil, zero value otherwise.

### GetFirstSeenAtOk

`func (o *Issue) GetFirstSeenAtOk() (*float32, bool)`

GetFirstSeenAtOk returns a tuple with the FirstSeenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstSeenAt

`func (o *Issue) SetFirstSeenAt(v float32)`

SetFirstSeenAt sets FirstSeenAt field to given value.


### GetLastSeenAt

`func (o *Issue) GetLastSeenAt() float32`

GetLastSeenAt returns the LastSeenAt field if non-nil, zero value otherwise.

### GetLastSeenAtOk

`func (o *Issue) GetLastSeenAtOk() (*float32, bool)`

GetLastSeenAtOk returns a tuple with the LastSeenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSeenAt

`func (o *Issue) SetLastSeenAt(v float32)`

SetLastSeenAt sets LastSeenAt field to given value.


### GetExceptionCount

`func (o *Issue) GetExceptionCount() float32`

GetExceptionCount returns the ExceptionCount field if non-nil, zero value otherwise.

### GetExceptionCountOk

`func (o *Issue) GetExceptionCountOk() (*float32, bool)`

GetExceptionCountOk returns a tuple with the ExceptionCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExceptionCount

`func (o *Issue) SetExceptionCount(v float32)`

SetExceptionCount sets ExceptionCount field to given value.


### GetTimeDistribution

`func (o *Issue) GetTimeDistribution() []float32`

GetTimeDistribution returns the TimeDistribution field if non-nil, zero value otherwise.

### GetTimeDistributionOk

`func (o *Issue) GetTimeDistributionOk() (*[]float32, bool)`

GetTimeDistributionOk returns a tuple with the TimeDistribution field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeDistribution

`func (o *Issue) SetTimeDistribution(v []float32)`

SetTimeDistribution sets TimeDistribution field to given value.

### HasTimeDistribution

`func (o *Issue) HasTimeDistribution() bool`

HasTimeDistribution returns a boolean if a field has been set.

### GetSources

`func (o *Issue) GetSources() []string`

GetSources returns the Sources field if non-nil, zero value otherwise.

### GetSourcesOk

`func (o *Issue) GetSourcesOk() (*[]string, bool)`

GetSourcesOk returns a tuple with the Sources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSources

`func (o *Issue) SetSources(v []string)`

SetSources sets Sources field to given value.


### GetState

`func (o *Issue) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *Issue) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *Issue) SetState(v string)`

SetState sets State field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


