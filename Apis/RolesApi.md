# RolesApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**addMember**](RolesApi.md#addMember) | **POST** /roles/{account}/{kind}/{identifier} | Update or modify an existing role membership
[**deleteMember**](RolesApi.md#deleteMember) | **DELETE** /roles/{account}/{kind}/{identifier} | Deletes an existing role membership
[**getRole**](RolesApi.md#getRole) | **GET** /roles/{account}/{kind}/{identifier} | Get role information


<a name="addMember"></a>
# **addMember**
> addMember(account, kind, identifier, members, member)

Update or modify an existing role membership

    Updates or modifies an existing role membership. If a role A is granted to a role B, then role A is said to have role B as a member. These relationships are described in the “members” portion of the returned JSON. When the &#x60;members&#x60; query parameter is provided, you will get the members of a role. When the &#x60;members&#x60; and &#x60;member&#x60; query parameters are provided, the role specfified by &#x60;member&#x60; will be added as a member of the role specified in the endpoint URI. 

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **kind** | **String**| Type of resource | [default to null]
 **identifier** | **String**| ID of the role for which to get the information about | [default to null]
 **members** | **String**| Returns a list of the Role&#39;s members. | [default to null]
 **member** | **String**| The identifier of the Role to be added as a member. | [default to null]

### Return type

null (empty response body)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

<a name="deleteMember"></a>
# **deleteMember**
> deleteMember(account, kind, identifier, members, member)

Deletes an existing role membership

    Deletes an existing role membership. If a role A is granted to a role B, then role A is said to have role B as a member. These relationships are described in the “members” portion of the returned JSON. When the &#x60;members&#x60; query parameter is provided, you will get the members of a role. When the &#x60;members&#x60; and &#x60;member&#x60; query parameters are provided, the role specfified by &#x60;member&#x60; will be removed as a member of the role specified in the endpoint URI. 

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **kind** | **String**| Type of resource | [default to null]
 **identifier** | **String**| ID of the role for which to get the information about | [default to null]
 **members** | **String**| Returns a list of the Role&#39;s members. | [default to null]
 **member** | **String**| The identifier of the Role to be added as a member. | [default to null]

### Return type

null (empty response body)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

<a name="getRole"></a>
# **getRole**
> Object getRole(account, kind, identifier, all, memberships, members, offset, limit, count, search, graph)

Get role information

    Gets detailed information about a specific role, including the role members. If a role A is granted to a role B, then role A is said to have role B as a member. These relationships are described in the “members” portion of the returned JSON. ##### Listing members If &#x60;members&#x60; is provided, you will get the members of a role. If a &#x60;kind&#x60; query parameter is given, narrows results to only resources of that kind. If a &#x60;limit&#x60; is given, returns no more than that number of results. Providing an &#x60;offset&#x60; skips a number of resources before returning the rest. In addition, providing an &#x60;offset&#x60; will give limit a default value of 10 if none other is provided. These two parameters can be combined to page through results. If the parameter &#x60;count&#x60; is true, returns only the number of items in the list. ##### Text search If the search parameter is provided, narrows results to those pertaining to the search query. Search works across resource IDs and the values of annotations. It weights results so that those with matching id or a matching value of an annotation called name appear first, then those with another matching annotation value, and finally those with a matching kind. ##### Parameter Priority If Conjur is given any combination of optional parameters, it responds with ONLY results for the parameter of the highest priority. 1. &#x60;graph&#x60; 2. &#x60;all&#x60; 3. &#x60;memberships&#x60; 4. &#x60;members&#x60; 

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **kind** | **String**| Type of resource | [default to null]
 **identifier** | **String**| ID of the role for which to get the information about | [default to null]
 **all** | **String**| Returns an array of Role IDs representing all role memberships, expanded recursively. | [optional] [default to null]
 **memberships** | **String**| Returns all direct role memberships (members not expanded recursively). | [optional] [default to null]
 **members** | **String**| Returns a list of the Role&#39;s members. | [optional] [default to null]
 **offset** | **Integer**| When listing members, start at this item number. | [optional] [default to null]
 **limit** | **Integer**| When listing members, return up to this many results. | [optional] [default to null]
 **count** | **Boolean**| When listing members, if &#x60;true&#x60;, return only the count of members. | [optional] [default to null]
 **search** | **String**| When listing members, the results will be narrowed to only those matching the provided string | [optional] [default to null]
 **graph** | **String**| If included in the query returns a graph view of the role | [optional] [default to null]

### Return type

[**Object**](..//Models/object.md)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

