# \MonitorsAPI

All URIs are relative to *https://api.tsuga.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateMonitor**](MonitorsAPI.md#CreateMonitor) | **Post** /v1/monitors | 
[**DeleteMonitor**](MonitorsAPI.md#DeleteMonitor) | **Delete** /v1/monitors/{id} | 
[**GetMonitor**](MonitorsAPI.md#GetMonitor) | **Get** /v1/monitors/{id} | 
[**QueryMonitors**](MonitorsAPI.md#QueryMonitors) | **Post** /v1/monitors/query | 
[**UpdateMonitor**](MonitorsAPI.md#UpdateMonitor) | **Put** /v1/monitors/{id} | 



## CreateMonitor

> CreateMonitorResponse CreateMonitor(ctx).CreateMonitorRequest(createMonitorRequest).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/tsuga-dev/tsuga-go-sdk"
)

func main() {
	createMonitorRequest := *openapiclient.NewCreateMonitorRequest("Name_example", openapiclient.updateMonitor_request_configuration{InputMonitorConfigurationAnomalyLog: openapiclient.NewInputMonitorConfigurationAnomalyLog("Type_example", *openapiclient.NewInputMonitorConfigurationAnomalyLogCondition("Formula_example"), "NoDataBehavior_example", int32(123), []openapiclient.InputMonitorConfigurationMetricGroupByFieldsInner{*openapiclient.NewInputMonitorConfigurationMetricGroupByFieldsInner([]string{"Fields_example"}, float32(123))}, []openapiclient.InputMonitorAggregationQuery{*openapiclient.NewInputMonitorAggregationQuery(openapiclient.InputAggregate{InputAggregateAverage: openapiclient.NewInputAggregateAverage("Type_example", "Field_example")}, "Filter_example")})}, int32(123), "Owner_example", "Permissions_example") // CreateMonitorRequest | Monitor creation request. Provide ownership, data access, alert configuration, priority, tags, and optional dashboard or cluster scope.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MonitorsAPI.CreateMonitor(context.Background()).CreateMonitorRequest(createMonitorRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MonitorsAPI.CreateMonitor``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateMonitor`: CreateMonitorResponse
	fmt.Fprintf(os.Stdout, "Response from `MonitorsAPI.CreateMonitor`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateMonitorRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createMonitorRequest** | [**CreateMonitorRequest**](CreateMonitorRequest.md) | Monitor creation request. Provide ownership, data access, alert configuration, priority, tags, and optional dashboard or cluster scope. | 

### Return type

[**CreateMonitorResponse**](CreateMonitorResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteMonitor

> DeleteMonitorResponse DeleteMonitor(ctx, id).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/tsuga-dev/tsuga-go-sdk"
)

func main() {
	id := "id_example" // string | Identifier of the saved monitor to delete. Use the `id` returned by monitor query, create, or update responses.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MonitorsAPI.DeleteMonitor(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MonitorsAPI.DeleteMonitor``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteMonitor`: DeleteMonitorResponse
	fmt.Fprintf(os.Stdout, "Response from `MonitorsAPI.DeleteMonitor`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the saved monitor to delete. Use the &#x60;id&#x60; returned by monitor query, create, or update responses. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteMonitorRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DeleteMonitorResponse**](DeleteMonitorResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMonitor

> GetMonitorResponse GetMonitor(ctx, id).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/tsuga-dev/tsuga-go-sdk"
)

func main() {
	id := "id_example" // string | Monitor ID returned by monitor query, create, or update operations.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MonitorsAPI.GetMonitor(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MonitorsAPI.GetMonitor``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMonitor`: GetMonitorResponse
	fmt.Fprintf(os.Stdout, "Response from `MonitorsAPI.GetMonitor`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Monitor ID returned by monitor query, create, or update operations. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMonitorRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetMonitorResponse**](GetMonitorResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## QueryMonitors

> QueryMonitorsResponse QueryMonitors(ctx).QueryMonitorsRequest(queryMonitorsRequest).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/tsuga-dev/tsuga-go-sdk"
)

func main() {
	queryMonitorsRequest := *openapiclient.NewQueryMonitorsRequest() // QueryMonitorsRequest | Monitor query request. Use filters, sorting, limit, and offset to page through visible monitors.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MonitorsAPI.QueryMonitors(context.Background()).QueryMonitorsRequest(queryMonitorsRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MonitorsAPI.QueryMonitors``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `QueryMonitors`: QueryMonitorsResponse
	fmt.Fprintf(os.Stdout, "Response from `MonitorsAPI.QueryMonitors`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiQueryMonitorsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **queryMonitorsRequest** | [**QueryMonitorsRequest**](QueryMonitorsRequest.md) | Monitor query request. Use filters, sorting, limit, and offset to page through visible monitors. | 

### Return type

[**QueryMonitorsResponse**](QueryMonitorsResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateMonitor

> UpdateMonitorResponse UpdateMonitor(ctx, id).UpdateMonitorRequest(updateMonitorRequest).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/tsuga-dev/tsuga-go-sdk"
)

func main() {
	id := "id_example" // string | Identifier of the saved monitor to update. Use the `id` returned by monitor query or create responses.
	updateMonitorRequest := *openapiclient.NewUpdateMonitorRequest("Name_example", openapiclient.updateMonitor_request_configuration{InputMonitorConfigurationAnomalyLog: openapiclient.NewInputMonitorConfigurationAnomalyLog("Type_example", *openapiclient.NewInputMonitorConfigurationAnomalyLogCondition("Formula_example"), "NoDataBehavior_example", int32(123), []openapiclient.InputMonitorConfigurationMetricGroupByFieldsInner{*openapiclient.NewInputMonitorConfigurationMetricGroupByFieldsInner([]string{"Fields_example"}, float32(123))}, []openapiclient.InputMonitorAggregationQuery{*openapiclient.NewInputMonitorAggregationQuery(openapiclient.InputAggregate{InputAggregateAverage: openapiclient.NewInputAggregateAverage("Type_example", "Field_example")}, "Filter_example")})}, int32(123), "Owner_example", "Permissions_example") // UpdateMonitorRequest | Monitor update request. Required fields and the submitted configuration are overwritten, except `configuration.links`: omitting it keeps the stored links. Omitted `message`, `tags`, `clusterIds`, `pauseUntil`, and `folderId` keep their existing values. `dashboardId` and `configuration.links` together set the monitor's dashboard. See [Monitors](/documentation/alert/monitors/index#manage-monitors-outside-the-app).

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MonitorsAPI.UpdateMonitor(context.Background(), id).UpdateMonitorRequest(updateMonitorRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MonitorsAPI.UpdateMonitor``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateMonitor`: UpdateMonitorResponse
	fmt.Fprintf(os.Stdout, "Response from `MonitorsAPI.UpdateMonitor`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the saved monitor to update. Use the &#x60;id&#x60; returned by monitor query or create responses. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateMonitorRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateMonitorRequest** | [**UpdateMonitorRequest**](UpdateMonitorRequest.md) | Monitor update request. Required fields and the submitted configuration are overwritten, except &#x60;configuration.links&#x60;: omitting it keeps the stored links. Omitted &#x60;message&#x60;, &#x60;tags&#x60;, &#x60;clusterIds&#x60;, &#x60;pauseUntil&#x60;, and &#x60;folderId&#x60; keep their existing values. &#x60;dashboardId&#x60; and &#x60;configuration.links&#x60; together set the monitor&#39;s dashboard. See [Monitors](/documentation/alert/monitors/index#manage-monitors-outside-the-app). | 

### Return type

[**UpdateMonitorResponse**](UpdateMonitorResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

