# IssueGroupingInformationLocatedAt

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Module** | **string** | The frame&#39;s file by its last path parts, or its package or class in languages that name one | 
**Function** | Pointer to **string** | Absent when the stack does not name it | [optional] 

## Methods

### NewIssueGroupingInformationLocatedAt

`func NewIssueGroupingInformationLocatedAt(module string, ) *IssueGroupingInformationLocatedAt`

NewIssueGroupingInformationLocatedAt instantiates a new IssueGroupingInformationLocatedAt object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIssueGroupingInformationLocatedAtWithDefaults

`func NewIssueGroupingInformationLocatedAtWithDefaults() *IssueGroupingInformationLocatedAt`

NewIssueGroupingInformationLocatedAtWithDefaults instantiates a new IssueGroupingInformationLocatedAt object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetModule

`func (o *IssueGroupingInformationLocatedAt) GetModule() string`

GetModule returns the Module field if non-nil, zero value otherwise.

### GetModuleOk

`func (o *IssueGroupingInformationLocatedAt) GetModuleOk() (*string, bool)`

GetModuleOk returns a tuple with the Module field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModule

`func (o *IssueGroupingInformationLocatedAt) SetModule(v string)`

SetModule sets Module field to given value.


### GetFunction

`func (o *IssueGroupingInformationLocatedAt) GetFunction() string`

GetFunction returns the Function field if non-nil, zero value otherwise.

### GetFunctionOk

`func (o *IssueGroupingInformationLocatedAt) GetFunctionOk() (*string, bool)`

GetFunctionOk returns a tuple with the Function field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFunction

`func (o *IssueGroupingInformationLocatedAt) SetFunction(v string)`

SetFunction sets Function field to given value.

### HasFunction

`func (o *IssueGroupingInformationLocatedAt) HasFunction() bool`

HasFunction returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


