# GetIssueResponseDataIssueFingerprints

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Logs** | **[]string** | As written in &#x60;__tsuga_metadata__.error.fingerprint&#x60; on its logs | 
**Rum** | **[]string** | As written in &#x60;exceptions.__tsuga_metadata__.error.fingerprint&#x60; on its RUM events | 

## Methods

### NewGetIssueResponseDataIssueFingerprints

`func NewGetIssueResponseDataIssueFingerprints(logs []string, rum []string, ) *GetIssueResponseDataIssueFingerprints`

NewGetIssueResponseDataIssueFingerprints instantiates a new GetIssueResponseDataIssueFingerprints object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetIssueResponseDataIssueFingerprintsWithDefaults

`func NewGetIssueResponseDataIssueFingerprintsWithDefaults() *GetIssueResponseDataIssueFingerprints`

NewGetIssueResponseDataIssueFingerprintsWithDefaults instantiates a new GetIssueResponseDataIssueFingerprints object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLogs

`func (o *GetIssueResponseDataIssueFingerprints) GetLogs() []string`

GetLogs returns the Logs field if non-nil, zero value otherwise.

### GetLogsOk

`func (o *GetIssueResponseDataIssueFingerprints) GetLogsOk() (*[]string, bool)`

GetLogsOk returns a tuple with the Logs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogs

`func (o *GetIssueResponseDataIssueFingerprints) SetLogs(v []string)`

SetLogs sets Logs field to given value.


### GetRum

`func (o *GetIssueResponseDataIssueFingerprints) GetRum() []string`

GetRum returns the Rum field if non-nil, zero value otherwise.

### GetRumOk

`func (o *GetIssueResponseDataIssueFingerprints) GetRumOk() (*[]string, bool)`

GetRumOk returns a tuple with the Rum field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRum

`func (o *GetIssueResponseDataIssueFingerprints) SetRum(v []string)`

SetRum sets Rum field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


