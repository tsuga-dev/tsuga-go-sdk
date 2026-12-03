# SummarizeTraceResponseDataSpansInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | Pointer to [**SearchSpansResponseDataSpansInnerContext**](SearchSpansResponseDataSpansInnerContext.md) |  | [optional] 
**ParentSpanId** | Pointer to **string** | &#x60;span_id&#x60; of this span&#39;s parent within the same trace. Empty or absent for a root span. | [optional] 
**ResourceAttributes** | **map[string]interface{}** | OpenTelemetry resource attributes describing the process/host that emitted the span (e.g. &#x60;host.name&#x60;, &#x60;k8s.pod.name&#x60;), as a flat key-value map set by the instrumented service or its SDK. | 
**SpanAttributes** | Pointer to **map[string]interface{}** | OpenTelemetry span attributes describing this operation (e.g. HTTP method, DB statement), as a flat key-value map set by the instrumented code or auto-instrumentation. Absent on spans that keep their span attributes at the top level, next to the fields listed here. | [optional] 
**Duration** | **float32** | Span duration in milliseconds, derived from the nanosecond &#x60;start_time&#x60; and &#x60;end_time&#x60; values. | 
**DurationNs** | **string** | Span duration in nanoseconds, encoded as a string to preserve precision. | 
**StartTime** | **string** | Span start time as a Unix epoch timestamp in nanoseconds, encoded as a string to preserve precision. | 
**EndTime** | **string** | Span end time as a Unix epoch timestamp in nanoseconds, encoded as a string to preserve precision. | 
**Error** | Pointer to [**SearchSpansResponseDataSpansInnerError**](SearchSpansResponseDataSpansInnerError.md) |  | [optional] 
**Events** | Pointer to [**[]SearchSpansResponseDataSpansInnerEventsInner**](SearchSpansResponseDataSpansInnerEventsInner.md) | Events recorded on the span. | [optional] 
**Links** | Pointer to **[]map[string]interface{}** | OpenTelemetry span links to related spans, possibly in other traces. | [optional] 
**SpanId** | **string** | Unique span ID within the trace. | 
**Span** | [**SearchSpansResponseDataSpansInnerSpan**](SearchSpansResponseDataSpansInnerSpan.md) |  | 
**StatusCode** | Pointer to **string** | OpenTelemetry span status set by the instrumented code: &#x60;unset&#x60; (default, no explicit status), &#x60;ok&#x60;, or &#x60;error&#x60;. Absent if the source span never set a status. | [optional] 
**TraceId** | **string** | Trace ID shared by all spans in the trace. | 
**ResourceId** | Pointer to **string** | Key into the response &#x60;resources&#x60; map holding the resource context (host, cloud, process, SDK) hoisted off this span. &#x60;context&#x60; keeps &#x60;service&#x60; and &#x60;env&#x60; inline. A span attribute named &#x60;resource_id&#x60; is replaced by this key. | [optional] 

## Methods

### NewSummarizeTraceResponseDataSpansInner

`func NewSummarizeTraceResponseDataSpansInner(resourceAttributes map[string]interface{}, duration float32, durationNs string, startTime string, endTime string, spanId string, span SearchSpansResponseDataSpansInnerSpan, traceId string, ) *SummarizeTraceResponseDataSpansInner`

NewSummarizeTraceResponseDataSpansInner instantiates a new SummarizeTraceResponseDataSpansInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSummarizeTraceResponseDataSpansInnerWithDefaults

`func NewSummarizeTraceResponseDataSpansInnerWithDefaults() *SummarizeTraceResponseDataSpansInner`

NewSummarizeTraceResponseDataSpansInnerWithDefaults instantiates a new SummarizeTraceResponseDataSpansInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *SummarizeTraceResponseDataSpansInner) GetContext() SearchSpansResponseDataSpansInnerContext`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *SummarizeTraceResponseDataSpansInner) GetContextOk() (*SearchSpansResponseDataSpansInnerContext, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *SummarizeTraceResponseDataSpansInner) SetContext(v SearchSpansResponseDataSpansInnerContext)`

SetContext sets Context field to given value.

### HasContext

