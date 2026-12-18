# OngoingMonitorAlertMonitorConfiguration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Threshold monitor over metric aggregations. | 
**Conditions** | [**[]MonitorConfigurationMetricConditionsInner**](MonitorConfigurationMetricConditionsInner.md) | Threshold conditions evaluated against query and formula results. All listed conditions must match for a non-grouped threshold monitor to alert. | 
**NoDataBehavior** | **string** | Fixed no-data behavior for log error pattern increase monitors. A pattern group resolves once its volume stops increasing. | 
**Timeframe** | **float32** | Lookback window, in minutes, that each anomaly monitor evaluation aggregates over. Always a whole number from 5 through 1440. | 
**GroupByFields** | [**[]MonitorConfigurationMetricGroupByFieldsInner**](MonitorConfigurationMetricGroupByFieldsInner.md) | Monitor group by configuration. | 
**AggregationAlertLogic** | **string** | Fixed aggregation logic for faulty deployment monitors. Each faulty service version in an environment is evaluated as its own alert group. | 
**ProportionAlertThreshold** | Pointer to **int32** | Percentage threshold used when &#x60;aggregationAlertLogic&#x60; is &#x60;proportion&#x60;. | [optional] 
**Links** | Pointer to [**[]MonitorLink**](MonitorLink.md) | Custom links listed on the alert page of this monitor, after the links Tsuga derives from the monitor, in the order of the list. A request&#39;s first dashboard link sets the monitor&#39;s &#x60;dashboardId&#x60;, unless &#x60;dashboardId&#x60; sets a new dashboard, or keeps the current one (omitted or resent, not &#x60;null&#x60;) while the monitor has no link to it: see &#x60;dashboardId&#x60;. On update, omitting the list keeps the existing links, and &#x60;[]&#x60; removes them, except the link to the dashboard &#x60;dashboardId&#x60; sets or keeps in those two cases. | [optional] 
**ConsecutiveWindows** | Pointer to **int32** | Number of consecutive windows, each as long as the query&#39;s longest range (&#x60;timeframe&#x60; on read), that must all meet the conditions before the monitor alerts, per group. 1 or omitted checks a single window, ending at evaluation time. Above 1, the windows sit on whole multiples of that range counted from the Unix epoch: the runs between two multiples all check the same windows. A window that does not meet the conditions breaks the run. A window where the query returns no value for a group breaks the run under &#x60;noDataBehavior&#x60; &#x60;alert&#x60; or &#x60;resolve&#x60;, takes the previous window&#39;s result under &#x60;keep_last_status&#x60;, and counts as 0 under &#x60;consider_zero&#x60;. When every window is empty (with &#x60;keep_last_status&#x60;, when the oldest is empty and none breaks the run), &#x60;noDataBehavior&#x60; applies as for a single window. Above 1, &#x60;consecutiveWindows&#x60; × that range must not exceed 4320 minutes (3 days). | [optional] 
**Queries** | [**[]MonitorAggregationQuery**](MonitorAggregationQuery.md) | Aggregation queries used by alerting and SLO evaluation. Each query is referenced from formulas as q1, q2, and so on. | 
**Query** | **string** | PromQL query, evaluated at the end of each run&#39;s window like a Prometheus instant query: a range selector such as &#x60;[5m]&#x60; reads the 5 minutes ending there. The query must read at least one metric. Conditions compare the query&#39;s result to their threshold: put any math, such as &#x60;* 100&#x60; for a percentage, in the query. The query must aggregate (for example &#x60;sum by (service) (...)&#x60;): each series its top-level &#x60;by (...)&#x60; returns becomes a group with its own alert, so each &#x60;by&#x60; label must be one its series have, and a query without a top-level &#x60;by&#x60; must return a single series. A query that returns series no top-level &#x60;by&#x60; groups, such as &#x60;rate(metric[5m])&#x60;, &#x60;topk(5, metric)&#x60; or &#x60;sum without (pod) (metric)&#x60;, is refused with &#x60;400&#x60;: wrap it in &#x60;sum by (...)&#x60; or &#x60;sum(...)&#x60;. Put thresholds in &#x60;conditions&#x60;, not in the query: a top-level comparison such as &#x60;&gt; 1&#x60; drops the series that fail it, which then read as no data. | 
**Condition** | [**MonitorConfigurationAnomalyLogCondition**](MonitorConfigurationAnomalyLogCondition.md) |  | 
**WarnBeforeInDays** | **int32** | Number of days before certificate expiry when the monitor should warn. | 
**CloudAccounts** | Pointer to **[]string** | Cloud account IDs whose certificates are checked. Omitted means certificates from all cloud accounts are checked. | [optional] 
**Filter** | [**MonitorConfigurationFaultyDeploymentFilter**](MonitorConfigurationFaultyDeploymentFilter.md) |  | 

## Methods

### NewOngoingMonitorAlertMonitorConfiguration

