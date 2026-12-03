# SearchSpansResponseDataSpansInnerError

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | Pointer to **string** | OpenTelemetry span status description set by the instrumentation, such as the exception message. Absent when the instrumentation recorded no description. | [optional] 

## Methods

### NewSearchSpansResponseDataSpansInnerError

`func NewSearchSpansResponseDataSpansInnerError() *SearchSpansResponseDataSpansInnerError`

NewSearchSpansResponseDataSpansInnerError instantiates a new SearchSpansResponseDataSpansInnerError object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSearchSpansResponseDataSpansInnerErrorWithDefaults

`func NewSearchSpansResponseDataSpansInnerErrorWithDefaults() *SearchSpansResponseDataSpansInnerError`

NewSearchSpansResponseDataSpansInnerErrorWithDefaults instantiates a new SearchSpansResponseDataSpansInnerError object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *SearchSpansResponseDataSpansInnerError) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *SearchSpansResponseDataSpansInnerError) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *SearchSpansResponseDataSpansInnerError) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *SearchSpansResponseDataSpansInnerError) HasMessage() bool`

HasMessage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


