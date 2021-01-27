# ResourcesApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getResource**](ResourcesApi.md#getResource) | **GET** /resources/{account}/{kind}/{identifier} | Shows a description of a single resource.
[**getResources**](ResourcesApi.md#getResources) | **GET** /resources | Lists resources within an organization account.
[**getResourcesOnAccount**](ResourcesApi.md#getResourcesOnAccount) | **GET** /resources/{account} | Lists resources within an organization account.
[**getSimilarResourcesOnAccount**](ResourcesApi.md#getSimilarResourcesOnAccount) | **GET** /resources/{account}/{kind} | Lists resources of the same kind within an organization account.


<a name="getResource"></a>
# **getResource**
> Object getResource(account, kind, identifier, permittedRoles, privilege, check, role)

Shows a description of a single resource.

    Details about a single resource. If &#x60;permitted_roles&#x60; and &#x60;privilege&#x60; are given, Conjur lists the roles with the specified privilege on the resource. If &#x60;check&#x60;, &#x60;privilege&#x60; and &#x60;role&#x60; are given, Conjur checks if the specified role has the privilege on the resource. If &#x60;permitted_roles&#x60; and &#x60;check&#x60; are both given, Conjur responds to the &#x60;check&#x60; call ONLY. ##### Permissions Required &#x60;read&#x60; privilege on the resource.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **kind** | **String**| Type of resource | [default to null]
 **identifier** | **String**| ID of the resource for which to get the information about | [default to null]
 **permittedRoles** | **Boolean**| Lists the roles which have the named privilege on a resource. | [optional] [default to null]
 **privilege** | **String**| Level of privilege to filter on. Can only be used in combination with &#x60;permitted_roles&#x60; or &#x60;check&#x60; parameter. | [optional] [default to null]
 **check** | **Boolean**| Check whether a role has a privilege on a resource. | [optional] [default to null]
 **role** | **String**| Role to check privilege on. Can only be used in combination with &#x60;check&#x60; parameter. | [optional] [default to null]

### Return type

[**Object**](..//Models/object.md)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

<a name="getResources"></a>
# **getResources**
> Object getResources(account, kind, search, offset, limit, count, role, actingAs)

Lists resources within an organization account.

    Lists resources within an organization account. In the absence of an &#x60;account&#x60; query parameter, shows results for the account of the authorization token user. If an &#x60;account&#x60; query parameter is given, shows results for the specified account. If a &#x60;kind&#x60; query parameter is given, narrows results to only resources of that kind. If a &#x60;limit&#x60; is given, returns no more than that number of results. Providing an &#x60;offset&#x60; skips a number of resources before returning the rest. In addition, providing an &#x60;offset&#x60; will give &#x60;limit&#x60; a default value of 10 if none other is provided. These two parameters can be combined to page through results. If the parameter &#x60;count&#x60; is &#x60;true&#x60;, returns only the number of items in the list. ##### Text search If the &#x60;search&#x60; parameter is provided, narrows results to those pertaining to the search query. Search works across resource IDs and the values of annotations. It weighs results so that those with matching id or a matching value of an annotation called &#x60;name&#x60; appear first, then those with another matching annotation value, and finally those with a matching  &#x60;kind&#x60;.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [optional] [default to null]
 **kind** | **String**| Type of resource | [optional] [default to null]
 **search** | **String**| Filter resources based on this value by name | [optional] [default to null]
 **offset** | **Integer**| When listing resources, start at this item number. | [optional] [default to null]
 **limit** | **Integer**| When listing resources, return up to this many results. | [optional] [default to null]
 **count** | **Boolean**| When listing resources, if &#x60;true&#x60;, return only the count of the results. | [optional] [default to null]
 **role** | **String**| Retrieves the resources list for a different role if the authenticated role has access | [optional] [default to null]
 **actingAs** | **String**| Retrieves the resources list for a different role if the authenticated role has access | [optional] [default to null]

### Return type

[**Object**](..//Models/object.md)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

<a name="getResourcesOnAccount"></a>
# **getResourcesOnAccount**
> Object getResourcesOnAccount(account, kind, search, offset, limit, count, role, actingAs)

Lists resources within an organization account.

    Lists resources within an organization account. If a &#x60;kind&#x60; query parameter is given, narrows results to only resources of that kind. If a &#x60;limit&#x60; is given, returns no more than that number of results. Providing an &#x60;offset&#x60; skips a number of resources before returning the rest. In addition, providing an &#x60;offset&#x60; will give &#x60;limit&#x60; a default value of 10 if none other is provided. These two parameters can be combined to page through results. If the parameter &#x60;count&#x60; is &#x60;true&#x60;, returns only the number of items in the list. ##### Text search If the &#x60;search&#x60; parameter is provided, narrows results to those pertaining to the search query. Search works across resource IDs and the values of annotations. It weighs results so that those with matching id or a matching value of an annotation called &#x60;name&#x60; appear first, then those with another matching annotation value, and finally those with a matching  &#x60;kind&#x60;.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **kind** | **String**| Type of resource | [optional] [default to null]
 **search** | **String**| Filter resources based on this value by name | [optional] [default to null]
 **offset** | **Integer**| When listing resources, start at this item number. | [optional] [default to null]
 **limit** | **Integer**| When listing resources, return up to this many results. | [optional] [default to null]
 **count** | **Boolean**| When listing resources, if &#x60;true&#x60;, return only the count of the results. | [optional] [default to null]
 **role** | **String**| Retrieves the resources list for a different role if the authenticated role has access | [optional] [default to null]
 **actingAs** | **String**| Retrieves the resources list for a different role if the authenticated role has access | [optional] [default to null]

### Return type

[**Object**](..//Models/object.md)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

<a name="getSimilarResourcesOnAccount"></a>
# **getSimilarResourcesOnAccount**
> Object getSimilarResourcesOnAccount(account, kind, search, offset, limit, count, role, actingAs)

Lists resources of the same kind within an organization account.

    Lists resources of the same kind within an organization account. Kinds of resources include: policy, user, host, group, layer, or variable If a &#x60;limit&#x60; is given, returns no more than that number of results. Providing an &#x60;offset&#x60; skips a number of resources before returning the rest. In addition, providing an &#x60;offset&#x60; will give &#x60;limit&#x60; a default value of 10 if none other is provided. These two parameters can be combined to page through results. If the parameter &#x60;count&#x60; is &#x60;true&#x60;, returns only the number of items in the list. ##### Text search If the &#x60;search&#x60; parameter is provided, narrows results to those pertaining to the search query. Search works across resource IDs and the values of annotations. It weighs results so that those with matching id or a matching value of an annotation called &#x60;name&#x60; appear first, then those with another matching annotation value, and finally those with a matching  &#x60;kind&#x60;.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **kind** | **String**| Type of resource | [default to null]
 **search** | **String**| Filter resources based on this value by name | [optional] [default to null]
 **offset** | **Integer**| When listing resources, start at this item number. | [optional] [default to null]
 **limit** | **Integer**| When listing resources, return up to this many results. | [optional] [default to null]
 **count** | **Boolean**| When listing resources, if &#x60;true&#x60;, return only the count of the results. | [optional] [default to null]
 **role** | **String**| Retrieves the resources list for a different role if the authenticated role has access | [optional] [default to null]
 **actingAs** | **String**| Retrieves the resources list for a different role if the authenticated role has access | [optional] [default to null]

### Return type

[**Object**](..//Models/object.md)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

