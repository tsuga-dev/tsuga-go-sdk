# EventSloQueryFormula

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Queries** | [**[]EventSloAggregationQuery**](EventSloAggregationQuery.md) | Aggregation queries used by event SLO evaluation. Each query is referenced from formulas as q1, q2, and so on. | 
**Formula** | **string** | Formula referencing submitted query outputs, such as &#x60;q1 + q2&#x60;. References must be within &#x60;q1&#x60; through &#x60;qN&#x60; for the submitted queries. | 

## Methods

### NewEventSloQueryFormula

`func NewEventSloQueryFormula(queries []EventSloAggregationQuery, formula string, ) *EventSloQueryFormula`

NewEventSloQueryFormula instantiates a new EventSloQueryFormula object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEventSloQueryFormulaWithDefaults

`func NewEventSloQueryFormulaWithDefaults() *EventSloQueryFormula`

NewEventSloQueryFormulaWithDefaults instantiates a new EventSloQueryFormula object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetQueries

`func (o *EventSloQueryFormula) GetQueries() []EventSloAggregationQuery`

GetQueries returns the Queries field if non-nil, zero value otherwise.

### GetQueriesOk

`func (o *EventSloQueryFormula) GetQueriesOk() (*[]EventSloAggregationQuery, bool)`

GetQueriesOk returns a tuple with the Queries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueries

`func (o *EventSloQueryFormula) SetQueries(v []EventSloAggregationQuery)`

SetQueries sets Queries field to given value.


### GetFormula

`func (o *EventSloQueryFormula) GetFormula() string`

GetFormula returns the Formula field if non-nil, zero value otherwise.

### GetFormulaOk

`func (o *EventSloQueryFormula) GetFormulaOk() (*string, bool)`

GetFormulaOk returns a tuple with the Formula field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormula

`func (o *EventSloQueryFormula) SetFormula(v string)`

SetFormula sets Formula field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


