# \IssuesAPI

All URIs are relative to *https://api.tsuga.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetIssue**](IssuesAPI.md#GetIssue) | **Get** /v1/issues/{id} | 
[**QueryIssues**](IssuesAPI.md#QueryIssues) | **Post** /v1/issues/query | 
[**UpdateIssue**](IssuesAPI.md#UpdateIssue) | **Patch** /v1/issues/{id} | 



## GetIssue

> GetIssueResponse GetIssue(ctx, id).From(from).To(to).ClusterId(clusterId).Execute()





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
	from := int64(1704067200) // int64 | Start of the query window as a Unix timestamp in seconds
	to := int64(1704070800) // int64 | End of the query window as a Unix timestamp in seconds
	id := "id_example" // string | Identifier of the issue. Issue identifiers are unique within a cluster only: send the `clusterId` the issue was listed from.
	clusterId := "clusterId_example" // string | Telemetry cluster that stores the issues. Required when the organization has multiple clusters; omit only for single-cluster organizations. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.IssuesAPI.GetIssue(context.Background(), id).From(from).To(to).ClusterId(clusterId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `IssuesAPI.GetIssue``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetIssue`: GetIssueResponse
	fmt.Fprintf(os.Stdout, "Response from `IssuesAPI.GetIssue`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the issue. Issue identifiers are unique within a cluster only: send the &#x60;clusterId&#x60; the issue was listed from. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetIssueRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **int64** | Start of the query window as a Unix timestamp in seconds | 
 **to** | **int64** | End of the query window as a Unix timestamp in seconds | 

 **clusterId** | **string** | Telemetry cluster that stores the issues. Required when the organization has multiple clusters; omit only for single-cluster organizations. | 

### Return type

[**GetIssueResponse**](GetIssueResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## QueryIssues

> QueryIssuesResponse QueryIssues(ctx).QueryIssuesRequest(queryIssuesRequest).Execute()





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
	queryIssuesRequest := *openapiclient.NewQueryIssuesRequest(int64(123), int64(123)) // QueryIssuesRequest | Issue query request. Lists the issues with exceptions in the period, and pages through them with `limit` and `offset`.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.IssuesAPI.QueryIssues(context.Background()).QueryIssuesRequest(queryIssuesRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `IssuesAPI.QueryIssues``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `QueryIssues`: QueryIssuesResponse
	fmt.Fprintf(os.Stdout, "Response from `IssuesAPI.QueryIssues`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiQueryIssuesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **queryIssuesRequest** | [**QueryIssuesRequest**](QueryIssuesRequest.md) | Issue query request. Lists the issues with exceptions in the period, and pages through them with &#x60;limit&#x60; and &#x60;offset&#x60;. | 

### Return type

[**QueryIssuesResponse**](QueryIssuesResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateIssue

> UpdateIssueResponse UpdateIssue(ctx, id).UpdateIssueRequest(updateIssueRequest).ClusterId(clusterId).Execute()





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
	id := "id_example" // string | Identifier of the issue. Issue identifiers are unique within a cluster only: send the `clusterId` the issue was listed from.
	updateIssueRequest := *openapiclient.NewUpdateIssueRequest("State_example") // UpdateIssueRequest | Issue update request.
	clusterId := "clusterId_example" // string | Telemetry cluster that stores the issues. Required when the organization has multiple clusters; omit only for single-cluster organizations. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.IssuesAPI.UpdateIssue(context.Background(), id).UpdateIssueRequest(updateIssueRequest).ClusterId(clusterId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `IssuesAPI.UpdateIssue``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateIssue`: UpdateIssueResponse
	fmt.Fprintf(os.Stdout, "Response from `IssuesAPI.UpdateIssue`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the issue. Issue identifiers are unique within a cluster only: send the &#x60;clusterId&#x60; the issue was listed from. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateIssueRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateIssueRequest** | [**UpdateIssueRequest**](UpdateIssueRequest.md) | Issue update request. | 
 **clusterId** | **string** | Telemetry cluster that stores the issues. Required when the organization has multiple clusters; omit only for single-cluster organizations. | 

### Return type

[**UpdateIssueResponse**](UpdateIssueResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

