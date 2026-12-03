# \RetentionPoliciesAPI

All URIs are relative to *https://api.tsuga.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateRetentionPolicy**](RetentionPoliciesAPI.md#CreateRetentionPolicy) | **Post** /v1/retention-policies | 
[**DeleteRetentionPolicy**](RetentionPoliciesAPI.md#DeleteRetentionPolicy) | **Delete** /v1/retention-policies/{id} | 
[**GetRetentionPolicy**](RetentionPoliciesAPI.md#GetRetentionPolicy) | **Get** /v1/retention-policies/{id} | 
[**ListRetentionPolicies**](RetentionPoliciesAPI.md#ListRetentionPolicies) | **Get** /v1/retention-policies | 
[**UpdateRetentionPolicy**](RetentionPoliciesAPI.md#UpdateRetentionPolicy) | **Put** /v1/retention-policies/{id} | 



## CreateRetentionPolicy

> CreateRetentionPolicyResponse CreateRetentionPolicy(ctx).CreateRetentionPolicyRequest(createRetentionPolicyRequest).Execute()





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
	createRetentionPolicyRequest := *openapiclient.NewCreateRetentionPolicyRequest("DataSource_example", int32(123), false) // CreateRetentionPolicyRequest | Retention policy create or update request. Provide the telemetry signal, retention duration, enabled state, and optional environment or team scope. A team scope also requires an environment.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.RetentionPoliciesAPI.CreateRetentionPolicy(context.Background()).CreateRetentionPolicyRequest(createRetentionPolicyRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RetentionPoliciesAPI.CreateRetentionPolicy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateRetentionPolicy`: CreateRetentionPolicyResponse
	fmt.Fprintf(os.Stdout, "Response from `RetentionPoliciesAPI.CreateRetentionPolicy`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateRetentionPolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createRetentionPolicyRequest** | [**CreateRetentionPolicyRequest**](CreateRetentionPolicyRequest.md) | Retention policy create or update request. Provide the telemetry signal, retention duration, enabled state, and optional environment or team scope. A team scope also requires an environment. | 

### Return type

[**CreateRetentionPolicyResponse**](CreateRetentionPolicyResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteRetentionPolicy

> DeleteRetentionPolicyResponse DeleteRetentionPolicy(ctx, id).Execute()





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
	id := "id_example" // string | Identifier of the retention policy to delete. Use the `id` returned by retention policy list, create, or update responses.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.RetentionPoliciesAPI.DeleteRetentionPolicy(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RetentionPoliciesAPI.DeleteRetentionPolicy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteRetentionPolicy`: DeleteRetentionPolicyResponse
	fmt.Fprintf(os.Stdout, "Response from `RetentionPoliciesAPI.DeleteRetentionPolicy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the retention policy to delete. Use the &#x60;id&#x60; returned by retention policy list, create, or update responses. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteRetentionPolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DeleteRetentionPolicyResponse**](DeleteRetentionPolicyResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetRetentionPolicy

> GetRetentionPolicyResponse GetRetentionPolicy(ctx, id).Execute()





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
	id := "id_example" // string | Identifier of the retention policy to retrieve. Use the `id` returned by retention policy list or create responses.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.RetentionPoliciesAPI.GetRetentionPolicy(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RetentionPoliciesAPI.GetRetentionPolicy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetRetentionPolicy`: GetRetentionPolicyResponse
	fmt.Fprintf(os.Stdout, "Response from `RetentionPoliciesAPI.GetRetentionPolicy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the retention policy to retrieve. Use the &#x60;id&#x60; returned by retention policy list or create responses. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetRetentionPolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetRetentionPolicyResponse**](GetRetentionPolicyResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListRetentionPolicies

> ListRetentionPoliciesResponse ListRetentionPolicies(ctx).Execute()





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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.RetentionPoliciesAPI.ListRetentionPolicies(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RetentionPoliciesAPI.ListRetentionPolicies``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListRetentionPolicies`: ListRetentionPoliciesResponse
	fmt.Fprintf(os.Stdout, "Response from `RetentionPoliciesAPI.ListRetentionPolicies`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListRetentionPoliciesRequest struct via the builder pattern


### Return type

[**ListRetentionPoliciesResponse**](ListRetentionPoliciesResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateRetentionPolicy

> UpdateRetentionPolicyResponse UpdateRetentionPolicy(ctx, id).UpdateRetentionPolicyRequest(updateRetentionPolicyRequest).Execute()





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
	id := "id_example" // string | Identifier of the retention policy to update. Use the `id` returned by retention policy list, get, or create responses.
	updateRetentionPolicyRequest := *openapiclient.NewUpdateRetentionPolicyRequest("DataSource_example", int32(123), false) // UpdateRetentionPolicyRequest | Retention policy create or update request. Provide the telemetry signal, retention duration, enabled state, and optional environment or team scope. A team scope also requires an environment.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.RetentionPoliciesAPI.UpdateRetentionPolicy(context.Background(), id).UpdateRetentionPolicyRequest(updateRetentionPolicyRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RetentionPoliciesAPI.UpdateRetentionPolicy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateRetentionPolicy`: UpdateRetentionPolicyResponse
	fmt.Fprintf(os.Stdout, "Response from `RetentionPoliciesAPI.UpdateRetentionPolicy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the retention policy to update. Use the &#x60;id&#x60; returned by retention policy list, get, or create responses. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateRetentionPolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateRetentionPolicyRequest** | [**UpdateRetentionPolicyRequest**](UpdateRetentionPolicyRequest.md) | Retention policy create or update request. Provide the telemetry signal, retention duration, enabled state, and optional environment or team scope. A team scope also requires an environment. | 

### Return type

[**UpdateRetentionPolicyResponse**](UpdateRetentionPolicyResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

