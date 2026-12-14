# \SensitiveDataScannerAPI

All URIs are relative to *https://api.tsuga.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetSensitiveDataScannerRule**](SensitiveDataScannerAPI.md#GetSensitiveDataScannerRule) | **Get** /v1/sensitive-data-scanner-rules/{key} | 
[**QuerySensitiveDataScannerRules**](SensitiveDataScannerAPI.md#QuerySensitiveDataScannerRules) | **Post** /v1/sensitive-data-scanner-rules/query | 
[**UpdateSensitiveDataScannerRule**](SensitiveDataScannerAPI.md#UpdateSensitiveDataScannerRule) | **Put** /v1/sensitive-data-scanner-rules/{key} | 



## GetSensitiveDataScannerRule

> GetSensitiveDataScannerRuleResponse GetSensitiveDataScannerRule(ctx, key).Execute()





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
	key := "key_example" // string | Key of the sensitive data scanner rule. Use the `key` returned by the sensitive data scanner rule query.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SensitiveDataScannerAPI.GetSensitiveDataScannerRule(context.Background(), key).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SensitiveDataScannerAPI.GetSensitiveDataScannerRule``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSensitiveDataScannerRule`: GetSensitiveDataScannerRuleResponse
	fmt.Fprintf(os.Stdout, "Response from `SensitiveDataScannerAPI.GetSensitiveDataScannerRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**key** | **string** | Key of the sensitive data scanner rule. Use the &#x60;key&#x60; returned by the sensitive data scanner rule query. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSensitiveDataScannerRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetSensitiveDataScannerRuleResponse**](GetSensitiveDataScannerRuleResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## QuerySensitiveDataScannerRules

> QuerySensitiveDataScannerRulesResponse QuerySensitiveDataScannerRules(ctx).QuerySensitiveDataScannerRulesRequest(querySensitiveDataScannerRulesRequest).Execute()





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
	querySensitiveDataScannerRulesRequest := *openapiclient.NewQuerySensitiveDataScannerRulesRequest() // QuerySensitiveDataScannerRulesRequest | Sensitive data scanner rule query request. Use filters, sorting, limit, and offset to page through the rules.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SensitiveDataScannerAPI.QuerySensitiveDataScannerRules(context.Background()).QuerySensitiveDataScannerRulesRequest(querySensitiveDataScannerRulesRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SensitiveDataScannerAPI.QuerySensitiveDataScannerRules``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `QuerySensitiveDataScannerRules`: QuerySensitiveDataScannerRulesResponse
	fmt.Fprintf(os.Stdout, "Response from `SensitiveDataScannerAPI.QuerySensitiveDataScannerRules`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiQuerySensitiveDataScannerRulesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **querySensitiveDataScannerRulesRequest** | [**QuerySensitiveDataScannerRulesRequest**](QuerySensitiveDataScannerRulesRequest.md) | Sensitive data scanner rule query request. Use filters, sorting, limit, and offset to page through the rules. | 

### Return type

[**QuerySensitiveDataScannerRulesResponse**](QuerySensitiveDataScannerRulesResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateSensitiveDataScannerRule

> UpdateSensitiveDataScannerRuleResponse UpdateSensitiveDataScannerRule(ctx, key).UpdateSensitiveDataScannerRuleRequest(updateSensitiveDataScannerRuleRequest).Execute()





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
	key := "key_example" // string | Key of the sensitive data scanner rule. Use the `key` returned by the sensitive data scanner rule query.
	updateSensitiveDataScannerRuleRequest := *openapiclient.NewUpdateSensitiveDataScannerRuleRequest(*openapiclient.NewUpdateSensitiveDataScannerRuleRequestLogs(false, openapiclient.updateSensitiveDataScannerRule_request_logs_config{UpdateSensitiveDataScannerRuleRequestLogsConfigOneOf: openapiclient.NewUpdateSensitiveDataScannerRuleRequestLogsConfigOneOf("Type_example", "Placeholder_example")}), *openapiclient.NewUpdateSensitiveDataScannerRuleRequestLogs(false, openapiclient.updateSensitiveDataScannerRule_request_logs_config{UpdateSensitiveDataScannerRuleRequestLogsConfigOneOf: openapiclient.NewUpdateSensitiveDataScannerRuleRequestLogsConfigOneOf("Type_example", "Placeholder_example")})) // UpdateSensitiveDataScannerRuleRequest | Sensitive data scanner rule update request. Provide the activation and redaction of the rule on both logs and spans.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SensitiveDataScannerAPI.UpdateSensitiveDataScannerRule(context.Background(), key).UpdateSensitiveDataScannerRuleRequest(updateSensitiveDataScannerRuleRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SensitiveDataScannerAPI.UpdateSensitiveDataScannerRule``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateSensitiveDataScannerRule`: UpdateSensitiveDataScannerRuleResponse
	fmt.Fprintf(os.Stdout, "Response from `SensitiveDataScannerAPI.UpdateSensitiveDataScannerRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**key** | **string** | Key of the sensitive data scanner rule. Use the &#x60;key&#x60; returned by the sensitive data scanner rule query. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSensitiveDataScannerRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateSensitiveDataScannerRuleRequest** | [**UpdateSensitiveDataScannerRuleRequest**](UpdateSensitiveDataScannerRuleRequest.md) | Sensitive data scanner rule update request. Provide the activation and redaction of the rule on both logs and spans. | 

### Return type

[**UpdateSensitiveDataScannerRuleResponse**](UpdateSensitiveDataScannerRuleResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

