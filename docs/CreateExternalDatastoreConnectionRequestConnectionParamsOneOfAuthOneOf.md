# CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**ProjectId** | **string** | ID of the Google Cloud project that holds the BigQuery datasets. | 
**WorkloadIdentityCredentialFile** | **string** | Content of the workload identity federation credential configuration file downloaded from Google Cloud, as JSON text. It holds no secret. | 

## Methods

### NewCreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf

`func NewCreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf(type_ string, projectId string, workloadIdentityCredentialFile string, ) *CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf`

NewCreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf instantiates a new CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOfWithDefaults

`func NewCreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOfWithDefaults() *CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf`

NewCreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOfWithDefaults instantiates a new CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf) SetType(v string)`

SetType sets Type field to given value.


### GetProjectId

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetWorkloadIdentityCredentialFile

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf) GetWorkloadIdentityCredentialFile() string`

GetWorkloadIdentityCredentialFile returns the WorkloadIdentityCredentialFile field if non-nil, zero value otherwise.

### GetWorkloadIdentityCredentialFileOk

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf) GetWorkloadIdentityCredentialFileOk() (*string, bool)`

GetWorkloadIdentityCredentialFileOk returns a tuple with the WorkloadIdentityCredentialFile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkloadIdentityCredentialFile

`func (o *CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf) SetWorkloadIdentityCredentialFile(v string)`

SetWorkloadIdentityCredentialFile sets WorkloadIdentityCredentialFile field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


