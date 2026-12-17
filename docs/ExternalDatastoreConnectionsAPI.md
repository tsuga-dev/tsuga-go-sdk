# \ExternalDatastoreConnectionsAPI

All URIs are relative to *https://api.tsuga.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateExternalDatastoreConnection**](ExternalDatastoreConnectionsAPI.md#CreateExternalDatastoreConnection) | **Post** /v1/external-datastore-connections | 
[**DeleteExternalDatastoreConnection**](ExternalDatastoreConnectionsAPI.md#DeleteExternalDatastoreConnection) | **Delete** /v1/external-datastore-connections/{id} | 
[**GetExternalDatastoreConnection**](ExternalDatastoreConnectionsAPI.md#GetExternalDatastoreConnection) | **Get** /v1/external-datastore-connections/{id} | 
[**ListExternalDatastoreConnections**](ExternalDatastoreConnectionsAPI.md#ListExternalDatastoreConnections) | **Get** /v1/external-datastore-connections | 
[**UpdateExternalDatastoreConnection**](ExternalDatastoreConnectionsAPI.md#UpdateExternalDatastoreConnection) | **Put** /v1/external-datastore-connections/{id} | 



## CreateExternalDatastoreConnection

> CreateExternalDatastoreConnectionResponse CreateExternalDatastoreConnection(ctx).CreateExternalDatastoreConnectionRequest(createExternalDatastoreConnectionRequest).Execute()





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
	createExternalDatastoreConnectionRequest := *openapiclient.NewCreateExternalDatastoreConnectionRequest("Name_example", openapiclient.createExternalDatastoreConnection_request_connectionParams{CreateExternalDatastoreConnectionRequestConnectionParamsOneOf: openapiclient.NewCreateExternalDatastoreConnectionRequestConnectionParamsOneOf("Type_example", openapiclient.createExternalDatastoreConnection_request_connectionParams_oneOf_auth{CreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf: openapiclient.NewCreateExternalDatastoreConnectionRequestConnectionParamsOneOfAuthOneOf("Type_example", "ProjectId_example", "WorkloadIdentityCredentialFile_example")})}, "ClusterId_example", "Owner_example", false) // CreateExternalDatastoreConnectionRequest | Connection create request. Provide the database settings, including its password or client secret, the cluster that queries it, and the owning team.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ExternalDatastoreConnectionsAPI.CreateExternalDatastoreConnection(context.Background()).CreateExternalDatastoreConnectionRequest(createExternalDatastoreConnectionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalDatastoreConnectionsAPI.CreateExternalDatastoreConnection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateExternalDatastoreConnection`: CreateExternalDatastoreConnectionResponse
	fmt.Fprintf(os.Stdout, "Response from `ExternalDatastoreConnectionsAPI.CreateExternalDatastoreConnection`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateExternalDatastoreConnectionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createExternalDatastoreConnectionRequest** | [**CreateExternalDatastoreConnectionRequest**](CreateExternalDatastoreConnectionRequest.md) | Connection create request. Provide the database settings, including its password or client secret, the cluster that queries it, and the owning team. | 

### Return type

[**CreateExternalDatastoreConnectionResponse**](CreateExternalDatastoreConnectionResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteExternalDatastoreConnection

> DeleteExternalDatastoreConnectionResponse DeleteExternalDatastoreConnection(ctx, id).Execute()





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
	id := "id_example" // string | Identifier of the connection to delete. Use the `id` returned by connection list, get, create, or update responses.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ExternalDatastoreConnectionsAPI.DeleteExternalDatastoreConnection(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalDatastoreConnectionsAPI.DeleteExternalDatastoreConnection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteExternalDatastoreConnection`: DeleteExternalDatastoreConnectionResponse
	fmt.Fprintf(os.Stdout, "Response from `ExternalDatastoreConnectionsAPI.DeleteExternalDatastoreConnection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the connection to delete. Use the &#x60;id&#x60; returned by connection list, get, create, or update responses. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteExternalDatastoreConnectionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DeleteExternalDatastoreConnectionResponse**](DeleteExternalDatastoreConnectionResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetExternalDatastoreConnection

> GetExternalDatastoreConnectionResponse GetExternalDatastoreConnection(ctx, id).Execute()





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
	id := "id_example" // string | Identifier of the connection to retrieve. Use the `id` returned by connection list or create responses.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ExternalDatastoreConnectionsAPI.GetExternalDatastoreConnection(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalDatastoreConnectionsAPI.GetExternalDatastoreConnection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetExternalDatastoreConnection`: GetExternalDatastoreConnectionResponse
	fmt.Fprintf(os.Stdout, "Response from `ExternalDatastoreConnectionsAPI.GetExternalDatastoreConnection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the connection to retrieve. Use the &#x60;id&#x60; returned by connection list or create responses. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetExternalDatastoreConnectionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetExternalDatastoreConnectionResponse**](GetExternalDatastoreConnectionResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListExternalDatastoreConnections

> ListExternalDatastoreConnectionsResponse ListExternalDatastoreConnections(ctx).Execute()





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
	resp, r, err := apiClient.ExternalDatastoreConnectionsAPI.ListExternalDatastoreConnections(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalDatastoreConnectionsAPI.ListExternalDatastoreConnections``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListExternalDatastoreConnections`: ListExternalDatastoreConnectionsResponse
	fmt.Fprintf(os.Stdout, "Response from `ExternalDatastoreConnectionsAPI.ListExternalDatastoreConnections`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListExternalDatastoreConnectionsRequest struct via the builder pattern


### Return type

[**ListExternalDatastoreConnectionsResponse**](ListExternalDatastoreConnectionsResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateExternalDatastoreConnection

> UpdateExternalDatastoreConnectionResponse UpdateExternalDatastoreConnection(ctx, id).UpdateExternalDatastoreConnectionRequest(updateExternalDatastoreConnectionRequest).Execute()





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
	id := "id_example" // string | Identifier of the connection to update. Use the `id` returned by connection list, get, or create responses.
	updateExternalDatastoreConnectionRequest := *openapiclient.NewUpdateExternalDatastoreConnectionRequest("Name_example", "ClusterId_example", "Owner_example", false) // UpdateExternalDatastoreConnectionRequest | Connection update request. Send every field except `connectionParams`, which you can omit to keep the stored database settings. In `connectionParams`, omit the password or client secret to keep the stored one.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ExternalDatastoreConnectionsAPI.UpdateExternalDatastoreConnection(context.Background(), id).UpdateExternalDatastoreConnectionRequest(updateExternalDatastoreConnectionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalDatastoreConnectionsAPI.UpdateExternalDatastoreConnection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateExternalDatastoreConnection`: UpdateExternalDatastoreConnectionResponse
	fmt.Fprintf(os.Stdout, "Response from `ExternalDatastoreConnectionsAPI.UpdateExternalDatastoreConnection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the connection to update. Use the &#x60;id&#x60; returned by connection list, get, or create responses. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateExternalDatastoreConnectionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateExternalDatastoreConnectionRequest** | [**UpdateExternalDatastoreConnectionRequest**](UpdateExternalDatastoreConnectionRequest.md) | Connection update request. Send every field except &#x60;connectionParams&#x60;, which you can omit to keep the stored database settings. In &#x60;connectionParams&#x60;, omit the password or client secret to keep the stored one. | 

### Return type

[**UpdateExternalDatastoreConnectionResponse**](UpdateExternalDatastoreConnectionResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

