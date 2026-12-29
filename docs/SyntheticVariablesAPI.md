# \SyntheticVariablesAPI

All URIs are relative to *https://api.tsuga.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateSyntheticVariable**](SyntheticVariablesAPI.md#CreateSyntheticVariable) | **Post** /v1/synthetic-variables | 
[**DeleteSyntheticVariable**](SyntheticVariablesAPI.md#DeleteSyntheticVariable) | **Delete** /v1/synthetic-variables/{id} | 
[**GetSyntheticVariable**](SyntheticVariablesAPI.md#GetSyntheticVariable) | **Get** /v1/synthetic-variables/{id} | 
[**QuerySyntheticVariables**](SyntheticVariablesAPI.md#QuerySyntheticVariables) | **Post** /v1/synthetic-variables/query | 
[**UpdateSyntheticVariable**](SyntheticVariablesAPI.md#UpdateSyntheticVariable) | **Patch** /v1/synthetic-variables/{id} | 



## CreateSyntheticVariable

> CreateSyntheticVariableResponse CreateSyntheticVariable(ctx).CreateSyntheticVariableRequest(createSyntheticVariableRequest).Execute()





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
	createSyntheticVariableRequest := *openapiclient.NewCreateSyntheticVariableRequest("Name_example", "Owner_example", false, "Value_example") // CreateSyntheticVariableRequest | Synthetic variable create request.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SyntheticVariablesAPI.CreateSyntheticVariable(context.Background()).CreateSyntheticVariableRequest(createSyntheticVariableRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SyntheticVariablesAPI.CreateSyntheticVariable``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateSyntheticVariable`: CreateSyntheticVariableResponse
	fmt.Fprintf(os.Stdout, "Response from `SyntheticVariablesAPI.CreateSyntheticVariable`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateSyntheticVariableRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSyntheticVariableRequest** | [**CreateSyntheticVariableRequest**](CreateSyntheticVariableRequest.md) | Synthetic variable create request. | 

### Return type

[**CreateSyntheticVariableResponse**](CreateSyntheticVariableResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteSyntheticVariable

> DeleteSyntheticVariableResponse DeleteSyntheticVariable(ctx, id).Execute()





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
	id := "id_example" // string | Identifier of the synthetic variable, as synthetic variable query or create return it.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SyntheticVariablesAPI.DeleteSyntheticVariable(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SyntheticVariablesAPI.DeleteSyntheticVariable``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteSyntheticVariable`: DeleteSyntheticVariableResponse
	fmt.Fprintf(os.Stdout, "Response from `SyntheticVariablesAPI.DeleteSyntheticVariable`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the synthetic variable, as synthetic variable query or create return it. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteSyntheticVariableRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DeleteSyntheticVariableResponse**](DeleteSyntheticVariableResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetSyntheticVariable

> GetSyntheticVariableResponse GetSyntheticVariable(ctx, id).Execute()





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
	id := "id_example" // string | Identifier of the synthetic variable, as synthetic variable query or create return it.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SyntheticVariablesAPI.GetSyntheticVariable(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SyntheticVariablesAPI.GetSyntheticVariable``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSyntheticVariable`: GetSyntheticVariableResponse
	fmt.Fprintf(os.Stdout, "Response from `SyntheticVariablesAPI.GetSyntheticVariable`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the synthetic variable, as synthetic variable query or create return it. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSyntheticVariableRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetSyntheticVariableResponse**](GetSyntheticVariableResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## QuerySyntheticVariables

> QuerySyntheticVariablesResponse QuerySyntheticVariables(ctx).QuerySyntheticVariablesRequest(querySyntheticVariablesRequest).Execute()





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
	querySyntheticVariablesRequest := *openapiclient.NewQuerySyntheticVariablesRequest() // QuerySyntheticVariablesRequest | Synthetic variable query request. Use filters, sorting, limit, and offset to page through the synthetic variables.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SyntheticVariablesAPI.QuerySyntheticVariables(context.Background()).QuerySyntheticVariablesRequest(querySyntheticVariablesRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SyntheticVariablesAPI.QuerySyntheticVariables``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `QuerySyntheticVariables`: QuerySyntheticVariablesResponse
	fmt.Fprintf(os.Stdout, "Response from `SyntheticVariablesAPI.QuerySyntheticVariables`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiQuerySyntheticVariablesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **querySyntheticVariablesRequest** | [**QuerySyntheticVariablesRequest**](QuerySyntheticVariablesRequest.md) | Synthetic variable query request. Use filters, sorting, limit, and offset to page through the synthetic variables. | 

### Return type

[**QuerySyntheticVariablesResponse**](QuerySyntheticVariablesResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateSyntheticVariable

> UpdateSyntheticVariableResponse UpdateSyntheticVariable(ctx, id).UpdateSyntheticVariableRequest(updateSyntheticVariableRequest).Execute()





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
	id := "id_example" // string | Identifier of the synthetic variable, as synthetic variable query or create return it.
	updateSyntheticVariableRequest := *openapiclient.NewUpdateSyntheticVariableRequest() // UpdateSyntheticVariableRequest | Synthetic variable update request. Send only the fields to change: an omitted field keeps its value.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SyntheticVariablesAPI.UpdateSyntheticVariable(context.Background(), id).UpdateSyntheticVariableRequest(updateSyntheticVariableRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SyntheticVariablesAPI.UpdateSyntheticVariable``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateSyntheticVariable`: UpdateSyntheticVariableResponse
	fmt.Fprintf(os.Stdout, "Response from `SyntheticVariablesAPI.UpdateSyntheticVariable`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the synthetic variable, as synthetic variable query or create return it. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSyntheticVariableRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateSyntheticVariableRequest** | [**UpdateSyntheticVariableRequest**](UpdateSyntheticVariableRequest.md) | Synthetic variable update request. Send only the fields to change: an omitted field keeps its value. | 

### Return type

[**UpdateSyntheticVariableResponse**](UpdateSyntheticVariableResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