`func (o *SummarizeTraceResponseDataSpansInner) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetParentSpanId

`func (o *SummarizeTraceResponseDataSpansInner) GetParentSpanId() string`

GetParentSpanId returns the ParentSpanId field if non-nil, zero value otherwise.

### GetParentSpanIdOk

`func (o *SummarizeTraceResponseDataSpansInner) GetParentSpanIdOk() (*string, bool)`

GetParentSpanIdOk returns a tuple with the ParentSpanId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentSpanId

`func (o *SummarizeTraceResponseDataSpansInner) SetParentSpanId(v string)`

SetParentSpanId sets ParentSpanId field to given value.

### HasParentSpanId

`func (o *SummarizeTraceResponseDataSpansInner) HasParentSpanId() bool`

HasParentSpanId returns a boolean if a field has been set.

### GetResourceAttributes

`func (o *SummarizeTraceResponseDataSpansInner) GetResourceAttributes() map[string]interface{}`

GetResourceAttributes returns the ResourceAttributes field if non-nil, zero value otherwise.

### GetResourceAttributesOk

`func (o *SummarizeTraceResponseDataSpansInner) GetResourceAttributesOk() (*map[string]interface{}, bool)`

GetResourceAttributesOk returns a tuple with the ResourceAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceAttributes

`func (o *SummarizeTraceResponseDataSpansInner) SetResourceAttributes(v map[string]interface{})`

SetResourceAttributes sets ResourceAttributes field to given value.


### GetSpanAttributes

`func (o *SummarizeTraceResponseDataSpansInner) GetSpanAttributes() map[string]interface{}`

GetSpanAttributes returns the SpanAttributes field if non-nil, zero value otherwise.

### GetSpanAttributesOk

`func (o *SummarizeTraceResponseDataSpansInner) GetSpanAttributesOk() (*map[string]interface{}, bool)`

GetSpanAttributesOk returns a tuple with the SpanAttributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpanAttributes

`func (o *SummarizeTraceResponseDataSpansInner) SetSpanAttributes(v map[string]interface{})`

SetSpanAttributes sets SpanAttributes field to given value.

### HasSpanAttributes

`func (o *SummarizeTraceResponseDataSpansInner) HasSpanAttributes() bool`

HasSpanAttributes returns a boolean if a field has been set.

### GetDuration

`func (o *SummarizeTraceResponseDataSpansInner) GetDuration() float32`

GetDuration returns the Duration field if non-nil, zero value otherwise.

### GetDurationOk

`func (o *SummarizeTraceResponseDataSpansInner) GetDurationOk() (*float32, bool)`

GetDurationOk returns a tuple with the Duration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDuration

`func (o *SummarizeTraceResponseDataSpansInner) SetDuration(v float32)`

SetDuration sets Duration field to given value.


### GetDurationNs

`func (o *SummarizeTraceResponseDataSpansInner) GetDurationNs() string`

GetDurationNs returns the DurationNs field if non-nil, zero value otherwise.

### GetDurationNsOk

`func (o *SummarizeTraceResponseDataSpansInner) GetDurationNsOk() (*string, bool)`

GetDurationNsOk returns a tuple with the DurationNs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationNs

`func (o *SummarizeTraceResponseDataSpansInner) SetDurationNs(v string)`

SetDurationNs sets DurationNs field to given value.


### GetStartTime

`func (o *SummarizeTraceResponseDataSpansInner) GetStartTime() string`

GetStartTime returns the StartTime field if non-nil, zero value otherwise.

### GetStartTimeOk

`func (o *SummarizeTraceResponseDataSpansInner) GetStartTimeOk() (*string, bool)`

GetStartTimeOk returns a tuple with the StartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartTime

`func (o *SummarizeTraceResponseDataSpansInner) SetStartTime(v string)`

SetStartTime sets StartTime field to given value.


### GetEndTime

`func (o *SummarizeTraceResponseDataSpansInner) GetEndTime() string`

GetEndTime returns the EndTime field if non-nil, zero value otherwise.

### GetEndTimeOk

`func (o *SummarizeTraceResponseDataSpansInner) GetEndTimeOk() (*string, bool)`

GetEndTimeOk returns a tuple with the EndTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndTime

`func (o *SummarizeTraceResponseDataSpansInner) SetEndTime(v string)`

SetEndTime sets EndTime field to given value.


### GetError

`func (o *SummarizeTraceResponseDataSpansInner) GetError() SearchSpansResponseDataSpansInnerError`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *SummarizeTraceResponseDataSpansInner) GetErrorOk() (*SearchSpansResponseDataSpansInnerError, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *SummarizeTraceResponseDataSpansInner) SetError(v SearchSpansResponseDataSpansInnerError)`

