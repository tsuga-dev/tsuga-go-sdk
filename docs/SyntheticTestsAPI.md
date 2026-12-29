# \SyntheticTestsAPI

All URIs are relative to *https://api.tsuga.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateSyntheticTest**](SyntheticTestsAPI.md#CreateSyntheticTest) | **Post** /v1/synthetic-tests | 
[**DeleteSyntheticTest**](SyntheticTestsAPI.md#DeleteSyntheticTest) | **Delete** /v1/synthetic-tests/{id} | 
[**GetSyntheticTest**](SyntheticTestsAPI.md#GetSyntheticTest) | **Get** /v1/synthetic-tests/{id} | 
[**QuerySyntheticTests**](SyntheticTestsAPI.md#QuerySyntheticTests) | **Post** /v1/synthetic-tests/query | 
[**UpdateSyntheticTest**](SyntheticTestsAPI.md#UpdateSyntheticTest) | **Put** /v1/synthetic-tests/{id} | 



## CreateSyntheticTest

> CreateSyntheticTestResponse CreateSyntheticTest(ctx).CreateSyntheticTestRequest(createSyntheticTestRequest).Execute()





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
	createSyntheticTestRequest := *openapiclient.NewCreateSyntheticTestRequest("Name_example", "Owner_example", "Type_example", []openapiclient.UpdateSyntheticTestRequestStepsInner{*openapiclient.NewUpdateSyntheticTestRequestStepsInner("Id_example", "Type_example", *openapiclient.NewUpdateSyntheticTestRequestStepsInnerDefinition("Method_example", "Endpoint_example", map[string]UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue{"key": *openapiclient.NewUpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue("Value_example")}, map[string]UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue{"key": *openapiclient.NewUpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue("Value_example")}), int32(123), []openapiclient.UpdateSyntheticTestRequestStepsInnerAssertionsInner{*openapiclient.NewUpdateSyntheticTestRequestStepsInnerAssertionsInner("Id_example", "Source_example", "Operator_example")}, []openapiclient.UpdateSyntheticTestRequestStepsInnerOutputsInner{openapiclient.updateSyntheticTest_request_steps_inner_outputs_inner{UpdateSyntheticTestRequestStepsInnerOutputsInnerOneOf: openapiclient.NewUpdateSyntheticTestRequestStepsInnerOutputsInnerOneOf("Name_example", "Source_example")}})}, []openapiclient.UpdateSyntheticTestRequestVariablesInner{openapiclient.updateSyntheticTest_request_variables_inner{UpdateSyntheticTestRequestVariablesInnerOneOf: openapiclient.NewUpdateSyntheticTestRequestVariablesInnerOneOf("Name_example", "Type_example", false)}}, []string{"Locations_example"}, *openapiclient.NewUpdateSyntheticTestRequestScheduling("Type_example", "Interval_example"), *openapiclient.NewUpdateSyntheticTestRequestRetry(int32(123), int32(123)), *openapiclient.NewUpdateSyntheticTestRequestAlert(int32(123), int32(123), int32(123))) // CreateSyntheticTestRequest | Synthetic test create request. Provide the steps, the variables they refer to, the locations and schedule to run from, and when to alert.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SyntheticTestsAPI.CreateSyntheticTest(context.Background()).CreateSyntheticTestRequest(createSyntheticTestRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SyntheticTestsAPI.CreateSyntheticTest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateSyntheticTest`: CreateSyntheticTestResponse
	fmt.Fprintf(os.Stdout, "Response from `SyntheticTestsAPI.CreateSyntheticTest`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateSyntheticTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSyntheticTestRequest** | [**CreateSyntheticTestRequest**](CreateSyntheticTestRequest.md) | Synthetic test create request. Provide the steps, the variables they refer to, the locations and schedule to run from, and when to alert. | 

### Return type

[**CreateSyntheticTestResponse**](CreateSyntheticTestResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteSyntheticTest

> DeleteSyntheticTestResponse DeleteSyntheticTest(ctx, id).Execute()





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
	id := "id_example" // string | Identifier of the synthetic test, as synthetic test query or create return it.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SyntheticTestsAPI.DeleteSyntheticTest(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SyntheticTestsAPI.DeleteSyntheticTest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteSyntheticTest`: DeleteSyntheticTestResponse
	fmt.Fprintf(os.Stdout, "Response from `SyntheticTestsAPI.DeleteSyntheticTest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the synthetic test, as synthetic test query or create return it. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteSyntheticTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DeleteSyntheticTestResponse**](DeleteSyntheticTestResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetSyntheticTest

> GetSyntheticTestResponse GetSyntheticTest(ctx, id).Execute()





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
	id := "id_example" // string | Identifier of the synthetic test, as synthetic test query or create return it.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SyntheticTestsAPI.GetSyntheticTest(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SyntheticTestsAPI.GetSyntheticTest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSyntheticTest`: GetSyntheticTestResponse
	fmt.Fprintf(os.Stdout, "Response from `SyntheticTestsAPI.GetSyntheticTest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the synthetic test, as synthetic test query or create return it. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSyntheticTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetSyntheticTestResponse**](GetSyntheticTestResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## QuerySyntheticTests

> QuerySyntheticTestsResponse QuerySyntheticTests(ctx).QuerySyntheticTestsRequest(querySyntheticTestsRequest).Execute()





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
	querySyntheticTestsRequest := *openapiclient.NewQuerySyntheticTestsRequest() // QuerySyntheticTestsRequest | Synthetic test query request. Use filters, sorting, limit, and offset to page through the synthetic tests.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SyntheticTestsAPI.QuerySyntheticTests(context.Background()).QuerySyntheticTestsRequest(querySyntheticTestsRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SyntheticTestsAPI.QuerySyntheticTests``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `QuerySyntheticTests`: QuerySyntheticTestsResponse
	fmt.Fprintf(os.Stdout, "Response from `SyntheticTestsAPI.QuerySyntheticTests`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiQuerySyntheticTestsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **querySyntheticTestsRequest** | [**QuerySyntheticTestsRequest**](QuerySyntheticTestsRequest.md) | Synthetic test query request. Use filters, sorting, limit, and offset to page through the synthetic tests. | 

### Return type

[**QuerySyntheticTestsResponse**](QuerySyntheticTestsResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateSyntheticTest

> UpdateSyntheticTestResponse UpdateSyntheticTest(ctx, id).UpdateSyntheticTestRequest(updateSyntheticTestRequest).Execute()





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
	id := "id_example" // string | Identifier of the synthetic test, as synthetic test query or create return it.
	updateSyntheticTestRequest := *openapiclient.NewUpdateSyntheticTestRequest("Name_example", []openapiclient.InputTag{*openapiclient.NewInputTag("Key_example", "Value_example")}, "Owner_example", "Type_example", []openapiclient.UpdateSyntheticTestRequestStepsInner{*openapiclient.NewUpdateSyntheticTestRequestStepsInner("Id_example", "Type_example", *openapiclient.NewUpdateSyntheticTestRequestStepsInnerDefinition("Method_example", "Endpoint_example", map[string]UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue{"key": *openapiclient.NewUpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue("Value_example")}, map[string]UpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue{"key": *openapiclient.NewUpdateSyntheticTestRequestStepsInnerDefinitionHeadersValue("Value_example")}), int32(123), []openapiclient.UpdateSyntheticTestRequestStepsInnerAssertionsInner{*openapiclient.NewUpdateSyntheticTestRequestStepsInnerAssertionsInner("Id_example", "Source_example", "Operator_example")}, []openapiclient.UpdateSyntheticTestRequestStepsInnerOutputsInner{openapiclient.updateSyntheticTest_request_steps_inner_outputs_inner{UpdateSyntheticTestRequestStepsInnerOutputsInnerOneOf: openapiclient.NewUpdateSyntheticTestRequestStepsInnerOutputsInnerOneOf("Name_example", "Source_example")}})}, []openapiclient.UpdateSyntheticTestRequestVariablesInner{openapiclient.updateSyntheticTest_request_variables_inner{UpdateSyntheticTestRequestVariablesInnerOneOf: openapiclient.NewUpdateSyntheticTestRequestVariablesInnerOneOf("Name_example", "Type_example", false)}}, []string{"Locations_example"}, *openapiclient.NewUpdateSyntheticTestRequestScheduling("Type_example", "Interval_example"), *openapiclient.NewUpdateSyntheticTestRequestRetry(int32(123), int32(123)), *openapiclient.NewUpdateSyntheticTestRequestAlert(int32(123), int32(123), int32(123))) // UpdateSyntheticTestRequest | Synthetic test update request. Send the whole test, tags included: it replaces the stored one. Omit the `value` of a local variable to keep the stored value of the variable with the same name.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SyntheticTestsAPI.UpdateSyntheticTest(context.Background(), id).UpdateSyntheticTestRequest(updateSyntheticTestRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SyntheticTestsAPI.UpdateSyntheticTest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateSyntheticTest`: UpdateSyntheticTestResponse
	fmt.Fprintf(os.Stdout, "Response from `SyntheticTestsAPI.UpdateSyntheticTest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Identifier of the synthetic test, as synthetic test query or create return it. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSyntheticTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateSyntheticTestRequest** | [**UpdateSyntheticTestRequest**](UpdateSyntheticTestRequest.md) | Synthetic test update request. Send the whole test, tags included: it replaces the stored one. Omit the &#x60;value&#x60; of a local variable to keep the stored value of the variable with the same name. | 

### Return type

[**UpdateSyntheticTestResponse**](UpdateSyntheticTestResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

