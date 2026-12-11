# ExplainTimeseriesResponseDataFindingsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **string** | Attribute dot-path, such as &#x60;context.service.version&#x60;. | 
**Value** | **string** | Exact attribute value, represented as text even for numbers. | 
**ValueType** | **string** | Whether the attribute holds this value as a string or as a number. | 
**Filter** | **string** | Escaped TQL equality predicate for this attribute and value. AND it with each original query filter to investigate the finding within the same scope. | 
**Values** | **[]float32** | Aggregated values aligned index by index with &#x60;timestamps&#x60;. A missing or non-finite value is null. Values use the unit of the query or formula. | 
**Score** | **float32** | Algorithm confidence score used to rank how the attribute value follows the curve shape. Higher is stronger. This is neither a probability of causation nor a percentage of the change explained. | 

## Methods

### NewExplainTimeseriesResponseDataFindingsInner

`func NewExplainTimeseriesResponseDataFindingsInner(key string, value string, valueType string, filter string, values []*float32, score float32, ) *ExplainTimeseriesResponseDataFindingsInner`

NewExplainTimeseriesResponseDataFindingsInner instantiates a new ExplainTimeseriesResponseDataFindingsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExplainTimeseriesResponseDataFindingsInnerWithDefaults

`func NewExplainTimeseriesResponseDataFindingsInnerWithDefaults() *ExplainTimeseriesResponseDataFindingsInner`

NewExplainTimeseriesResponseDataFindingsInnerWithDefaults instantiates a new ExplainTimeseriesResponseDataFindingsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *ExplainTimeseriesResponseDataFindingsInner) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *ExplainTimeseriesResponseDataFindingsInner) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *ExplainTimeseriesResponseDataFindingsInner) SetKey(v string)`

SetKey sets Key field to given value.


### GetValue

`func (o *ExplainTimeseriesResponseDataFindingsInner) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *ExplainTimeseriesResponseDataFindingsInner) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *ExplainTimeseriesResponseDataFindingsInner) SetValue(v string)`

SetValue sets Value field to given value.


### GetValueType

`func (o *ExplainTimeseriesResponseDataFindingsInner) GetValueType() string`

GetValueType returns the ValueType field if non-nil, zero value otherwise.

### GetValueTypeOk

`func (o *ExplainTimeseriesResponseDataFindingsInner) GetValueTypeOk() (*string, bool)`

GetValueTypeOk returns a tuple with the ValueType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValueType

`func (o *ExplainTimeseriesResponseDataFindingsInner) SetValueType(v string)`

SetValueType sets ValueType field to given value.


### GetFilter

`func (o *ExplainTimeseriesResponseDataFindingsInner) GetFilter() string`

GetFilter returns the Filter field if non-nil, zero value otherwise.

### GetFilterOk

`func (o *ExplainTimeseriesResponseDataFindingsInner) GetFilterOk() (*string, bool)`

GetFilterOk returns a tuple with the Filter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilter

`func (o *ExplainTimeseriesResponseDataFindingsInner) SetFilter(v string)`

SetFilter sets Filter field to given value.


### GetValues

`func (o *ExplainTimeseriesResponseDataFindingsInner) GetValues() []*float32`

GetValues returns the Values field if non-nil, zero value otherwise.

### GetValuesOk

`func (o *ExplainTimeseriesResponseDataFindingsInner) GetValuesOk() (*[]*float32, bool)`

GetValuesOk returns a tuple with the Values field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValues

`func (o *ExplainTimeseriesResponseDataFindingsInner) SetValues(v []*float32)`

SetValues sets Values field to given value.


### GetScore

`func (o *ExplainTimeseriesResponseDataFindingsInner) GetScore() float32`

GetScore returns the Score field if non-nil, zero value otherwise.

### GetScoreOk

`func (o *ExplainTimeseriesResponseDataFindingsInner) GetScoreOk() (*float32, bool)`

GetScoreOk returns a tuple with the Score field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScore

`func (o *ExplainTimeseriesResponseDataFindingsInner) SetScore(v float32)`

SetScore sets Score field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


