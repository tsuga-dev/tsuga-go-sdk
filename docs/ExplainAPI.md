# \ExplainAPI

All URIs are relative to *https://api.tsuga.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ExplainTimeseries**](ExplainAPI.md#ExplainTimeseries) | **Post** /v1/explain/timeseries | 



## ExplainTimeseries

> ExplainTimeseriesResponse ExplainTimeseries(ctx).ExplainTimeseriesRequest(explainTimeseriesRequest).ClusterId(clusterId).Execute()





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
	explainTimeseriesRequest := *openapiclient.NewExplainTimeseriesRequest(*openapiclient.NewInputV2TimeRange(int64(123), int64(123)), []openapiclient.InputAggregationQuery{*openapiclient.NewInputAggregationQuery(openapiclient.InputAggregate{InputAggregateAverage: openapiclient.NewInputAggregateAverage("Type_example", "Field_example")})}, "DataSource_example", "AggregationWindow_example") // ExplainTimeseriesRequest | Chart query to explain, with a surrounding time range in milliseconds. Pin any selected chart group in the query filters. Send clusterId as a query parameter.
	clusterId := "clusterId_example" // string | Telemetry cluster to target. Required when the organization has multiple clusters; omit only for single-cluster organizations. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ExplainAPI.ExplainTimeseries(context.Background()).ExplainTimeseriesRequest(explainTimeseriesRequest).ClusterId(clusterId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExplainAPI.ExplainTimeseries``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ExplainTimeseries`: ExplainTimeseriesResponse
	fmt.Fprintf(os.Stdout, "Response from `ExplainAPI.ExplainTimeseries`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiExplainTimeseriesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **explainTimeseriesRequest** | [**ExplainTimeseriesRequest**](ExplainTimeseriesRequest.md) | Chart query to explain, with a surrounding time range in milliseconds. Pin any selected chart group in the query filters. Send clusterId as a query parameter. | 
 **clusterId** | **string** | Telemetry cluster to target. Required when the organization has multiple clusters; omit only for single-cluster organizations. | 

### Return type

[**ExplainTimeseriesResponse**](ExplainTimeseriesResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

