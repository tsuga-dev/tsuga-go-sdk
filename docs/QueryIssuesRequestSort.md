# QueryIssuesRequestSort

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**By** | **string** | Field to sort the returned issues by | 
**Direction** | **string** | Sort direction: ascending or descending. | 

## Methods

### NewQueryIssuesRequestSort

`func NewQueryIssuesRequestSort(by string, direction string, ) *QueryIssuesRequestSort`

NewQueryIssuesRequestSort instantiates a new QueryIssuesRequestSort object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewQueryIssuesRequestSortWithDefaults

`func NewQueryIssuesRequestSortWithDefaults() *QueryIssuesRequestSort`

NewQueryIssuesRequestSortWithDefaults instantiates a new QueryIssuesRequestSort object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBy

`func (o *QueryIssuesRequestSort) GetBy() string`

GetBy returns the By field if non-nil, zero value otherwise.

### GetByOk

`func (o *QueryIssuesRequestSort) GetByOk() (*string, bool)`

GetByOk returns a tuple with the By field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBy

`func (o *QueryIssuesRequestSort) SetBy(v string)`

SetBy sets By field to given value.


### GetDirection

`func (o *QueryIssuesRequestSort) GetDirection() string`

GetDirection returns the Direction field if non-nil, zero value otherwise.

### GetDirectionOk

`func (o *QueryIssuesRequestSort) GetDirectionOk() (*string, bool)`

GetDirectionOk returns a tuple with the Direction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDirection

`func (o *QueryIssuesRequestSort) SetDirection(v string)`

SetDirection sets Direction field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


