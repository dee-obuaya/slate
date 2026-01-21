---
title: API Reference

language_tabs: # must be one of https://github.com/rouge-ruby/rouge/wiki/List-of-supported-languages-and-lexers
  # - shell
  # - ruby
  # - python
  - javascript

toc_footers:
  # - <a href='#'>Sign Up for a Developer Key</a>
  # - <a href='https://github.com/slatedocs/slate'>Documentation Powered by Slate</a>

includes:
  # - errors

search: true

code_clipboard: true

meta:
  - name: description
    content: Documentation for the DDSA API
---

# Overview

All API responses follow a standardized JSON format with consistent structure, HTTP status codes, and error handling. This ensures predictable behavior across all endpoints.


# Response Structure

## Success Response Format

>Sample success response

```json
{
  "success": true,
  "message": "Request successful",
  "data": { ... },
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

## Error Response Format

>Sample failure response

```json
{
  "success": false,
  "message": "Error description",
  "error_code": "error_type",
  "errors": { ... },
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `success` | boolean | Indicates whether the request was successful |
| `message` | string | Human-readable message describing the response |
| `data` | object/array | Response payload (success responses only) |
| `error_code` | string | Machine-readable error identifier (error responses only) |
| `errors` | object/array | Detailed error information (error responses only) |
| `request_id` | string | Unique identifier for request tracing |
| `timestamp` | string | ISO 8601 formatted timestamp |

## Response Headers

All responses include the following header:

- `X-Request-ID`: Unique identifier matching the `request_id` in the response body

---

# HTTP Status Codes

## 2xx Success

### 200 OK

>**Status code 200**

```json
{
  "success": true,
  "message": "Request successful",
  "data": { ... },
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

Standard response for successful requests.

**Use Cases:**

- Successful GET requests
- Successful data retrieval
- Successful updates

---

### 201 Created

>**Status code 201**

```json
{
  "success": true,
  "message": "Resource created successfully",
  "data": {
    "id": 123,
    "name": "New Resource"
  },
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

Resource successfully created.

**Use Cases:**

- POST requests that create new resources
- Successful registration
- New entity creation

---

### 202 Accepted

>**Status code 202**

```json
{
  "success": true,
  "message": "Request accepted",
  "data": {
    "job_id": "job_abc123",
    "status": "pending"
  },
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```
Request accepted for processing but not yet completed.

**Use Cases:**

- Asynchronous processing
- Batch operations
- Long-running tasks

---

### 204 No Content

>**Status code 204**

**Headers:**
- `X-Request-ID`: Unique request identifier

**Response Body:** Empty

**Use Cases:**

- Successful DELETE operations
- Successful updates with no data to return
- Acknowledgment without content

Request successful with no response body.

---

## 4xx Client Errors

### 400 Bad Request

**Error Code:** `bad_request` or `validation_error`

>**Status code 400**

```json
{
  "success": false,
  "message": "Bad request",
  "error_code": "bad_request",
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

>**With Validation Errors:**

```json
{
  "success": false,
  "message": "Validation failed",
  "error_code": "validation_error",
  "errors": {
    "email": ["The email field is required"],
    "age": ["Age must be at least 18"]
  },
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

The request is malformed or contains invalid parameters.

**Common Causes:**

- Missing required fields
- Invalid data types
- Malformed request body

---

### 401 Unauthorized

**Error Code:** `unauthorized`

>**Status code 401**

```json
{
  "success": false,
  "message": "Unauthorized",
  "error_code": "unauthorized",
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

Authentication is required or has failed.

**Common Causes:**

- Missing authentication token
- Invalid API key
- Expired session
- Missing Authorization header

---

### 403 Forbidden

**Error Code:** `forbidden`

>**Status code 403**

```json
{
  "success": false,
  "message": "Access forbidden",
  "error_code": "forbidden",
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

The authenticated user lacks permission to access the resource.

**Common Causes:**

- Insufficient permissions
- Account restrictions
- IP address blocked
- Resource access denied

---

### 404 Not Found

**Error Code:** `resource_not_found`

>**Status code 404**

```json
{
  "success": false,
  "message": "The specified user has not been found.",
  "error_code": "resource_not_found",
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

The requested resource does not exist.

**Common Causes:**

- Invalid resource ID
- Deleted resource
- Incorrect endpoint URL

---

### 405 Method Not Allowed

**Error Code:** `request_method_not_supported` or `allowed_methods`

>Status code 405

```json
{
  "success": false,
  "message": "The specified request method (DELETE) is not supported for this endpoint. Please check our Documentation and make sure you set the right request method.",
  "error_code": "request_method_not_supported",
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

>**With Allowed Methods:**

```json
{
  "success": false,
  "message": "The specified method must be one of the following: GET, POST, PUT.",
  "error_code": "allowed_methods",
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

The HTTP method is not supported for this endpoint.

**Common Causes:**

- Using POST instead of GET
- Using GET instead of POST
- Attempting unsupported HTTP methods

---

### 409 Conflict

**Error Code:** `conflict`

>**Status code 409**

```json
{
  "success": false,
  "message": "Resource conflict",
  "error_code": "conflict",
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

The request conflicts with the current state of the resource.

**Common Causes:**

- Duplicate entries
- Concurrent modification conflicts
- Business rule violations

---

### 422 Unprocessable Entity

**Error Code:** `validation_error`

>**Status code 422**

```json
{
  "success": false,
  "message": "Validation failed",
  "error_code": "validation_error",
  "errors": {
    "username": [
      "Username is already taken",
      "Username must be at least 3 characters"
    ],
    "password": [
      "Password must contain at least one uppercase letter"
    ]
  },
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

The request is well-formed but contains semantic errors.

**Common Causes:**

- Failed validation rules
- Business logic errors
- Data integrity issues

---

## 5xx Server Errors

### 500 Internal Server Error

**Error Code:** `server_error`

>**Status code 500**

```json
{
  "success": false,
  "message": "Internal server error",
  "error_code": "server_error",
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

An unexpected error occurred on the server.

**Common Causes:**

- Unhandled exceptions
- Database errors
- System failures

**Note:** Use the `request_id` to report issues to support.

---

### 501 Not Implemented

**Error Code:** `unimplemented`

>**Status code 501**

```json
{
  "success": false,
  "message": "This export feature has not been implemented yet.",
  "error_code": "unimplemented",
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

The requested functionality has not been implemented yet.

**Common Causes:**

- Planned but unreleased features
- Deprecated functionality
- Under development endpoints

---

### 503 Service Unavailable

**Error Code:** `temporary_unavailable`

>**Status code 503**

```json
{
  "success": false,
  "message": "Service temporarily unavailable",
  "error_code": "temporary_unavailable",
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

The service is temporarily unavailable.

**Common Causes:**

- Scheduled maintenance
- Server overload
- Temporary outages

**Recommendation:** Implement exponential backoff retry logic.

---

# Error Codes Reference

## Client Error Codes (4xx)

| Error Code | HTTP Status | Description |
|------------|-------------|-------------|
| `uri_not_found` | 404 | The specified URI has not been found |
| `missing_api_token` | 401 | Authorization header (API Token) is missing or invalid |
| `resource_not_found` | 404 | The specified resource does not exist |
| `request_method_not_supported` | 405 | HTTP method not supported for this endpoint |
| `allowed_methods` | 405 | Specific methods are allowed for this endpoint |
| `unsupported_media_type` | 415 | Content-Type should be 'application/json' |
| `unprocessable_entity` | 422 | Missing parameter or attribute error |
| `bad_request` | 400 | Malformed or invalid request |
| `unauthorized` | 401 | Authentication required or failed |
| `forbidden` | 403 | Access to resource is forbidden |
| `conflict` | 409 | Request conflicts with current state |
| `validation_error` | 400/422 | Input validation failed |

## Server Error Codes (5xx)

| Error Code | HTTP Status | Description |
|------------|-------------|-------------|
| `technical_issues` | 500 | Experiencing technical difficulties |
| `unexpected_server_error` | 500 | Unexpected error occurred |
| `unimplemented` | 501 | Feature not yet implemented |
| `temporary_unavailable` | 503 | Service temporarily unavailable |
| `server_error` | 500 | Generic internal server error |

---

# Pagination

For endpoints that return lists, pagination metadata is included:

>Pagination metadata sample

```json
{
  "success": true,
  "message": "Request successful",
  "data": {
    "data": [ ... ],
    "pagination": {
      "total": 150,
      "per_page": 15,
      "current_page": 2,
      "last_page": 10,
      "from": 16,
      "to": 30
    }
  },
  "request_id": "req_679e5f1a2b3c4_a1b2c3d4",
  "timestamp": "2026-01-20T14:30:00+00:00"
}
```

## Pagination Fields

| Field | Type | Description |
|-------|------|-------------|
| `total` | integer | Total number of items |
| `per_page` | integer | Items per page (default: 15) |
| `current_page` | integer | Current page number (1-indexed) |
| `last_page` | integer | Last page number |
| `from` | integer | Index of first item on current page |
| `to` | integer | Index of last item on current page |

---

# CORS Support

All responses include CORS headers for cross-origin requests:

**Response Headers:**

- `Access-Control-Allow-Origin`: Allowed origin(s)
- `Access-Control-Allow-Methods`: GET, POST, PUT, DELETE, PATCH, OPTIONS
- `Access-Control-Allow-Headers`: Content-Type, Authorization, X-Requested-With
- `Access-Control-Allow-Credentials`: true
- `Access-Control-Max-Age`: 86400 (24 hours)

**Preflight Requests:**
OPTIONS requests return 204 No Content with appropriate CORS headers.

---

# Best Practices

## Error Handling

1. **Always check the `success` field** before processing the response
2. **Use `error_code` for programmatic error handling** instead of parsing message strings
3. **Display `message` to end users** for human-readable feedback
4. **Log `request_id`** for debugging and support tickets

## Request Tracing

Include the `request_id` when:

- Reporting bugs to support
- Debugging production issues
- Tracking request flow across services

## Rate Limiting

If you receive multiple 429 or 503 responses:

- Implement exponential backoff
- Cache responses where appropriate
- Review your integration for optimization opportunities

## Authentication

- **API Token:** Include in `Authorization: Bearer {token}` header
- All protected endpoints return 401 if authentication fails

---

# Support

For issues or questions:

1. Check the `request_id` in the response
2. Review the `error_code` and `message`
3. Consult this documentation
4. Contact support with the `request_id` for assistance
