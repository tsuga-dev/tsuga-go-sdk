# Alert

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | ID of the alert, the same from its start to its end. | 
**Status** | **string** | While the alert is open, its &#x60;startState&#x60;. Then &#x60;resolved&#x60; when the monitor recovered, or &#x60;ended&#x60; when the alert ended for another reason, given by &#x60;endReason&#x60;. | 
**StartState** | **string** | What started the alert: &#x60;alert&#x60; for a breached condition, &#x60;alert_no_data&#x60; for a monitor that stopped receiving data and is configured to alert on that. | 
**StartedAt** | **string** | Time the alert started. Use it as the anchor when building the time range of a query that investigates the alert. | 
**EndedAt** | Pointer to **string** | Time the alert ended. Omitted while the alert is open. | [optional] 
**EndReason** | Pointer to **string** | Why the alert ended. &#x60;expired&#x60; means it had no data for too long, and &#x60;superseded&#x60; that its group moved into or out of no data, which started a new alert. Omitted while the alert is open. | [optional] 
**SourceType** | **string** | Discriminator identifying an alert raised by a monitor. | 
**SourceId** | **string** | ID of the monitor that raised the alert, kept once the monitor is deleted. | 
**SourceName** | **string** | Name of the monitor when the alert started. | 
**MonitorType** | **string** | Type of the monitor. | 
**Priority** | **int32** | Priority of the monitor when the alert started. 1 is the highest. | 
**Owner** | **string** | ID of the team that owns the alert: the owner of the monitor while the alert is open, then the team that owned it when the alert ended. | 
**ClusterId** | Pointer to **string** | Cluster the alert was raised on. Omitted for alerts that are not scoped to a cluster. | [optional] 
**TriggeredBy** | [**[]map[string]AlertTriggeredByInnerValue**](map[string]AlertTriggeredByInnerValue.md) | Group-by dimension values of the groups that breached while the alert was open, one entry per group. Groups that recovered since are kept, so an entry is not proof that its group is still firing. For a monitor that alerts when all its groups breach, the groups that breached when the alert started. A long list is cut short. Empty when the monitor has no group-by. | 
**MonitorEditedSince** | **bool** | Whether an edit reset the state of the monitor after the alert started, in which case its current configuration may not be the one that raised the alert. &#x60;false&#x60; when the monitor is deleted or the caller cannot read it. | 
**Message** | Pointer to **string** | Notification message of the alert as markdown, with its variables resolved. It is built from the current message of the monitor, so it can differ from the message sent if the monitor was edited since, even when &#x60;monitorEditedSince&#x60; is &#x60;false&#x60;. Omitted when the monitor has no message, is deleted or cannot be read by the caller, and once the evaluation that started the alert is no longer kept. | [optional] 

## Methods

### NewAlert

`func NewAlert(id string, status string, startState string, startedAt string, sourceType string, sourceId string, sourceName string, monitorType string, priority int32, owner string, triggeredBy []map[string]AlertTriggeredByInnerValue, monitorEditedSince bool, ) *Alert`

NewAlert instantiates a new Alert object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAlertWithDefaults

`func NewAlertWithDefaults() *Alert`

NewAlertWithDefaults instantiates a new Alert object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Alert) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Alert) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Alert) SetId(v string)`

SetId sets Id field to given value.


### GetStatus

`func (o *Alert) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *Alert) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *Alert) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetStartState

`func (o *Alert) GetStartState() string`

GetStartState returns the StartState field if non-nil, zero value otherwise.

### GetStartStateOk

`func (o *Alert) GetStartStateOk() (*string, bool)`

GetStartStateOk returns a tuple with the StartState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartState

`func (o *Alert) SetStartState(v string)`

SetStartState sets StartState field to given value.


### GetStartedAt

