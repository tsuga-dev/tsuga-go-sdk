# IssueGroupingInformation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Exceptions** | [**[]IssueGroupingInformationExceptionsInner**](IssueGroupingInformationExceptionsInner.md) | Root cause first | 
**LocatedAt** | Pointer to [**IssueGroupingInformationLocatedAt**](IssueGroupingInformationLocatedAt.md) |  | [optional] 

## Methods

### NewIssueGroupingInformation

`func NewIssueGroupingInformation(exceptions []IssueGroupingInformationExceptionsInner, ) *IssueGroupingInformation`

NewIssueGroupingInformation instantiates a new IssueGroupingInformation object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIssueGroupingInformationWithDefaults

`func NewIssueGroupingInformationWithDefaults() *IssueGroupingInformation`

NewIssueGroupingInformationWithDefaults instantiates a new IssueGroupingInformation object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetExceptions

`func (o *IssueGroupingInformation) GetExceptions() []IssueGroupingInformationExceptionsInner`

GetExceptions returns the Exceptions field if non-nil, zero value otherwise.

### GetExceptionsOk

`func (o *IssueGroupingInformation) GetExceptionsOk() (*[]IssueGroupingInformationExceptionsInner, bool)`

GetExceptionsOk returns a tuple with the Exceptions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExceptions

`func (o *IssueGroupingInformation) SetExceptions(v []IssueGroupingInformationExceptionsInner)`

SetExceptions sets Exceptions field to given value.


### GetLocatedAt

`func (o *IssueGroupingInformation) GetLocatedAt() IssueGroupingInformationLocatedAt`

GetLocatedAt returns the LocatedAt field if non-nil, zero value otherwise.

### GetLocatedAtOk

`func (o *IssueGroupingInformation) GetLocatedAtOk() (*IssueGroupingInformationLocatedAt, bool)`

GetLocatedAtOk returns a tuple with the LocatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocatedAt

`func (o *IssueGroupingInformation) SetLocatedAt(v IssueGroupingInformationLocatedAt)`

SetLocatedAt sets LocatedAt field to given value.

### HasLocatedAt

`func (o *IssueGroupingInformation) HasLocatedAt() bool`

HasLocatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


