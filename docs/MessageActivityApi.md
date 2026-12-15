# MessageActivityApi

All URIs are relative to *https://app.statflo.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**messageActivityCreate**](MessageActivityApi.md#messageActivityCreate) | **POST** /v4/api/message-activity | 
[**messageActivityDelete**](MessageActivityApi.md#messageActivityDelete) | **DELETE** /v4/api/message-activity/{id} | 
[**messageActivityGet**](MessageActivityApi.md#messageActivityGet) | **GET** /v4/api/message-activity/{id} | 
[**messageActivitySearch**](MessageActivityApi.md#messageActivitySearch) | **GET** /v4/api/message-activity | 
[**messageActivityUpdate**](MessageActivityApi.md#messageActivityUpdate) | **PUT** /v4/api/message-activity/{id} | 

<a name="messageActivityCreate"></a>
# **messageActivityCreate**
> MessageActivity messageActivityCreate(body)



Create message activity

### Example
```java
// Import classes:
//import com.statflo.client.ApiClient;
//import com.statflo.client.ApiException;
//import com.statflo.client.Configuration;
//import com.statflo.client.auth.*;
//import com.statflo.client.api.MessageActivityApi;

ApiClient defaultClient = Configuration.getDefaultApiClient();


MessageActivityApi apiInstance = new MessageActivityApi();
MessageActivityCreate body = new MessageActivityCreate(); // MessageActivityCreate | 
try {
    MessageActivity result = apiInstance.messageActivityCreate(body);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling MessageActivityApi#messageActivityCreate");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**MessageActivityCreate**](MessageActivityCreate.md)|  | [optional]

### Return type

[**MessageActivity**](MessageActivity.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="messageActivityDelete"></a>
# **messageActivityDelete**
> messageActivityDelete(id)



Remove a message activity

### Example
```java
// Import classes:
//import com.statflo.client.ApiClient;
//import com.statflo.client.ApiException;
//import com.statflo.client.Configuration;
//import com.statflo.client.auth.*;
//import com.statflo.client.api.MessageActivityApi;

ApiClient defaultClient = Configuration.getDefaultApiClient();


MessageActivityApi apiInstance = new MessageActivityApi();
String id = "id_example"; // String | 
try {
    apiInstance.messageActivityDelete(id);
} catch (ApiException e) {
    System.err.println("Exception when calling MessageActivityApi#messageActivityDelete");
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

<a name="messageActivityGet"></a>
# **messageActivityGet**
> MessageActivity messageActivityGet(id)



Retrieve a message activity

### Example
```java
// Import classes:
//import com.statflo.client.ApiClient;
//import com.statflo.client.ApiException;
//import com.statflo.client.Configuration;
//import com.statflo.client.auth.*;
//import com.statflo.client.api.MessageActivityApi;

ApiClient defaultClient = Configuration.getDefaultApiClient();


MessageActivityApi apiInstance = new MessageActivityApi();
String id = "id_example"; // String | 
try {
    MessageActivity result = apiInstance.messageActivityGet(id);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling MessageActivityApi#messageActivityGet");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

[**MessageActivity**](MessageActivity.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="messageActivitySearch"></a>
# **messageActivitySearch**
> MessageActivityPaginationResponse messageActivitySearch(filter, query, page, perPage, sort)



Search message activity

### Example
```java
// Import classes:
//import com.statflo.client.ApiClient;
//import com.statflo.client.ApiException;
//import com.statflo.client.Configuration;
//import com.statflo.client.auth.*;
//import com.statflo.client.api.MessageActivityApi;

ApiClient defaultClient = Configuration.getDefaultApiClient();


MessageActivityApi apiInstance = new MessageActivityApi();
java.util.HashMap filter = new java.util.HashMap(); // java.util.HashMap | 
String query = "query_example"; // String | 
Integer page = 56; // Integer | 
Integer perPage = 56; // Integer | 
String sort = "sort_example"; // String | 
try {
    MessageActivityPaginationResponse result = apiInstance.messageActivitySearch(filter, query, page, perPage, sort);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling MessageActivityApi#messageActivitySearch");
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

[**MessageActivityPaginationResponse**](MessageActivityPaginationResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="messageActivityUpdate"></a>
# **messageActivityUpdate**
> MessageActivity messageActivityUpdate(id, body)



Update a message activity

### Example
```java
// Import classes:
//import com.statflo.client.ApiClient;
//import com.statflo.client.ApiException;
//import com.statflo.client.Configuration;
//import com.statflo.client.auth.*;
//import com.statflo.client.api.MessageActivityApi;

ApiClient defaultClient = Configuration.getDefaultApiClient();


MessageActivityApi apiInstance = new MessageActivityApi();
String id = "id_example"; // String | 
MessageActivityUpdate body = new MessageActivityUpdate(); // MessageActivityUpdate | 
try {
    MessageActivity result = apiInstance.messageActivityUpdate(id, body);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling MessageActivityApi#messageActivityUpdate");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **body** | [**MessageActivityUpdate**](MessageActivityUpdate.md)|  | [optional]

### Return type

[**MessageActivity**](MessageActivity.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

