# CertificateAuthorityApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**sign**](CertificateAuthorityApi.md#sign) | **POST** /ca/{account}/{service_id}/sign | Gets a signed certificate from the configured Certificate Authority service.


<a name="sign"></a>
# **sign**
> CertificateJson sign(account, serviceId, csr, ttl, accept)

Gets a signed certificate from the configured Certificate Authority service.

    Gets a signed certificate from the configured Certificate Authority service. The request must include a valid Certificate Signing Request, and a desired TTL in ISO 8601 format. *** IMPORTANT *** This endpoint is part of an early implementation of support for using Conjur as a certificate authority, and is currently available at the Community (or early alpha) level. This endpoint is still subject to breaking changes in the future. 

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **serviceId** | **String**| Name of the Certificate Authority service | [default to null]
 **csr** | **String**|  | [default to null]
 **ttl** | **String**|  | [default to null]
 **accept** | **String**| Setting the Accept header to &#x60;application/x-pem-file&#x60; allows Conjur to respond with a formatted certificate | [optional] [default to null]

### Return type

[**CertificateJson**](..//Models/CertificateJson.md)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json, application/x-pem-file

