# GetMetricAssetsUsageResponseDataAssetsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Kind of asset referencing the metric. | 
**Id** | **string** | Dashboard, monitor or SLO ID for the asset that queries this metric. | 
**Name** | **string** | Display name of the referencing dashboard, monitor or SLO. | 
**Owner** | **string** | Team ID that owns the referencing dashboard, monitor or SLO. | 

## Methods

### NewGetMetricAssetsUsageResponseDataAssetsInner

`func NewGetMetricAssetsUsageResponseDataAssetsInner(type_ string, id string, name string, owner string, ) *GetMetricAssetsUsageResponseDataAssetsInner`

NewGetMetricAssetsUsageResponseDataAssetsInner instantiates a new GetMetricAssetsUsageResponseDataAssetsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetMetricAssetsUsageResponseDataAssetsInnerWithDefaults

`func NewGetMetricAssetsUsageResponseDataAssetsInnerWithDefaults() *GetMetricAssetsUsageResponseDataAssetsInner`

NewGetMetricAssetsUsageResponseDataAssetsInnerWithDefaults instantiates a new GetMetricAssetsUsageResponseDataAssetsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *GetMetricAssetsUsageResponseDataAssetsInner) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *GetMetricAssetsUsageResponseDataAssetsInner) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *GetMetricAssetsUsageResponseDataAssetsInner) SetType(v string)`

SetType sets Type field to given value.


### GetId

`func (o *GetMetricAssetsUsageResponseDataAssetsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetMetricAssetsUsageResponseDataAssetsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetMetricAssetsUsageResponseDataAssetsInner) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *GetMetricAssetsUsageResponseDataAssetsInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetMetricAssetsUsageResponseDataAssetsInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetMetricAssetsUsageResponseDataAssetsInner) SetName(v string)`

SetName sets Name field to given value.


### GetOwner

`func (o *GetMetricAssetsUsageResponseDataAssetsInner) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *GetMetricAssetsUsageResponseDataAssetsInner) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *GetMetricAssetsUsageResponseDataAssetsInner) SetOwner(v string)`

SetOwner sets Owner field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


