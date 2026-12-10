# FindLogContrastSetsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TargetGroup** | [**FindLogContrastSetsRequestTargetGroup**](FindLogContrastSetsRequestTargetGroup.md) |  | 
**BaselineGroup** | [**FindLogContrastSetsRequestBaselineGroup**](FindLogContrastSetsRequestBaselineGroup.md) |  | 
**CandidateAttrs** | Pointer to **[]string** | Log attribute dot-paths to test, such as &#x60;context.service.version&#x60; or &#x60;context.host.name&#x60;. Attributes referenced by either group filter, and their known sibling attributes for the same field, such as &#x60;severity_text&#x60; for &#x60;level&#x60;, are always excluded, so the contrasted condition does not come back as a finding. Omit or pass an empty array to let Tsuga test the log attributes, &#x60;message&#x60; and &#x60;timestamp&#x60; aside, that take more than one value across samples of both groups, most frequent in the target first; when none varies, &#x60;contrastSets&#x60; is empty. Numeric attributes with mostly distinct values, such as a duration, come back as &#x60;distribution&#x60; entries. | [optional] 
**TopK** | Pointer to **int32** | Maximum number of findings to return, strongest first. A finding is one attribute/value pair, and findings are grouped into one &#x60;contrastSets&#x60; entry per attribute, so a result carries at most this many &#x60;values&#x60; rows across possibly fewer entries. Valid values are 1 through 100. Defaults to 10. | [optional] 
**MinLift** | Pointer to **float32** | Minimum lift a value must reach to be reported as a finding. Lift is the value&#39;s coverage of the target group divided by its coverage of the baseline, so &#x60;2&#x60; keeps only values at least twice as frequent in the target. Raise it to cut weak findings. Defaults to 1.5. | [optional] 
**MinSupport** | Pointer to **float32** | Support floor as a percentage: a value is reported as a finding only when it covers at least this much of the target group or of the baseline group. Valid values are 0 through 100. Raise it to drop findings that explain only a handful of logs. Defaults to 0.5. | [optional] 

## Methods

### NewFindLogContrastSetsRequest

`func NewFindLogContrastSetsRequest(targetGroup FindLogContrastSetsRequestTargetGroup, baselineGroup FindLogContrastSetsRequestBaselineGroup, ) *FindLogContrastSetsRequest`

NewFindLogContrastSetsRequest instantiates a new FindLogContrastSetsRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFindLogContrastSetsRequestWithDefaults

`func NewFindLogContrastSetsRequestWithDefaults() *FindLogContrastSetsRequest`

NewFindLogContrastSetsRequestWithDefaults instantiates a new FindLogContrastSetsRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTargetGroup

`func (o *FindLogContrastSetsRequest) GetTargetGroup() FindLogContrastSetsRequestTargetGroup`

GetTargetGroup returns the TargetGroup field if non-nil, zero value otherwise.

### GetTargetGroupOk

`func (o *FindLogContrastSetsRequest) GetTargetGroupOk() (*FindLogContrastSetsRequestTargetGroup, bool)`

GetTargetGroupOk returns a tuple with the TargetGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetGroup

`func (o *FindLogContrastSetsRequest) SetTargetGroup(v FindLogContrastSetsRequestTargetGroup)`

SetTargetGroup sets TargetGroup field to given value.


### GetBaselineGroup

`func (o *FindLogContrastSetsRequest) GetBaselineGroup() FindLogContrastSetsRequestBaselineGroup`

GetBaselineGroup returns the BaselineGroup field if non-nil, zero value otherwise.

### GetBaselineGroupOk

`func (o *FindLogContrastSetsRequest) GetBaselineGroupOk() (*FindLogContrastSetsRequestBaselineGroup, bool)`

GetBaselineGroupOk returns a tuple with the BaselineGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaselineGroup

`func (o *FindLogContrastSetsRequest) SetBaselineGroup(v FindLogContrastSetsRequestBaselineGroup)`

SetBaselineGroup sets BaselineGroup field to given value.


### GetCandidateAttrs

`func (o *FindLogContrastSetsRequest) GetCandidateAttrs() []*string`

GetCandidateAttrs returns the CandidateAttrs field if non-nil, zero value otherwise.

### GetCandidateAttrsOk

`func (o *FindLogContrastSetsRequest) GetCandidateAttrsOk() (*[]*string, bool)`

GetCandidateAttrsOk returns a tuple with the CandidateAttrs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCandidateAttrs

`func (o *FindLogContrastSetsRequest) SetCandidateAttrs(v []*string)`

SetCandidateAttrs sets CandidateAttrs field to given value.

### HasCandidateAttrs

`func (o *FindLogContrastSetsRequest) HasCandidateAttrs() bool`

HasCandidateAttrs returns a boolean if a field has been set.

### GetTopK

`func (o *FindLogContrastSetsRequest) GetTopK() int32`

GetTopK returns the TopK field if non-nil, zero value otherwise.

### GetTopKOk

`func (o *FindLogContrastSetsRequest) GetTopKOk() (*int32, bool)`

GetTopKOk returns a tuple with the TopK field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopK

`func (o *FindLogContrastSetsRequest) SetTopK(v int32)`

SetTopK sets TopK field to given value.

### HasTopK

`func (o *FindLogContrastSetsRequest) HasTopK() bool`

HasTopK returns a boolean if a field has been set.

### GetMinLift

`func (o *FindLogContrastSetsRequest) GetMinLift() float32`

GetMinLift returns the MinLift field if non-nil, zero value otherwise.

### GetMinLiftOk

`func (o *FindLogContrastSetsRequest) GetMinLiftOk() (*float32, bool)`

GetMinLiftOk returns a tuple with the MinLift field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinLift

`func (o *FindLogContrastSetsRequest) SetMinLift(v float32)`

SetMinLift sets MinLift field to given value.

### HasMinLift

`func (o *FindLogContrastSetsRequest) HasMinLift() bool`

HasMinLift returns a boolean if a field has been set.

### GetMinSupport

`func (o *FindLogContrastSetsRequest) GetMinSupport() float32`

GetMinSupport returns the MinSupport field if non-nil, zero value otherwise.

### GetMinSupportOk

`func (o *FindLogContrastSetsRequest) GetMinSupportOk() (*float32, bool)`

GetMinSupportOk returns a tuple with the MinSupport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinSupport

`func (o *FindLogContrastSetsRequest) SetMinSupport(v float32)`

SetMinSupport sets MinSupport field to given value.

### HasMinSupport

`func (o *FindLogContrastSetsRequest) HasMinSupport() bool`

HasMinSupport returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


