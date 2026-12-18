# GraphVisualizationGroup

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Full-width header that groups the widgets referencing it through &#x60;groupId&#x60;. Its name is the widget &#x60;name&#x60;. | 
**GroupColor** | Pointer to **string** | Background color of the group, from the note palette. Omit it for the default gray. | [optional] 

## Methods

### NewGraphVisualizationGroup

`func NewGraphVisualizationGroup(type_ string, ) *GraphVisualizationGroup`

NewGraphVisualizationGroup instantiates a new GraphVisualizationGroup object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGraphVisualizationGroupWithDefaults

`func NewGraphVisualizationGroupWithDefaults() *GraphVisualizationGroup`

NewGraphVisualizationGroupWithDefaults instantiates a new GraphVisualizationGroup object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *GraphVisualizationGroup) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *GraphVisualizationGroup) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *GraphVisualizationGroup) SetType(v string)`

SetType sets Type field to given value.


### GetGroupColor

`func (o *GraphVisualizationGroup) GetGroupColor() string`

GetGroupColor returns the GroupColor field if non-nil, zero value otherwise.

### GetGroupColorOk

`func (o *GraphVisualizationGroup) GetGroupColorOk() (*string, bool)`

GetGroupColorOk returns a tuple with the GroupColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupColor

`func (o *GraphVisualizationGroup) SetGroupColor(v string)`

SetGroupColor sets GroupColor field to given value.

### HasGroupColor

`func (o *GraphVisualizationGroup) HasGroupColor() bool`

HasGroupColor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


