# ExplainTimeseriesResponseDataOtherValuesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **string** | Attribute dot-path, such as &#x60;context.service.version&#x60;. | 
**Value** | **string** | Exact attribute value, represented as text even for numbers. | 
**ValueType** | **string** | Whether the attribute holds this value as a string or as a number. | 
**Filter** | **string** | Escaped TQL equality predicate for this attribute and value. AND it with each original query filter to investigate the finding within the same scope. | 
**Values** | **[]float32** | Aggregated values aligned index by index with &#x60;timestamps&#x60;. A missing or non-finite value is null. Values use the unit of the query or formula. | 

## Methods

### NewExplainTimeseriesResponseDataOtherValuesInner

`func NewExplainTimeseriesResponseDataOtherValuesInner(key string, value string, valueType string, filter string, values []*float32, ) *ExplainTimeseriesResponseDataOtherValuesInner`

NewExplainTimeseriesResponseDataOtherValuesInner instantiates a new ExplainTimeseriesResponseDataOtherValuesInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExplainTimeseriesResponseDataOtherValuesInnerWithDefaults

`func NewExplainTimeseriesResponseDataOtherValuesInnerWithDefaults() *ExplainTimeseriesResponseDataOtherValuesInner`

NewExplainTimeseriesResponseDataOtherValuesInnerWithDefaults instantiates a new ExplainTimeseriesResponseDataOtherValuesInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *ExplainTimeseriesResponseDataOtherValuesInner) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *ExplainTimeseriesResponseDataOtherValuesInner) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *ExplainTimeseriesResponseDataOtherValuesInner) SetKey(v string)`

SetKey sets Key field to given value.


### GetValue

`func (o *ExplainTimeseriesResponseDataOtherValuesInner) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *ExplainTimeseriesResponseDataOtherValuesInner) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *ExplainTimeseriesResponseDataOtherValuesInner) SetValue(v string)`

SetValue sets Value field to given value.


### GetValueType

`func (o *ExplainTimeseriesResponseDataOtherValuesInner) GetValueType() string`

GetValueType returns the ValueType field if non-nil, zero value otherwise.

### GetValueTypeOk

`func (o *ExplainTimeseriesResponseDataOtherValuesInner) GetValueTypeOk() (*string, bool)`

GetValueTypeOk returns a tuple with the ValueType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValueType

`func (o *ExplainTimeseriesResponseDataOtherValuesInner) SetValueType(v string)`

SetValueType sets ValueType field to given value.


### GetFilter

`func (o *ExplainTimeseriesResponseDataOtherValuesInner) GetFilter() string`

GetFilter returns the Filter field if non-nil, zero value otherwise.

### GetFilterOk

`func (o *ExplainTimeseriesResponseDataOtherValuesInner) GetFilterOk() (*string, bool)`

GetFilterOk returns a tuple with the Filter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilter

`func (o *ExplainTimeseriesResponseDataOtherValuesInner) SetFilter(v string)`

SetFilter sets Filter field to given value.


### GetValues

`func (o *ExplainTimeseriesResponseDataOtherValuesInner) GetValues() []*float32`

GetValues returns the Values field if non-nil, zero value otherwise.

### GetValuesOk

`func (o *ExplainTimeseriesResponseDataOtherValuesInner) GetValuesOk() (*[]*float32, bool)`

GetValuesOk returns a tuple with the Values field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValues

`func (o *ExplainTimeseriesResponseDataOtherValuesInner) SetValues(v []*float32)`

SetValues sets Values field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