`func NewOngoingMonitorAlertMonitorConfiguration(type_ string, conditions []MonitorConfigurationMetricConditionsInner, noDataBehavior string, timeframe float32, groupByFields []MonitorConfigurationMetricGroupByFieldsInner, aggregationAlertLogic string, queries []MonitorAggregationQuery, query string, condition MonitorConfigurationAnomalyLogCondition, warnBeforeInDays int32, filter MonitorConfigurationFaultyDeploymentFilter, ) *OngoingMonitorAlertMonitorConfiguration`

NewOngoingMonitorAlertMonitorConfiguration instantiates a new OngoingMonitorAlertMonitorConfiguration object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOngoingMonitorAlertMonitorConfigurationWithDefaults

`func NewOngoingMonitorAlertMonitorConfigurationWithDefaults() *OngoingMonitorAlertMonitorConfiguration`

NewOngoingMonitorAlertMonitorConfigurationWithDefaults instantiates a new OngoingMonitorAlertMonitorConfiguration object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *OngoingMonitorAlertMonitorConfiguration) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *OngoingMonitorAlertMonitorConfiguration) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *OngoingMonitorAlertMonitorConfiguration) SetType(v string)`

SetType sets Type field to given value.


### GetConditions

`func (o *OngoingMonitorAlertMonitorConfiguration) GetConditions() []MonitorConfigurationMetricConditionsInner`

GetConditions returns the Conditions field if non-nil, zero value otherwise.

### GetConditionsOk

`func (o *OngoingMonitorAlertMonitorConfiguration) GetConditionsOk() (*[]MonitorConfigurationMetricConditionsInner, bool)`

GetConditionsOk returns a tuple with the Conditions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConditions

`func (o *OngoingMonitorAlertMonitorConfiguration) SetConditions(v []MonitorConfigurationMetricConditionsInner)`

SetConditions sets Conditions field to given value.


### GetNoDataBehavior

`func (o *OngoingMonitorAlertMonitorConfiguration) GetNoDataBehavior() string`

GetNoDataBehavior returns the NoDataBehavior field if non-nil, zero value otherwise.

### GetNoDataBehaviorOk

`func (o *OngoingMonitorAlertMonitorConfiguration) GetNoDataBehaviorOk() (*string, bool)`

GetNoDataBehaviorOk returns a tuple with the NoDataBehavior field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNoDataBehavior

`func (o *OngoingMonitorAlertMonitorConfiguration) SetNoDataBehavior(v string)`

SetNoDataBehavior sets NoDataBehavior field to given value.


### GetTimeframe

`func (o *OngoingMonitorAlertMonitorConfiguration) GetTimeframe() float32`

GetTimeframe returns the Timeframe field if non-nil, zero value otherwise.

### GetTimeframeOk

`func (o *OngoingMonitorAlertMonitorConfiguration) GetTimeframeOk() (*float32, bool)`

GetTimeframeOk returns a tuple with the Timeframe field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeframe

`func (o *OngoingMonitorAlertMonitorConfiguration) SetTimeframe(v float32)`

SetTimeframe sets Timeframe field to given value.


### GetGroupByFields

`func (o *OngoingMonitorAlertMonitorConfiguration) GetGroupByFields() []MonitorConfigurationMetricGroupByFieldsInner`

GetGroupByFields returns the GroupByFields field if non-nil, zero value otherwise.

### GetGroupByFieldsOk

`func (o *OngoingMonitorAlertMonitorConfiguration) GetGroupByFieldsOk() (*[]MonitorConfigurationMetricGroupByFieldsInner, bool)`

GetGroupByFieldsOk returns a tuple with the GroupByFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupByFields

`func (o *OngoingMonitorAlertMonitorConfiguration) SetGroupByFields(v []MonitorConfigurationMetricGroupByFieldsInner)`

SetGroupByFields sets GroupByFields field to given value.


### GetAggregationAlertLogic

`func (o *OngoingMonitorAlertMonitorConfiguration) GetAggregationAlertLogic() string`

GetAggregationAlertLogic returns the AggregationAlertLogic field if non-nil, zero value otherwise.

### GetAggregationAlertLogicOk

`func (o *OngoingMonitorAlertMonitorConfiguration) GetAggregationAlertLogicOk() (*string, bool)`

GetAggregationAlertLogicOk returns a tuple with the AggregationAlertLogic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAggregationAlertLogic

`func (o *OngoingMonitorAlertMonitorConfiguration) SetAggregationAlertLogic(v string)`

SetAggregationAlertLogic sets AggregationAlertLogic field to given value.


### GetProportionAlertThreshold

`func (o *OngoingMonitorAlertMonitorConfiguration) GetProportionAlertThreshold() int32`

GetProportionAlertThreshold returns the ProportionAlertThreshold field if non-nil, zero value otherwise.

### GetProportionAlertThresholdOk

`func (o *OngoingMonitorAlertMonitorConfiguration) GetProportionAlertThresholdOk() (*int32, bool)`

GetProportionAlertThresholdOk returns a tuple with the ProportionAlertThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProportionAlertThreshold

`func (o *OngoingMonitorAlertMonitorConfiguration) SetProportionAlertThreshold(v int32)`

SetProportionAlertThreshold sets ProportionAlertThreshold field to given value.

### HasProportionAlertThreshold

`func (o *OngoingMonitorAlertMonitorConfiguration) HasProportionAlertThreshold() bool`

HasProportionAlertThreshold returns a boolean if a field has been set.

### GetLinks

`func (o *OngoingMonitorAlertMonitorConfiguration) GetLinks() []MonitorLink`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *OngoingMonitorAlertMonitorConfiguration) GetLinksOk() (*[]MonitorLink, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *OngoingMonitorAlertMonitorConfiguration) SetLinks(v []MonitorLink)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *OngoingMonitorAlertMonitorConfiguration) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### GetConsecutiveWindows

`func (o *OngoingMonitorAlertMonitorConfiguration) GetConsecutiveWindows() int32`

GetConsecutiveWindows returns the ConsecutiveWindows field if non-nil, zero value otherwise.

### GetConsecutiveWindowsOk

`func (o *OngoingMonitorAlertMonitorConfiguration) GetConsecutiveWindowsOk() (*int32, bool)`

GetConsecutiveWindowsOk returns a tuple with the ConsecutiveWindows field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConsecutiveWindows

`func (o *OngoingMonitorAlertMonitorConfiguration) SetConsecutiveWindows(v int32)`

SetConsecutiveWindows sets ConsecutiveWindows field to given value.

### HasConsecutiveWindows

`func (o *OngoingMonitorAlertMonitorConfiguration) HasConsecutiveWindows() bool`

HasConsecutiveWindows returns a boolean if a field has been set.

### GetQueries

`func (o *OngoingMonitorAlertMonitorConfiguration) GetQueries() []MonitorAggregationQuery`

GetQueries returns the Queries field if non-nil, zero value otherwise.

### GetQueriesOk

`func (o *OngoingMonitorAlertMonitorConfiguration) GetQueriesOk() (*[]MonitorAggregationQuery, bool)`

GetQueriesOk returns a tuple with the Queries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueries

`func (o *OngoingMonitorAlertMonitorConfiguration) SetQueries(v []MonitorAggregationQuery)`

SetQueries sets Queries field to given value.


### GetQuery

`func (o *OngoingMonitorAlertMonitorConfiguration) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *OngoingMonitorAlertMonitorConfiguration) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *OngoingMonitorAlertMonitorConfiguration) SetQuery(v string)`

SetQuery sets Query field to given value.


### GetCondition

`func (o *OngoingMonitorAlertMonitorConfiguration) GetCondition() MonitorConfigurationAnomalyLogCondition`

GetCondition returns the Condition field if non-nil, zero value otherwise.

### GetConditionOk

`func (o *OngoingMonitorAlertMonitorConfiguration) GetConditionOk() (*MonitorConfigurationAnomalyLogCondition, bool)`

GetConditionOk returns a tuple with the Condition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCondition

`func (o *OngoingMonitorAlertMonitorConfiguration) SetCondition(v MonitorConfigurationAnomalyLogCondition)`

SetCondition sets Condition field to given value.


### GetWarnBeforeInDays

`func (o *OngoingMonitorAlertMonitorConfiguration) GetWarnBeforeInDays() int32`

GetWarnBeforeInDays returns the WarnBeforeInDays field if non-nil, zero value otherwise.

### GetWarnBeforeInDaysOk

`func (o *OngoingMonitorAlertMonitorConfiguration) GetWarnBeforeInDaysOk() (*int32, bool)`

GetWarnBeforeInDaysOk returns a tuple with the WarnBeforeInDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnBeforeInDays

`func (o *OngoingMonitorAlertMonitorConfiguration) SetWarnBeforeInDays(v int32)`

SetWarnBeforeInDays sets WarnBeforeInDays field to given value.


### GetCloudAccounts

`func (o *OngoingMonitorAlertMonitorConfiguration) GetCloudAccounts() []string`

GetCloudAccounts returns the CloudAccounts field if non-nil, zero value otherwise.

### GetCloudAccountsOk

`func (o *OngoingMonitorAlertMonitorConfiguration) GetCloudAccountsOk() (*[]string, bool)`

GetCloudAccountsOk returns a tuple with the CloudAccounts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudAccounts

`func (o *OngoingMonitorAlertMonitorConfiguration) SetCloudAccounts(v []string)`

SetCloudAccounts sets CloudAccounts field to given value.

### HasCloudAccounts

`func (o *OngoingMonitorAlertMonitorConfiguration) HasCloudAccounts() bool`

HasCloudAccounts returns a boolean if a field has been set.

### GetFilter

`func (o *OngoingMonitorAlertMonitorConfiguration) GetFilter() MonitorConfigurationFaultyDeploymentFilter`

GetFilter returns the Filter field if non-nil, zero value otherwise.

### GetFilterOk

`func (o *OngoingMonitorAlertMonitorConfiguration) GetFilterOk() (*MonitorConfigurationFaultyDeploymentFilter, bool)`

GetFilterOk returns a tuple with the Filter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilter

`func (o *OngoingMonitorAlertMonitorConfiguration) SetFilter(v MonitorConfigurationFaultyDeploymentFilter)`

SetFilter sets Filter field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


