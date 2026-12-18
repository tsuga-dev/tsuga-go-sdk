# AggregationQueryFillMode

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | &#x60;zero&#x60; fills missing points with zero. &#x60;null&#x60; keeps missing points null. The query engine applies the fill to &#x60;count&#x60; and &#x60;sum&#x60; aggregates only. In a &#x60;timeseries&#x60; or &#x60;heatmap&#x60; result on a data source other than &#x60;metrics&#x60;, a &#x60;count&#x60; or &#x60;sum&#x60; without a &#x60;rate&#x60;, &#x60;per-second&#x60;, &#x60;per-minute&#x60; or &#x60;per-hour&#x60; function fills with zero in either mode. | 

## Methods

### NewAggregationQueryFillMode

`func NewAggregationQueryFillMode(type_ string, ) *AggregationQueryFillMode`

NewAggregationQueryFillMode instantiates a new AggregationQueryFillMode object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAggregationQueryFillModeWithDefaults

`func NewAggregationQueryFillModeWithDefaults() *AggregationQueryFillMode`

NewAggregationQueryFillModeWithDefaults instantiates a new AggregationQueryFillMode object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *AggregationQueryFillMode) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AggregationQueryFillMode) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AggregationQueryFillMode) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