`func (o *Alert) GetStartedAt() string`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *Alert) GetStartedAtOk() (*string, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *Alert) SetStartedAt(v string)`

SetStartedAt sets StartedAt field to given value.


### GetEndedAt

`func (o *Alert) GetEndedAt() string`

GetEndedAt returns the EndedAt field if non-nil, zero value otherwise.

### GetEndedAtOk

`func (o *Alert) GetEndedAtOk() (*string, bool)`

GetEndedAtOk returns a tuple with the EndedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndedAt

`func (o *Alert) SetEndedAt(v string)`

SetEndedAt sets EndedAt field to given value.

### HasEndedAt

`func (o *Alert) HasEndedAt() bool`

HasEndedAt returns a boolean if a field has been set.

### GetEndReason

`func (o *Alert) GetEndReason() string`

GetEndReason returns the EndReason field if non-nil, zero value otherwise.

### GetEndReasonOk

`func (o *Alert) GetEndReasonOk() (*string, bool)`

GetEndReasonOk returns a tuple with the EndReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndReason

`func (o *Alert) SetEndReason(v string)`

SetEndReason sets EndReason field to given value.

### HasEndReason

`func (o *Alert) HasEndReason() bool`

HasEndReason returns a boolean if a field has been set.

### GetSourceType

`func (o *Alert) GetSourceType() string`

GetSourceType returns the SourceType field if non-nil, zero value otherwise.

### GetSourceTypeOk

`func (o *Alert) GetSourceTypeOk() (*string, bool)`

GetSourceTypeOk returns a tuple with the SourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceType

`func (o *Alert) SetSourceType(v string)`

SetSourceType sets SourceType field to given value.


### GetSourceId

`func (o *Alert) GetSourceId() string`

GetSourceId returns the SourceId field if non-nil, zero value otherwise.

### GetSourceIdOk

`func (o *Alert) GetSourceIdOk() (*string, bool)`

GetSourceIdOk returns a tuple with the SourceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceId

`func (o *Alert) SetSourceId(v string)`

SetSourceId sets SourceId field to given value.


### GetSourceName

`func (o *Alert) GetSourceName() string`

GetSourceName returns the SourceName field if non-nil, zero value otherwise.

### GetSourceNameOk

`func (o *Alert) GetSourceNameOk() (*string, bool)`

GetSourceNameOk returns a tuple with the SourceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceName

`func (o *Alert) SetSourceName(v string)`

SetSourceName sets SourceName field to given value.


### GetMonitorType

`func (o *Alert) GetMonitorType() string`

GetMonitorType returns the MonitorType field if non-nil, zero value otherwise.

### GetMonitorTypeOk

`func (o *Alert) GetMonitorTypeOk() (*string, bool)`

GetMonitorTypeOk returns a tuple with the MonitorType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonitorType

`func (o *Alert) SetMonitorType(v string)`

SetMonitorType sets MonitorType field to given value.


### GetPriority

`func (o *Alert) GetPriority() int32`

GetPriority returns the Priority field if non-nil, zero value otherwise.

### GetPriorityOk

`func (o *Alert) GetPriorityOk() (*int32, bool)`

GetPriorityOk returns a tuple with the Priority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriority

`func (o *Alert) SetPriority(v int32)`

SetPriority sets Priority field to given value.


### GetOwner

`func (o *Alert) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *Alert) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *Alert) SetOwner(v string)`

SetOwner sets Owner field to given value.


### GetClusterId

`func (o *Alert) GetClusterId() string`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *Alert) GetClusterIdOk() (*string, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *Alert) SetClusterId(v string)`

SetClusterId sets ClusterId field to given value.

### HasClusterId

`func (o *Alert) HasClusterId() bool`

HasClusterId returns a boolean if a field has been set.

### GetTriggeredBy

`func (o *Alert) GetTriggeredBy() []map[string]AlertTriggeredByInnerValue`

GetTriggeredBy returns the TriggeredBy field if non-nil, zero value otherwise.

### GetTriggeredByOk

`func (o *Alert) GetTriggeredByOk() (*[]map[string]AlertTriggeredByInnerValue, bool)`

GetTriggeredByOk returns a tuple with the TriggeredBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriggeredBy

`func (o *Alert) SetTriggeredBy(v []map[string]AlertTriggeredByInnerValue)`

SetTriggeredBy sets TriggeredBy field to given value.


### GetMonitorEditedSince

`func (o *Alert) GetMonitorEditedSince() bool`

GetMonitorEditedSince returns the MonitorEditedSince field if non-nil, zero value otherwise.

### GetMonitorEditedSinceOk

`func (o *Alert) GetMonitorEditedSinceOk() (*bool, bool)`

GetMonitorEditedSinceOk returns a tuple with the MonitorEditedSince field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonitorEditedSince

`func (o *Alert) SetMonitorEditedSince(v bool)`

SetMonitorEditedSince sets MonitorEditedSince field to given value.


### GetMessage

`func (o *Alert) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *Alert) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *Alert) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *Alert) HasMessage() bool`

HasMessage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


