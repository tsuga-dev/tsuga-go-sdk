# QueryIssuesRequestFiltersSearchQuery

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Value** | **string** | Case-insensitive substring matched against the issue title, its exception message examples, and the exception types and frame files it is grouped by. Wildcard characters are treated literally | 

## Methods

### NewQueryIssuesRequestFiltersSearchQuery

`func NewQueryIssuesRequestFiltersSearchQuery(value string, ) *QueryIssuesRequestFiltersSearchQuery`

NewQueryIssuesRequestFiltersSearchQuery instantiates a new QueryIssuesRequestFiltersSearchQuery object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewQueryIssuesRequestFiltersSearchQueryWithDefaults

`func NewQueryIssuesRequestFiltersSearchQueryWithDefaults() *QueryIssuesRequestFiltersSearchQuery`

NewQueryIssuesRequestFiltersSearchQueryWithDefaults instantiates a new QueryIssuesRequestFiltersSearchQuery object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValue

`func (o *QueryIssuesRequestFiltersSearchQuery) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *QueryIssuesRequestFiltersSearchQuery) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *QueryIssuesRequestFiltersSearchQuery) SetValue(v string)`

SetValue sets Value field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


