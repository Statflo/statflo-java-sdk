# AccountExternalIdApi

All URIs are relative to *https://app.statflo.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**accountExternalIdCreate**](AccountExternalIdApi.md#accountExternalIdCreate) | **POST** /v4/api/account-external-id | 
[**accountExternalIdDelete**](AccountExternalIdApi.md#accountExternalIdDelete) | **DELETE** /v4/api/account-external-id/{id} | 
[**accountExternalIdGet**](AccountExternalIdApi.md#accountExternalIdGet) | **GET** /v4/api/account-external-id/{id} | 
[**accountExternalIdSearch**](AccountExternalIdApi.md#accountExternalIdSearch) | **GET** /v4/api/account-external-id | 
[**accountExternalIdUpdate**](AccountExternalIdApi.md#accountExternalIdUpdate) | **PUT** /v4/api/account-external-id/{id} | 

<a name="accountExternalIdCreate"></a>
# **accountExternalIdCreate**
> AccountExternalId accountExternalIdCreate(body)



Create an Account External id.

### Example
```java
// Import classes:
//import com.statflo.client.ApiClient;
//import com.statflo.client.ApiException;
//import com.statflo.client.Configuration;
//import com.statflo.client.auth.*;
//import com.statflo.client.api.AccountExternalIdApi;

ApiClient defaultClient = Configuration.getDefaultApiClient();


AccountExternalIdApi apiInstance = new AccountExternalIdApi();
AccountExternalIdCreate body = new AccountExternalIdCreate(); // AccountExternalIdCreate | 
try {
    AccountExternalId result = apiInstance.accountExternalIdCreate(body);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling AccountExternalIdApi#accountExternalIdCreate");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**AccountExternalIdCreate**](AccountExternalIdCreate.md)|  | [optional]

### Return type

[**AccountExternalId**](AccountExternalId.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="accountExternalIdDelete"></a>
# **accountExternalIdDelete**
> accountExternalIdDelete(id)



Remove an Account External id.

### Example
```java
// Import classes:
//import com.statflo.client.ApiClient;
//import com.statflo.client.ApiException;
//import com.statflo.client.Configuration;
//import com.statflo.client.auth.*;
//import com.statflo.client.api.AccountExternalIdApi;

ApiClient defaultClient = Configuration.getDefaultApiClient();


AccountExternalIdApi apiInstance = new AccountExternalIdApi();
String id = "id_example"; // String | 
try {
    apiInstance.accountExternalIdDelete(id);
} catch (ApiException e) {
    System.err.println("Exception when calling AccountExternalIdApi#accountExternalIdDelete");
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

<a name="accountExternalIdGet"></a>
# **accountExternalIdGet**
> AccountExternalId accountExternalIdGet(id)



Retrieve an Account External id.

### Example
```java
// Import classes:
//import com.statflo.client.ApiClient;
//import com.statflo.client.ApiException;
//import com.statflo.client.Configuration;
//import com.statflo.client.auth.*;
//import com.statflo.client.api.AccountExternalIdApi;

ApiClient defaultClient = Configuration.getDefaultApiClient();


AccountExternalIdApi apiInstance = new AccountExternalIdApi();
String id = "id_example"; // String | 
try {
    AccountExternalId result = apiInstance.accountExternalIdGet(id);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling AccountExternalIdApi#accountExternalIdGet");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

[**AccountExternalId**](AccountExternalId.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="accountExternalIdSearch"></a>
# **accountExternalIdSearch**
> AccountExternalIdPaginationResponse accountExternalIdSearch(filter, query, page, perPage, sort)



Search Account External ids.

### Example
```java
// Import classes:
//import com.statflo.client.ApiClient;
//import com.statflo.client.ApiException;
//import com.statflo.client.Configuration;
//import com.statflo.client.auth.*;
//import com.statflo.client.api.AccountExternalIdApi;

ApiClient defaultClient = Configuration.getDefaultApiClient();


AccountExternalIdApi apiInstance = new AccountExternalIdApi();
java.util.HashMap filter = new java.util.HashMap(); // java.util.HashMap | 
String query = "query_example"; // String | 
Integer page = 56; // Integer | 
Integer perPage = 56; // Integer | 
String sort = "sort_example"; // String | 
try {
    AccountExternalIdPaginationResponse result = apiInstance.accountExternalIdSearch(filter, query, page, perPage, sort);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling AccountExternalIdApi#accountExternalIdSearch");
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

[**AccountExternalIdPaginationResponse**](AccountExternalIdPaginationResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="accountExternalIdUpdate"></a>
# **accountExternalIdUpdate**
> AccountExternalId accountExternalIdUpdate(id, body)



Update an Account External id.

### Example
```java
// Import classes:
//import com.statflo.client.ApiClient;
//import com.statflo.client.ApiException;
//import com.statflo.client.Configuration;
//import com.statflo.client.auth.*;
//import com.statflo.client.api.AccountExternalIdApi;

ApiClient defaultClient = Configuration.getDefaultApiClient();


AccountExternalIdApi apiInstance = new AccountExternalIdApi();
String id = "id_example"; // String | 
AccountExternalIdUpdate body = new AccountExternalIdUpdate(); // AccountExternalIdUpdate | 
try {
    AccountExternalId result = apiInstance.accountExternalIdUpdate(id, body);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling AccountExternalIdApi#accountExternalIdUpdate");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **body** | [**AccountExternalIdUpdate**](AccountExternalIdUpdate.md)|  | [optional]

### Return type

[**AccountExternalId**](AccountExternalId.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