SetError sets Error field to given value.

### HasError

`func (o *SummarizeTraceResponseDataSpansInner) HasError() bool`

HasError returns a boolean if a field has been set.

### GetEvents

`func (o *SummarizeTraceResponseDataSpansInner) GetEvents() []SearchSpansResponseDataSpansInnerEventsInner`

GetEvents returns the Events field if non-nil, zero value otherwise.

### GetEventsOk

`func (o *SummarizeTraceResponseDataSpansInner) GetEventsOk() (*[]SearchSpansResponseDataSpansInnerEventsInner, bool)`

GetEventsOk returns a tuple with the Events field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvents

`func (o *SummarizeTraceResponseDataSpansInner) SetEvents(v []SearchSpansResponseDataSpansInnerEventsInner)`

SetEvents sets Events field to given value.

### HasEvents

`func (o *SummarizeTraceResponseDataSpansInner) HasEvents() bool`

HasEvents returns a boolean if a field has been set.

### GetLinks

`func (o *SummarizeTraceResponseDataSpansInner) GetLinks() []map[string]interface{}`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *SummarizeTraceResponseDataSpansInner) GetLinksOk() (*[]map[string]interface{}, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *SummarizeTraceResponseDataSpansInner) SetLinks(v []map[string]interface{})`

SetLinks sets Links field to given value.

### HasLinks

`func (o *SummarizeTraceResponseDataSpansInner) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### GetSpanId

`func (o *SummarizeTraceResponseDataSpansInner) GetSpanId() string`

GetSpanId returns the SpanId field if non-nil, zero value otherwise.

### GetSpanIdOk

`func (o *SummarizeTraceResponseDataSpansInner) GetSpanIdOk() (*string, bool)`

GetSpanIdOk returns a tuple with the SpanId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpanId

`func (o *SummarizeTraceResponseDataSpansInner) SetSpanId(v string)`

SetSpanId sets SpanId field to given value.


### GetSpan

`func (o *SummarizeTraceResponseDataSpansInner) GetSpan() SearchSpansResponseDataSpansInnerSpan`

GetSpan returns the Span field if non-nil, zero value otherwise.

### GetSpanOk

`func (o *SummarizeTraceResponseDataSpansInner) GetSpanOk() (*SearchSpansResponseDataSpansInnerSpan, bool)`

GetSpanOk returns a tuple with the Span field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpan

`func (o *SummarizeTraceResponseDataSpansInner) SetSpan(v SearchSpansResponseDataSpansInnerSpan)`

SetSpan sets Span field to given value.


### GetStatusCode

`func (o *SummarizeTraceResponseDataSpansInner) GetStatusCode() string`

GetStatusCode returns the StatusCode field if non-nil, zero value otherwise.

### GetStatusCodeOk

`func (o *SummarizeTraceResponseDataSpansInner) GetStatusCodeOk() (*string, bool)`

GetStatusCodeOk returns a tuple with the StatusCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusCode

`func (o *SummarizeTraceResponseDataSpansInner) SetStatusCode(v string)`

SetStatusCode sets StatusCode field to given value.

### HasStatusCode

`func (o *SummarizeTraceResponseDataSpansInner) HasStatusCode() bool`

HasStatusCode returns a boolean if a field has been set.

### GetTraceId

`func (o *SummarizeTraceResponseDataSpansInner) GetTraceId() string`

GetTraceId returns the TraceId field if non-nil, zero value otherwise.

### GetTraceIdOk

`func (o *SummarizeTraceResponseDataSpansInner) GetTraceIdOk() (*string, bool)`

GetTraceIdOk returns a tuple with the TraceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTraceId

`func (o *SummarizeTraceResponseDataSpansInner) SetTraceId(v string)`

SetTraceId sets TraceId field to given value.


### GetResourceId

`func (o *SummarizeTraceResponseDataSpansInner) GetResourceId() string`

GetResourceId returns the ResourceId field if non-nil, zero value otherwise.

### GetResourceIdOk

`func (o *SummarizeTraceResponseDataSpansInner) GetResourceIdOk() (*string, bool)`

GetResourceIdOk returns a tuple with the ResourceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceId

`func (o *SummarizeTraceResponseDataSpansInner) SetResourceId(v string)`

SetResourceId sets ResourceId field to given value.

### HasResourceId

`func (o *SummarizeTraceResponseDataSpansInner) HasResourceId() bool`

HasResourceId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


