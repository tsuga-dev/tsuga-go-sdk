# QuerySensitiveDataScannerRulesRequestFiltersRedactTypes

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Values** | **[]string** | Values compared by this filter. When &#x60;exclude&#x60; is omitted or false, rows matching any value are kept; when &#x60;exclude&#x60; is true, matching rows are removed. | 
**Exclude** | Pointer to **bool** | If true, exclude rows matching these values instead of including them | [optional] 

## Methods

### NewQuerySensitiveDataScannerRulesRequestFiltersRedactTypes

`func NewQuerySensitiveDataScannerRulesRequestFiltersRedactTypes(values []string, ) *QuerySensitiveDataScannerRulesRequestFiltersRedactTypes`

NewQuerySensitiveDataScannerRulesRequestFiltersRedactTypes instantiates a new QuerySensitiveDataScannerRulesRequestFiltersRedactTypes object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewQuerySensitiveDataScannerRulesRequestFiltersRedactTypesWithDefaults

`func NewQuerySensitiveDataScannerRulesRequestFiltersRedactTypesWithDefaults() *QuerySensitiveDataScannerRulesRequestFiltersRedactTypes`

NewQuerySensitiveDataScannerRulesRequestFiltersRedactTypesWithDefaults instantiates a new QuerySensitiveDataScannerRulesRequestFiltersRedactTypes object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValues

`func (o *QuerySensitiveDataScannerRulesRequestFiltersRedactTypes) GetValues() []string`

GetValues returns the Values field if non-nil, zero value otherwise.

### GetValuesOk

`func (o *QuerySensitiveDataScannerRulesRequestFiltersRedactTypes) GetValuesOk() (*[]string, bool)`

GetValuesOk returns a tuple with the Values field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValues

`func (o *QuerySensitiveDataScannerRulesRequestFiltersRedactTypes) SetValues(v []string)`

SetValues sets Values field to given value.


### GetExclude

`func (o *QuerySensitiveDataScannerRulesRequestFiltersRedactTypes) GetExclude() bool`

GetExclude returns the Exclude field if non-nil, zero value otherwise.

### GetExcludeOk

`func (o *QuerySensitiveDataScannerRulesRequestFiltersRedactTypes) GetExcludeOk() (*bool, bool)`

GetExcludeOk returns a tuple with the Exclude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExclude

`func (o *QuerySensitiveDataScannerRulesRequestFiltersRedactTypes) SetExclude(v bool)`

SetExclude sets Exclude field to given value.

### HasExclude

`func (o *QuerySensitiveDataScannerRulesRequestFiltersRedactTypes) HasExclude() bool`

HasExclude returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


