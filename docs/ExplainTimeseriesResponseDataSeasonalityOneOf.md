# ExplainTimeseriesResponseDataSeasonalityOneOf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | The historical comparison completed. | 
**MatchingPeriods** | **[]string** | Earlier windows whose shape matches the current curve. Empty means neither comparison matched; it does not establish a root cause. | 
**OneHour** | **[]float32** | Aggregated values aligned index by index with &#x60;timestamps&#x60;. A missing or non-finite value is null. Values use the unit of the query or formula. | 
**OneDay** | **[]float32** | Aggregated values aligned index by index with &#x60;timestamps&#x60;. A missing or non-finite value is null. Values use the unit of the query or formula. | 

## Methods

### NewExplainTimeseriesResponseDataSeasonalityOneOf

`func NewExplainTimeseriesResponseDataSeasonalityOneOf(type_ string, matchingPeriods []string, oneHour []*float32, oneDay []*float32, ) *ExplainTimeseriesResponseDataSeasonalityOneOf`

NewExplainTimeseriesResponseDataSeasonalityOneOf instantiates a new ExplainTimeseriesResponseDataSeasonalityOneOf object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExplainTimeseriesResponseDataSeasonalityOneOfWithDefaults

`func NewExplainTimeseriesResponseDataSeasonalityOneOfWithDefaults() *ExplainTimeseriesResponseDataSeasonalityOneOf`

NewExplainTimeseriesResponseDataSeasonalityOneOfWithDefaults instantiates a new ExplainTimeseriesResponseDataSeasonalityOneOf object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *ExplainTimeseriesResponseDataSeasonalityOneOf) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ExplainTimeseriesResponseDataSeasonalityOneOf) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ExplainTimeseriesResponseDataSeasonalityOneOf) SetType(v string)`

SetType sets Type field to given value.


### GetMatchingPeriods

`func (o *ExplainTimeseriesResponseDataSeasonalityOneOf) GetMatchingPeriods() []string`

GetMatchingPeriods returns the MatchingPeriods field if non-nil, zero value otherwise.

### GetMatchingPeriodsOk

`func (o *ExplainTimeseriesResponseDataSeasonalityOneOf) GetMatchingPeriodsOk() (*[]string, bool)`

GetMatchingPeriodsOk returns a tuple with the MatchingPeriods field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchingPeriods

`func (o *ExplainTimeseriesResponseDataSeasonalityOneOf) SetMatchingPeriods(v []string)`

SetMatchingPeriods sets MatchingPeriods field to given value.


### GetOneHour

`func (o *ExplainTimeseriesResponseDataSeasonalityOneOf) GetOneHour() []*float32`

GetOneHour returns the OneHour field if non-nil, zero value otherwise.

### GetOneHourOk

`func (o *ExplainTimeseriesResponseDataSeasonalityOneOf) GetOneHourOk() (*[]*float32, bool)`

GetOneHourOk returns a tuple with the OneHour field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOneHour

`func (o *ExplainTimeseriesResponseDataSeasonalityOneOf) SetOneHour(v []*float32)`

SetOneHour sets OneHour field to given value.


### GetOneDay

`func (o *ExplainTimeseriesResponseDataSeasonalityOneOf) GetOneDay() []*float32`

GetOneDay returns the OneDay field if non-nil, zero value otherwise.

### GetOneDayOk

`func (o *ExplainTimeseriesResponseDataSeasonalityOneOf) GetOneDayOk() (*[]*float32, bool)`

GetOneDayOk returns a tuple with the OneDay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOneDay

`func (o *ExplainTimeseriesResponseDataSeasonalityOneOf) SetOneDay(v []*float32)`

SetOneDay sets OneDay field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


