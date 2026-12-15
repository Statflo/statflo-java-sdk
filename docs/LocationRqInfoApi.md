# LocationRqInfoApi

All URIs are relative to *https://app.statflo.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**locationRqInfoCreate**](LocationRqInfoApi.md#locationRqInfoCreate) | **POST** /v4/api/location-rq-info | 
[**locationRqInfoDelete**](LocationRqInfoApi.md#locationRqInfoDelete) | **DELETE** /v4/api/location-rq-info/{id} | 
[**locationRqInfoGet**](LocationRqInfoApi.md#locationRqInfoGet) | **GET** /v4/api/location-rq-info/{id} | 
[**locationRqInfoSearch**](LocationRqInfoApi.md#locationRqInfoSearch) | **GET** /v4/api/location-rq-info | 
[**locationRqInfoUpdate**](LocationRqInfoApi.md#locationRqInfoUpdate) | **PUT** /v4/api/location-rq-info/{id} | 

<a name="locationRqInfoCreate"></a>
# **locationRqInfoCreate**
> LocationRqInfo locationRqInfoCreate(body)



Create RQ store info.

### Example
```java
// Import classes:
//import com.statflo.client.ApiClient;
//import com.statflo.client.ApiException;
//import com.statflo.client.Configuration;
//import com.statflo.client.auth.*;
//import com.statflo.client.api.LocationRqInfoApi;

ApiClient defaultClient = Configuration.getDefaultApiClient();


LocationRqInfoApi apiInstance = new LocationRqInfoApi();
LocationRqInfoCreate body = new LocationRqInfoCreate(); // LocationRqInfoCreate | 
try {
    LocationRqInfo result = apiInstance.locationRqInfoCreate(body);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling LocationRqInfoApi#locationRqInfoCreate");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**LocationRqInfoCreate**](LocationRqInfoCreate.md)|  | [optional]

### Return type

[**LocationRqInfo**](LocationRqInfo.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="locationRqInfoDelete"></a>
# **locationRqInfoDelete**
> locationRqInfoDelete(id)



Remove RQ store info.

### Example
```java
// Import classes:
//import com.statflo.client.ApiClient;
//import com.statflo.client.ApiException;
//import com.statflo.client.Configuration;
//import com.statflo.client.auth.*;
//import com.statflo.client.api.LocationRqInfoApi;

ApiClient defaultClient = Configuration.getDefaultApiClient();


LocationRqInfoApi apiInstance = new LocationRqInfoApi();
String id = "id_example"; // String | 
try {
    apiInstance.locationRqInfoDelete(id);
} catch (ApiException e) {
    System.err.println("Exception when calling LocationRqInfoApi#locationRqInfoDelete");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

null (empty response body)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="locationRqInfoGet"></a>
# **locationRqInfoGet**
> LocationRqInfo locationRqInfoGet(id)



Retrieve RQ store info.

### Example
```java
// Import classes:
//import com.statflo.client.ApiClient;
//import com.statflo.client.ApiException;
//import com.statflo.client.Configuration;
//import com.statflo.client.auth.*;
//import com.statflo.client.api.LocationRqInfoApi;

ApiClient defaultClient = Configuration.getDefaultApiClient();


LocationRqInfoApi apiInstance = new LocationRqInfoApi();
String id = "id_example"; // String | 
try {
    LocationRqInfo result = apiInstance.locationRqInfoGet(id);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling LocationRqInfoApi#locationRqInfoGet");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

[**LocationRqInfo**](LocationRqInfo.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="locationRqInfoSearch"></a>
# **locationRqInfoSearch**
> LocationRqInfoPaginationResponse locationRqInfoSearch(filter, query, page, perPage, sort)



Search RQ store info.

### Example
```java
// Import classes:
//import com.statflo.client.ApiClient;
//import com.statflo.client.ApiException;
//import com.statflo.client.Configuration;
//import com.statflo.client.auth.*;
//import com.statflo.client.api.LocationRqInfoApi;

ApiClient defaultClient = Configuration.getDefaultApiClient();


LocationRqInfoApi apiInstance = new LocationRqInfoApi();
java.util.HashMap filter = new java.util.HashMap(); // java.util.HashMap | 
String query = "query_example"; // String | 
Integer page = 56; // Integer | 
Integer perPage = 56; // Integer | 
String sort = "sort_example"; // String | 
try {
    LocationRqInfoPaginationResponse result = apiInstance.locationRqInfoSearch(filter, query, page, perPage, sort);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling LocationRqInfoApi#locationRqInfoSearch");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **filter** | [**java.util.HashMap**](.md)|  | [optional]
 **query** | **String**|  | [optional]
 **page** | **Integer**|  | [optional]
 **perPage** | **Integer**|  | [optional]
 **sort** | **String**|  | [optional]

### Return type

[**LocationRqInfoPaginationResponse**](LocationRqInfoPaginationResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="locationRqInfoUpdate"></a>
# **locationRqInfoUpdate**
> LocationRqInfo locationRqInfoUpdate(id, body)



Update RQ store info.

### Example
```java
// Import classes:
//import com.statflo.client.ApiClient;
//import com.statflo.client.ApiException;
//import com.statflo.client.Configuration;
//import com.statflo.client.auth.*;
//import com.statflo.client.api.LocationRqInfoApi;

ApiClient defaultClient = Configuration.getDefaultApiClient();


LocationRqInfoApi apiInstance = new LocationRqInfoApi();
String id = "id_example"; // String | 
LocationRqInfoUpdate body = new LocationRqInfoUpdate(); // LocationRqInfoUpdate | 
try {
    LocationRqInfo result = apiInstance.locationRqInfoUpdate(id, body);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling LocationRqInfoApi#locationRqInfoUpdate");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **body** | [**LocationRqInfoUpdate**](LocationRqInfoUpdate.md)|  | [optional]

### Return type

[**LocationRqInfo**](LocationRqInfo.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

