# MonitorConfigurationPromql

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Threshold monitor over a PromQL query. | 
**Query** | **string** | PromQL query, evaluated at the end of each run&#39;s window like a Prometheus instant query: a range selector such as &#x60;[5m]&#x60; reads the 5 minutes ending there. The query must read at least one metric. Conditions compare the query&#39;s result to their threshold: put any math, such as &#x60;* 100&#x60; for a percentage, in the query. The query must aggregate (for example &#x60;sum by (service) (...)&#x60;): each series its top-level &#x60;by (...)&#x60; returns becomes a group with its own alert, so each &#x60;by&#x60; label must be one its series have, and a query without a top-level &#x60;by&#x60; must return a single series. A query that returns series no top-level &#x60;by&#x60; groups, such as &#x60;rate(metric[5m])&#x60;, &#x60;topk(5, metric)&#x60; or &#x60;sum without (pod) (metric)&#x60;, is refused with &#x60;400&#x60;: wrap it in &#x60;sum by (...)&#x60; or &#x60;sum(...)&#x60;. Put thresholds in &#x60;conditions&#x60;, not in the query: a top-level comparison such as &#x60;&gt; 1&#x60; drops the series that fail it, which then read as no data. | 
**Timeframe** | **float32** | Window, in minutes, of each evaluation, set from &#x60;query&#x60; on save: its longest range selector, such as &#x60;[1h]&#x60; for 60, rounded up to a minute, or 5 when it only has selectors without a range, which read their latest sample in the 5 minutes before the window end. | 
**ConsecutiveWindows** | Pointer to **int32** | Number of consecutive windows, each as long as the query&#39;s longest range (&#x60;timeframe&#x60; on read), that must all meet the conditions before the monitor alerts, per group. 1 or omitted checks a single window, ending at evaluation time. Above 1, the windows sit on whole multiples of that range counted from the Unix epoch: the runs between two multiples all check the same windows. A window that does not meet the conditions breaks the run. A window where the query returns no value for a group breaks the run under &#x60;noDataBehavior&#x60; &#x60;alert&#x60; or &#x60;resolve&#x60;, takes the previous window&#39;s result under &#x60;keep_last_status&#x60;, and counts as 0 under &#x60;consider_zero&#x60;. When every window is empty (with &#x60;keep_last_status&#x60;, when the oldest is empty and none breaks the run), &#x60;noDataBehavior&#x60; applies as for a single window. Above 1, &#x60;consecutiveWindows&#x60; × that range must not exceed 4320 minutes (3 days). | [optional] 
**Conditions** | [**[]MonitorConfigurationMetricConditionsInner**](MonitorConfigurationMetricConditionsInner.md) | Threshold conditions evaluated against query and formula results. All listed conditions must match for a non-grouped threshold monitor to alert. | 
**NoDataBehavior** | **string** | How the monitor updates state when the query returns no value for a group, or no rows at all. &#x60;alert&#x60; enters no-data alert state, &#x60;resolve&#x60; resolves, &#x60;keep_last_status&#x60; preserves the previous state, and &#x60;consider_zero&#x60; evaluates missing values as zero. | 
**Links** | Pointer to [**[]MonitorLink**](MonitorLink.md) | Custom links listed on the alert page of this monitor, after the links Tsuga derives from the monitor, in the order of the list. A request&#39;s first dashboard link sets the monitor&#39;s &#x60;dashboardId&#x60;, unless &#x60;dashboardId&#x60; sets a new dashboard, or keeps the current one (omitted or resent, not &#x60;null&#x60;) while the monitor has no link to it: see &#x60;dashboardId&#x60;. On update, omitting the list keeps the existing links, and &#x60;[]&#x60; removes them, except the link to the dashboard &#x60;dashboardId&#x60; sets or keeps in those two cases. | [optional] 

## Methods

### NewMonitorConfigurationPromql

`func NewMonitorConfigurationPromql(type_ string, query string, timeframe float32, conditions []MonitorConfigurationMetricConditionsInner, noDataBehavior string, ) *MonitorConfigurationPromql`

NewMonitorConfigurationPromql instantiates a new MonitorConfigurationPromql object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMonitorConfigurationPromqlWithDefaults

`func NewMonitorConfigurationPromqlWithDefaults() *MonitorConfigurationPromql`

NewMonitorConfigurationPromqlWithDefaults instantiates a new MonitorConfigurationPromql object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *MonitorConfigurationPromql) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *MonitorConfigurationPromql) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *MonitorConfigurationPromql) SetType(v string)`

SetType sets Type field to given value.


### GetQuery

`func (o *MonitorConfigurationPromql) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *MonitorConfigurationPromql) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *MonitorConfigurationPromql) SetQuery(v string)`

SetQuery sets Query field to given value.


### GetTimeframe

`func (o *MonitorConfigurationPromql) GetTimeframe() float32`

GetTimeframe returns the Timeframe field if non-nil, zero value otherwise.

### GetTimeframeOk

`func (o *MonitorConfigurationPromql) GetTimeframeOk() (*float32, bool)`

GetTimeframeOk returns a tuple with the Timeframe field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeframe

`func (o *MonitorConfigurationPromql) SetTimeframe(v float32)`

SetTimeframe sets Timeframe field to given value.


### GetConsecutiveWindows

`func (o *MonitorConfigurationPromql) GetConsecutiveWindows() int32`

GetConsecutiveWindows returns the ConsecutiveWindows field if non-nil, zero value otherwise.

### GetConsecutiveWindowsOk

`func (o *MonitorConfigurationPromql) GetConsecutiveWindowsOk() (*int32, bool)`

GetConsecutiveWindowsOk returns a tuple with the ConsecutiveWindows field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConsecutiveWindows

`func (o *MonitorConfigurationPromql) SetConsecutiveWindows(v int32)`

SetConsecutiveWindows sets ConsecutiveWindows field to given value.

### HasConsecutiveWindows

`func (o *MonitorConfigurationPromql) HasConsecutiveWindows() bool`

HasConsecutiveWindows returns a boolean if a field has been set.

### GetConditions

`func (o *MonitorConfigurationPromql) GetConditions() []MonitorConfigurationMetricConditionsInner`

GetConditions returns the Conditions field if non-nil, zero value otherwise.

### GetConditionsOk

`func (o *MonitorConfigurationPromql) GetConditionsOk() (*[]MonitorConfigurationMetricConditionsInner, bool)`

GetConditionsOk returns a tuple with the Conditions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConditions

`func (o *MonitorConfigurationPromql) SetConditions(v []MonitorConfigurationMetricConditionsInner)`

SetConditions sets Conditions field to given value.


### GetNoDataBehavior

`func (o *MonitorConfigurationPromql) GetNoDataBehavior() string`

GetNoDataBehavior returns the NoDataBehavior field if non-nil, zero value otherwise.

### GetNoDataBehaviorOk

`func (o *MonitorConfigurationPromql) GetNoDataBehaviorOk() (*string, bool)`

GetNoDataBehaviorOk returns a tuple with the NoDataBehavior field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNoDataBehavior

`func (o *MonitorConfigurationPromql) SetNoDataBehavior(v string)`

SetNoDataBehavior sets NoDataBehavior field to given value.


### GetLinks

`func (o *MonitorConfigurationPromql) GetLinks() []MonitorLink`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *MonitorConfigurationPromql) GetLinksOk() (*[]MonitorLink, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *MonitorConfigurationPromql) SetLinks(v []MonitorLink)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *MonitorConfigurationPromql) HasLinks() bool`

HasLinks returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


