# IssueGroupingInformationExceptionsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** | Exception type, such as &#x60;ValueError&#x60;. Absent when the stack does not name it | [optional] 
**Frames** | [**[]IssueGroupingInformationExceptionsInnerFramesInner**](IssueGroupingInformationExceptionsInnerFramesInner.md) | App frames in call order, a frame or cycle of frames repeated in a row kept once | 

## Methods

### NewIssueGroupingInformationExceptionsInner

`func NewIssueGroupingInformationExceptionsInner(frames []IssueGroupingInformationExceptionsInnerFramesInner, ) *IssueGroupingInformationExceptionsInner`

NewIssueGroupingInformationExceptionsInner instantiates a new IssueGroupingInformationExceptionsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIssueGroupingInformationExceptionsInnerWithDefaults

`func NewIssueGroupingInformationExceptionsInnerWithDefaults() *IssueGroupingInformationExceptionsInner`

NewIssueGroupingInformationExceptionsInnerWithDefaults instantiates a new IssueGroupingInformationExceptionsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *IssueGroupingInformationExceptionsInner) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *IssueGroupingInformationExceptionsInner) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *IssueGroupingInformationExceptionsInner) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *IssueGroupingInformationExceptionsInner) HasType() bool`

HasType returns a boolean if a field has been set.

### GetFrames

`func (o *IssueGroupingInformationExceptionsInner) GetFrames() []IssueGroupingInformationExceptionsInnerFramesInner`

GetFrames returns the Frames field if non-nil, zero value otherwise.

### GetFramesOk

`func (o *IssueGroupingInformationExceptionsInner) GetFramesOk() (*[]IssueGroupingInformationExceptionsInnerFramesInner, bool)`

GetFramesOk returns a tuple with the Frames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrames

`func (o *IssueGroupingInformationExceptionsInner) SetFrames(v []IssueGroupingInformationExceptionsInnerFramesInner)`

SetFrames sets Frames field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


