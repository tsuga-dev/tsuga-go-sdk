# \AuthenticationAPI

All URIs are relative to *https://api.tsuga.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateSamlConfig**](AuthenticationAPI.md#CreateSamlConfig) | **Post** /v1/saml-configs | 
[**DeleteSamlConfig**](AuthenticationAPI.md#DeleteSamlConfig) | **Delete** /v1/saml-configs/{id} | 
[**GetMe**](AuthenticationAPI.md#GetMe) | **Get** /v1/me | 
[**GetSamlConfig**](AuthenticationAPI.md#GetSamlConfig) | **Get** /v1/saml-configs/{id} | 
[**ListSamlConfigs**](AuthenticationAPI.md#ListSamlConfigs) | **Get** /v1/saml-configs | 
[**UpdateSamlConfig**](AuthenticationAPI.md#UpdateSamlConfig) | **Put** /v1/saml-configs/{id} | 



## CreateSamlConfig

> CreateSamlConfigResponse CreateSamlConfig(ctx).CreateSamlConfigRequest(createSamlConfigRequest).Execute()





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
	createSamlConfigRequest := *openapiclient.NewCreateSamlConfigRequest([]string{"Domains_example"}, "Provider_example", "IdpEntityId_example", "SsoUrl_example", "Certificate_example", openapiclient.createSamlConfig_request_jitConfig{CreateSamlConfigRequestJitConfigOneOf: openapiclient.NewCreateSamlConfigRequestJitConfigOneOf("Type_example")}) // CreateSamlConfigRequest | SAML configuration create or update request. Provide the email domains, the identity provider metadata (entity ID, SSO URL, and signing certificate), and the just-in-time provisioning settings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AuthenticationAPI.CreateSamlConfig(context.Background()).CreateSamlConfigRequest(createSamlConfigRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AuthenticationAPI.CreateSamlConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateSamlConfig`: CreateSamlConfigResponse
	fmt.Fprintf(os.Stdout, "Response from `AuthenticationAPI.CreateSamlConfig`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateSamlConfigRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSamlConfigRequest** | [**CreateSamlConfigRequest**](CreateSamlConfigRequest.md) | SAML configuration create or update request. Provide the email domains, the identity provider metadata (entity ID, SSO URL, and signing certificate), and the just-in-time provisioning settings. | 

### Return type

[**CreateSamlConfigResponse**](CreateSamlConfigResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteSamlConfig

> DeleteSamlConfigResponse DeleteSamlConfig(ctx, id).Execute()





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
	id := "id_example" // string | Identifier of the SAML configuration to delete. Use the `id` returned by SAML configuration list, get, create, or update responses.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AuthenticationAPI.DeleteSamlConfig(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AuthenticationAPI.DeleteSamlConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteSamlConfig`: DeleteSamlConfigResponse
	fmt.Fprintf(os.Stdout, "Response from `AuthenticationAPI.DeleteSamlConfig`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the SAML configuration to delete. Use the &#x60;id&#x60; returned by SAML configuration list, get, create, or update responses. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteSamlConfigRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DeleteSamlConfigResponse**](DeleteSamlConfigResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMe

> GetMeResponse GetMe(ctx).Execute()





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
	resp, r, err := apiClient.AuthenticationAPI.GetMe(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AuthenticationAPI.GetMe``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMe`: GetMeResponse
	fmt.Fprintf(os.Stdout, "Response from `AuthenticationAPI.GetMe`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetMeRequest struct via the builder pattern


### Return type

[**GetMeResponse**](GetMeResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetSamlConfig

> GetSamlConfigResponse GetSamlConfig(ctx, id).Execute()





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
	id := "id_example" // string | Identifier of the SAML configuration to retrieve. Use the `id` returned by SAML configuration list or create responses.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AuthenticationAPI.GetSamlConfig(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AuthenticationAPI.GetSamlConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSamlConfig`: GetSamlConfigResponse
	fmt.Fprintf(os.Stdout, "Response from `AuthenticationAPI.GetSamlConfig`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the SAML configuration to retrieve. Use the &#x60;id&#x60; returned by SAML configuration list or create responses. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSamlConfigRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetSamlConfigResponse**](GetSamlConfigResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListSamlConfigs

> ListSamlConfigsResponse ListSamlConfigs(ctx).Execute()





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
	resp, r, err := apiClient.AuthenticationAPI.ListSamlConfigs(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AuthenticationAPI.ListSamlConfigs``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListSamlConfigs`: ListSamlConfigsResponse
	fmt.Fprintf(os.Stdout, "Response from `AuthenticationAPI.ListSamlConfigs`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListSamlConfigsRequest struct via the builder pattern


### Return type

[**ListSamlConfigsResponse**](ListSamlConfigsResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateSamlConfig

> UpdateSamlConfigResponse UpdateSamlConfig(ctx, id).CreateSamlConfigRequest(createSamlConfigRequest).Execute()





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
	id := "id_example" // string | Identifier of the SAML configuration to update. Use the `id` returned by SAML configuration list, get, or create responses.
	createSamlConfigRequest := *openapiclient.NewCreateSamlConfigRequest([]string{"Domains_example"}, "Provider_example", "IdpEntityId_example", "SsoUrl_example", "Certificate_example", openapiclient.createSamlConfig_request_jitConfig{CreateSamlConfigRequestJitConfigOneOf: openapiclient.NewCreateSamlConfigRequestJitConfigOneOf("Type_example")}) // CreateSamlConfigRequest | SAML configuration create or update request. Provide the email domains, the identity provider metadata (entity ID, SSO URL, and signing certificate), and the just-in-time provisioning settings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AuthenticationAPI.UpdateSamlConfig(context.Background(), id).CreateSamlConfigRequest(createSamlConfigRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AuthenticationAPI.UpdateSamlConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateSamlConfig`: UpdateSamlConfigResponse
	fmt.Fprintf(os.Stdout, "Response from `AuthenticationAPI.UpdateSamlConfig`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the SAML configuration to update. Use the &#x60;id&#x60; returned by SAML configuration list, get, or create responses. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSamlConfigRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createSamlConfigRequest** | [**CreateSamlConfigRequest**](CreateSamlConfigRequest.md) | SAML configuration create or update request. Provide the email domains, the identity provider metadata (entity ID, SSO URL, and signing certificate), and the just-in-time provisioning settings. | 

### Return type

[**UpdateSamlConfigResponse**](UpdateSamlConfigResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

