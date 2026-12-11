# ExplainTimeseriesResponseDataSeasonality

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | The historical comparison completed. | 
**MatchingPeriods** | **[]string** | Earlier windows whose shape matches the current curve. Empty means neither comparison matched; it does not establish a root cause. | 
**OneHour** | **[]float32** | Aggregated values aligned index by index with &#x60;timestamps&#x60;. A missing or non-finite value is null. Values use the unit of the query or formula. | 
**OneDay** | **[]float32** | Aggregated values aligned index by index with &#x60;timestamps&#x60;. A missing or non-finite value is null. Values use the unit of the query or formula. | 
**Message** | **string** | Reason the historical comparison is unavailable. | 

## Methods

### NewExplainTimeseriesResponseDataSeasonality

`func NewExplainTimeseriesResponseDataSeasonality(type_ string, matchingPeriods []string, oneHour []*float32, oneDay []*float32, message string, ) *ExplainTimeseriesResponseDataSeasonality`

NewExplainTimeseriesResponseDataSeasonality instantiates a new ExplainTimeseriesResponseDataSeasonality object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExplainTimeseriesResponseDataSeasonalityWithDefaults

`func NewExplainTimeseriesResponseDataSeasonalityWithDefaults() *ExplainTimeseriesResponseDataSeasonality`

NewExplainTimeseriesResponseDataSeasonalityWithDefaults instantiates a new ExplainTimeseriesResponseDataSeasonality object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *ExplainTimeseriesResponseDataSeasonality) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ExplainTimeseriesResponseDataSeasonality) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ExplainTimeseriesResponseDataSeasonality) SetType(v string)`

SetType sets Type field to given value.


### GetMatchingPeriods

`func (o *ExplainTimeseriesResponseDataSeasonality) GetMatchingPeriods() []string`

GetMatchingPeriods returns the MatchingPeriods field if non-nil, zero value otherwise.

### GetMatchingPeriodsOk

`func (o *ExplainTimeseriesResponseDataSeasonality) GetMatchingPeriodsOk() (*[]string, bool)`

GetMatchingPeriodsOk returns a tuple with the MatchingPeriods field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchingPeriods

`func (o *ExplainTimeseriesResponseDataSeasonality) SetMatchingPeriods(v []string)`

SetMatchingPeriods sets MatchingPeriods field to given value.


### GetOneHour

`func (o *ExplainTimeseriesResponseDataSeasonality) GetOneHour() []*float32`

GetOneHour returns the OneHour field if non-nil, zero value otherwise.

### GetOneHourOk

`func (o *ExplainTimeseriesResponseDataSeasonality) GetOneHourOk() (*[]*float32, bool)`

GetOneHourOk returns a tuple with the OneHour field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOneHour

`func (o *ExplainTimeseriesResponseDataSeasonality) SetOneHour(v []*float32)`

SetOneHour sets OneHour field to given value.


### GetOneDay

`func (o *ExplainTimeseriesResponseDataSeasonality) GetOneDay() []*float32`

GetOneDay returns the OneDay field if non-nil, zero value otherwise.

### GetOneDayOk

`func (o *ExplainTimeseriesResponseDataSeasonality) GetOneDayOk() (*[]*float32, bool)`

GetOneDayOk returns a tuple with the OneDay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOneDay

`func (o *ExplainTimeseriesResponseDataSeasonality) SetOneDay(v []*float32)`

SetOneDay sets OneDay field to given value.


### GetMessage

`func (o *ExplainTimeseriesResponseDataSeasonality) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ExplainTimeseriesResponseDataSeasonality) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ExplainTimeseriesResponseDataSeasonality) SetMessage(v string)`

SetMessage sets Message field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


