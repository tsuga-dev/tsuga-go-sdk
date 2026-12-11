# ExplainTimeseriesResponseDataCoverage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CandidateAttributeCount** | Pointer to **float32** | Candidate count reported when the target curve arrived. | [optional] 
**AnalyzedAttributeCount** | **float32** | Number of attribute result frames received. | 
**FailedAttributeCount** | Pointer to **float32** | Attributes whose queries failed. Unknown until the terminal event arrives. | [optional] 
**SkippedAttributeCount** | Pointer to **float32** | Candidates excluded by the analysis candidate limit. Unknown until the terminal event arrives. | [optional] 

## Methods

### NewExplainTimeseriesResponseDataCoverage

`func NewExplainTimeseriesResponseDataCoverage(analyzedAttributeCount float32, ) *ExplainTimeseriesResponseDataCoverage`

NewExplainTimeseriesResponseDataCoverage instantiates a new ExplainTimeseriesResponseDataCoverage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExplainTimeseriesResponseDataCoverageWithDefaults

`func NewExplainTimeseriesResponseDataCoverageWithDefaults() *ExplainTimeseriesResponseDataCoverage`

NewExplainTimeseriesResponseDataCoverageWithDefaults instantiates a new ExplainTimeseriesResponseDataCoverage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCandidateAttributeCount

`func (o *ExplainTimeseriesResponseDataCoverage) GetCandidateAttributeCount() float32`

GetCandidateAttributeCount returns the CandidateAttributeCount field if non-nil, zero value otherwise.

### GetCandidateAttributeCountOk

`func (o *ExplainTimeseriesResponseDataCoverage) GetCandidateAttributeCountOk() (*float32, bool)`

GetCandidateAttributeCountOk returns a tuple with the CandidateAttributeCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCandidateAttributeCount

`func (o *ExplainTimeseriesResponseDataCoverage) SetCandidateAttributeCount(v float32)`

SetCandidateAttributeCount sets CandidateAttributeCount field to given value.

### HasCandidateAttributeCount

`func (o *ExplainTimeseriesResponseDataCoverage) HasCandidateAttributeCount() bool`

HasCandidateAttributeCount returns a boolean if a field has been set.

### GetAnalyzedAttributeCount

`func (o *ExplainTimeseriesResponseDataCoverage) GetAnalyzedAttributeCount() float32`

GetAnalyzedAttributeCount returns the AnalyzedAttributeCount field if non-nil, zero value otherwise.

### GetAnalyzedAttributeCountOk

`func (o *ExplainTimeseriesResponseDataCoverage) GetAnalyzedAttributeCountOk() (*float32, bool)`

GetAnalyzedAttributeCountOk returns a tuple with the AnalyzedAttributeCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnalyzedAttributeCount

`func (o *ExplainTimeseriesResponseDataCoverage) SetAnalyzedAttributeCount(v float32)`

SetAnalyzedAttributeCount sets AnalyzedAttributeCount field to given value.


### GetFailedAttributeCount

`func (o *ExplainTimeseriesResponseDataCoverage) GetFailedAttributeCount() float32`

GetFailedAttributeCount returns the FailedAttributeCount field if non-nil, zero value otherwise.

### GetFailedAttributeCountOk

`func (o *ExplainTimeseriesResponseDataCoverage) GetFailedAttributeCountOk() (*float32, bool)`

GetFailedAttributeCountOk returns a tuple with the FailedAttributeCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailedAttributeCount

`func (o *ExplainTimeseriesResponseDataCoverage) SetFailedAttributeCount(v float32)`

SetFailedAttributeCount sets FailedAttributeCount field to given value.

### HasFailedAttributeCount

`func (o *ExplainTimeseriesResponseDataCoverage) HasFailedAttributeCount() bool`

HasFailedAttributeCount returns a boolean if a field has been set.

### GetSkippedAttributeCount

`func (o *ExplainTimeseriesResponseDataCoverage) GetSkippedAttributeCount() float32`

GetSkippedAttributeCount returns the SkippedAttributeCount field if non-nil, zero value otherwise.

### GetSkippedAttributeCountOk

`func (o *ExplainTimeseriesResponseDataCoverage) GetSkippedAttributeCountOk() (*float32, bool)`

GetSkippedAttributeCountOk returns a tuple with the SkippedAttributeCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkippedAttributeCount

`func (o *ExplainTimeseriesResponseDataCoverage) SetSkippedAttributeCount(v float32)`

SetSkippedAttributeCount sets SkippedAttributeCount field to given value.

### HasSkippedAttributeCount

`func (o *ExplainTimeseriesResponseDataCoverage) HasSkippedAttributeCount() bool`

HasSkippedAttributeCount returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


