# Vectali.Client.Api.DefaultApi

All URIs are relative to *https://api.vectali.com*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**ConvertImage**](DefaultApi.md#convertimage) | **POST** /api/v1/vectorize | Convert a PNG, JPG, GIF, BMP or WebP into SVG |
| [**GetAllowance**](DefaultApi.md#getallowance) | **GET** /api/v1/billing | Read current account allowance |
| [**GetVector**](DefaultApi.md#getvector) | **GET** /api/v1/files/{conversion_id}/{format} | Download an owned vector as SVG, PDF, EPS or DXF |
| [**Health**](DefaultApi.md#health) | **GET** /health | Check service availability |

<a id="convertimage"></a>
# **ConvertImage**
> Conversion ConvertImage (System.IO.Stream image, string idempotencyKey = null)

Convert a PNG, JPG, GIF, BMP or WebP into SVG

Use for user-requested vectorization. Maximum 10 MiB and 4000000 pixels (4096 per side). Requires remaining monthly API allowance or granted API credits. One successful request consumes one conversion. Reuse the same Idempotency-Key and image when retrying. Processing can take up to 240 seconds. Plan-based limits are shared across API keys, browser sessions, legacy routes and MCP. Starter permits 60 requests/minute, 6 conversion/export attempts/minute and one concurrent engine job; larger plans permit 120–300 requests/minute, 12–60 engine attempts/minute and two concurrent engine jobs. See x-vectali-plan-limits and https://vectali.com/docs/api-lifecycle/#rate-limits. PDF/EPS/DXF exports share the engine budget; saved SVG downloads do not. Attempts, including invalid requests and completed retries, count toward the minute budget. RateLimit-Limit, RateLimit-Remaining, RateLimit-Reset and RateLimit-Scope identify the applicable window; Retry-After accompanies 429. Concurrency limits return concurrency_limited and X-Concurrency-Limit. Photos and tiny details may need manual cleanup.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **image** | **System.IO.Stream****System.IO.Stream** | PNG, JPG, GIF, BMP or WebP, up to 10485760 bytes and 4000000 pixels (4096 per side). |  |
| **idempotencyKey** | **string** | Recommended: reuse the same key with identical image bytes when retrying. Different bytes with a completed key return 409 idempotency_conflict. Omission creates a fresh key per call. | [optional]  |

### Return type

[**Conversion**](Conversion.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **400** | Invalid request |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **401** | Invalid or revoked credentials |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **402** | API allowance required |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **403** | Origin or account not permitted |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **409** | Conversion in progress or idempotency conflict |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **413** | Image too large |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **415** | Unsupported image format |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **422** | Image could not be processed |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **429** | Rate or concurrency limited; wait before retrying |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Unexpected service error |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **502** | Engine failure |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **503** | Service temporarily unavailable |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getallowance"></a>
# **GetAllowance**
> BillingSummary GetAllowance ()

Read current account allowance

Read monthly API allowance (apiStarter.remaining), free lifetime API trial conversions (freeApiConversions.remaining), and total non-subscription API credits (apiCredits.available, which combines free trial conversions and apiCredits.granted). Total available conversions is apiStarter.remaining + apiCredits.available; free trials and granted credits work without a subscription. No purchases or changes. Account request limits depend on the active API plan and are shared with legacy routes and MCP; see x-vectali-plan-limits.


### Parameters
This endpoint does not need any parameter.
### Return type

[**BillingSummary**](BillingSummary.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **401** | Invalid or revoked credentials |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **403** | Origin or account not permitted |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **429** | Rate or concurrency limited; wait before retrying |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Unexpected service error |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **503** | Service temporarily unavailable |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getvector"></a>
# **GetVector**
> System.IO.Stream GetVector (Guid conversionId, string format)

Download an owned vector as SVG, PDF, EPS or DXF

Export the saved SVG after validating account ownership. Native PDF/EPS/DXF generation also shares the account engine-attempt and concurrency limits; saved SVG downloads need no engine slot. PDF preserves vector paint; EPS uses a white matte and simplifies mesh paint. DXF exports outlines in millimeters at 96 px/inch. Does not consume another conversion. Account request limits depend on the active API plan and are shared with legacy routes and MCP; see x-vectali-plan-limits.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **conversionId** | **Guid** |  |  |
| **format** | **string** |  |  |

### Return type

**System.IO.Stream**

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: image/svg+xml, application/pdf, application/postscript, image/vnd.dxf, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Vector artwork in the requested format |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **400** | Invalid request |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **401** | Invalid or revoked credentials |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **403** | Origin or account not permitted |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **404** | No owned conversion found |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **429** | Rate or concurrency limited; wait before retrying |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Unexpected service error |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **502** | Engine failure |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **503** | Service temporarily unavailable |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="health"></a>
# **Health**
> Health200Response Health ()

Check service availability

Public service availability probe. Does not expose account information or run a conversion.


### Parameters
This endpoint does not need any parameter.
### Return type

[**Health200Response**](Health200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **403** | Origin or account not permitted |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

