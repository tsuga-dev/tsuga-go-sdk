# QuerySensitiveDataScannerRulesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Limit** | Pointer to **int32** | Maximum number of items to return in this page. Omit to use the public API default of 100. | [optional] [default to 100]
**Offset** | Pointer to **int32** | Zero-based index of the first matching item to return. Increase it with &#x60;limit&#x60; to request later pages. If &#x60;limit&#x60; is provided without &#x60;offset&#x60;, the offset defaults to 0. | [optional] 
**DataSource** | Pointer to **string** | Data source whose activation and redact type the activation sort, redact type filter and redact type sort read. Without it, the activation sort reads activation on any data source, and the redact type filter and sort read logs. | [optional] 
**Filters** | Pointer to [**QuerySensitiveDataScannerRulesRequestFilters**](QuerySensitiveDataScannerRulesRequestFilters.md) |  | [optional] 
**Sort** | Pointer to [**QuerySensitiveDataScannerRulesRequestSort**](QuerySensitiveDataScannerRulesRequestSort.md) |  | [optional] 

## Methods

### NewQuerySensitiveDataScannerRulesRequest

`func NewQuerySensitiveDataScannerRulesRequest() *QuerySensitiveDataScannerRulesRequest`

NewQuerySensitiveDataScannerRulesRequest instantiates a new QuerySensitiveDataScannerRulesRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewQuerySensitiveDataScannerRulesRequestWithDefaults

`func NewQuerySensitiveDataScannerRulesRequestWithDefaults() *QuerySensitiveDataScannerRulesRequest`

NewQuerySensitiveDataScannerRulesRequestWithDefaults instantiates a new QuerySensitiveDataScannerRulesRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLimit

`func (o *QuerySensitiveDataScannerRulesRequest) GetLimit() int32`

GetLimit returns the Limit field if non-nil, zero value otherwise.

### GetLimitOk

`func (o *QuerySensitiveDataScannerRulesRequest) GetLimitOk() (*int32, bool)`

GetLimitOk returns a tuple with the Limit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimit

`func (o *QuerySensitiveDataScannerRulesRequest) SetLimit(v int32)`

SetLimit sets Limit field to given value.

### HasLimit

`func (o *QuerySensitiveDataScannerRulesRequest) HasLimit() bool`

HasLimit returns a boolean if a field has been set.

### GetOffset

`func (o *QuerySensitiveDataScannerRulesRequest) GetOffset() int32`

GetOffset returns the Offset field if non-nil, zero value otherwise.

### GetOffsetOk

`func (o *QuerySensitiveDataScannerRulesRequest) GetOffsetOk() (*int32, bool)`

GetOffsetOk returns a tuple with the Offset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffset

`func (o *QuerySensitiveDataScannerRulesRequest) SetOffset(v int32)`

SetOffset sets Offset field to given value.

### HasOffset

`func (o *QuerySensitiveDataScannerRulesRequest) HasOffset() bool`

HasOffset returns a boolean if a field has been set.

### GetDataSource

`func (o *QuerySensitiveDataScannerRulesRequest) GetDataSource() string`

GetDataSource returns the DataSource field if non-nil, zero value otherwise.

### GetDataSourceOk

`func (o *QuerySensitiveDataScannerRulesRequest) GetDataSourceOk() (*string, bool)`

GetDataSourceOk returns a tuple with the DataSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDataSource

`func (o *QuerySensitiveDataScannerRulesRequest) SetDataSource(v string)`

SetDataSource sets DataSource field to given value.

### HasDataSource

`func (o *QuerySensitiveDataScannerRulesRequest) HasDataSource() bool`

HasDataSource returns a boolean if a field has been set.

### GetFilters

`func (o *QuerySensitiveDataScannerRulesRequest) GetFilters() QuerySensitiveDataScannerRulesRequestFilters`

GetFilters returns the Filters field if non-nil, zero value otherwise.

### GetFiltersOk

`func (o *QuerySensitiveDataScannerRulesRequest) GetFiltersOk() (*QuerySensitiveDataScannerRulesRequestFilters, bool)`

GetFiltersOk returns a tuple with the Filters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilters

`func (o *QuerySensitiveDataScannerRulesRequest) SetFilters(v QuerySensitiveDataScannerRulesRequestFilters)`

SetFilters sets Filters field to given value.

### HasFilters

`func (o *QuerySensitiveDataScannerRulesRequest) HasFilters() bool`

HasFilters returns a boolean if a field has been set.

### GetSort

`func (o *QuerySensitiveDataScannerRulesRequest) GetSort() QuerySensitiveDataScannerRulesRequestSort`

GetSort returns the Sort field if non-nil, zero value otherwise.

### GetSortOk

`func (o *QuerySensitiveDataScannerRulesRequest) GetSortOk() (*QuerySensitiveDataScannerRulesRequestSort, bool)`

GetSortOk returns a tuple with the Sort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSort

`func (o *QuerySensitiveDataScannerRulesRequest) SetSort(v QuerySensitiveDataScannerRulesRequestSort)`

SetSort sets Sort field to given value.

### HasSort

`func (o *QuerySensitiveDataScannerRulesRequest) HasSort() bool`

HasSort returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


