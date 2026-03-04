# API Documentation – User Management REST API

> **Reference document for the User Management API under test.**  
> Target: [ReqRes.in](https://reqres.in) — public REST API sandbox  
> Version: 1.0 | Last Updated: 2025

---

## Base URL

```
https://reqres.in/api
```

All endpoints are relative to this base URL.  
For local/staging environments, override `{{base_url}}` in the Postman environment file.

---

## Authentication

| Type         | Header          | Value                        |
|--------------|-----------------|------------------------------|
| Bearer Token | `Authorization` | `Bearer {{auth_token}}`      |
| API Key      | `x-api-key`     | `{{auth_token}}`             |

**Sandbox token:** `reqres-free-v1`  
**Production:** Replace with your real JWT or API key. Store in the environment as `auth_token` — **never hardcode in requests.**

---

## Standard Headers

```
Content-Type: application/json
Accept:       application/json
Authorization: Bearer {{auth_token}}
```

---

## Endpoints

---

### POST /users
**Create a new user**

```
POST https://reqres.in/api/users
```

#### Request Body
```json
{
  "name": "string",   // required – user's full name
  "job":  "string"    // optional – user's job title
}
```

#### Response `201 Created`
```json
{
  "name":      "Alice Smith",
  "job":       "QA Engineer",
  "id":        "297",
  "createdAt": "2025-01-15T10:30:45.123Z"
}
```

#### Field Reference

| Field       | Type   | Description                          |
|-------------|--------|--------------------------------------|
| `name`      | string | User's full name (required)          |
| `job`       | string | Job title (optional)                 |
| `id`        | string | Server-generated unique identifier   |
| `createdAt` | string | ISO 8601 UTC timestamp of creation   |

#### Error Responses

| Status | Cause                             |
|--------|-----------------------------------|
| `400`  | Missing required fields / invalid input |
| `401`  | Missing or invalid auth token     |
| `422`  | Validation error                  |

---

### GET /users/:id
**Retrieve a single user by ID**

```
GET https://reqres.in/api/users/{id}
```

#### Path Parameters

| Parameter | Type    | Required | Description       |
|-----------|---------|----------|-------------------|
| `id`      | integer | Yes      | Unique user ID    |

#### Response `200 OK`
```json
{
  "data": {
    "id":         2,
    "email":      "janet.weaver@reqres.in",
    "first_name": "Janet",
    "last_name":  "Weaver",
    "avatar":     "https://reqres.in/img/faces/2-image.jpg"
  },
  "support": {
    "url":  "https://reqres.in/#support-heading",
    "text": "To keep ReqRes free, contributions towards server costs are appreciated!"
  }
}
```

#### Field Reference – `data` object

| Field        | Type    | Description                    |
|--------------|---------|--------------------------------|
| `id`         | integer | User's unique identifier       |
| `email`      | string  | User's email address           |
| `first_name` | string  | First name                     |
| `last_name`  | string  | Last name                      |
| `avatar`     | string  | URL to user avatar image       |

#### Error Responses

| Status | Cause                 | Body      |
|--------|-----------------------|-----------|
| `404`  | User not found        | `{}`      |
| `401`  | Unauthenticated       | error msg |

---

### GET /users
**Retrieve a paginated list of users**

```
GET https://reqres.in/api/users?page={page}&per_page={per_page}
```

#### Query Parameters

| Parameter  | Type    | Default | Description              |
|------------|---------|---------|--------------------------|
| `page`     | integer | 1       | Page number (1-indexed)  |
| `per_page` | integer | 6       | Items per page (max: 12) |

#### Response `200 OK`
```json
{
  "page":        1,
  "per_page":    6,
  "total":       12,
  "total_pages": 2,
  "data": [
    {
      "id":         1,
      "email":      "george.bluth@reqres.in",
      "first_name": "George",
      "last_name":  "Bluth",
      "avatar":     "https://reqres.in/img/faces/1-image.jpg"
    }
  ],
  "support": { "url": "...", "text": "..." }
}
```

#### Pagination Math
```
total_pages = ceil(total / per_page)
data.length ≤ per_page
```

---

### PUT /users/:id
**Full replace — update all fields of a user**

```
PUT https://reqres.in/api/users/{id}
```

#### Request Body
```json
{
  "name": "string",   // required
  "job":  "string"    // required
}
```

#### Response `200 OK`
```json
{
  "name":      "Updated User Name",
  "job":       "Senior QA Lead",
  "updatedAt": "2025-01-15T10:31:22.456Z"
}
```

> ⚠️ **PUT semantics:** replaces the entire resource. Fields not sent are nulled/removed on a strictly compliant API.

---

### PATCH /users/:id
**Partial update — modify specific fields only**

```
PATCH https://reqres.in/api/users/{id}
```

#### Request Body (any subset of fields)
```json
{
  "job": "Staff Engineer"
}
```

#### Response `200 OK`
```json
{
  "job":       "Staff Engineer",
  "updatedAt": "2025-01-15T10:31:55.789Z"
}
```

> ✅ **PATCH semantics:** only the provided fields are updated. Other fields remain unchanged.

---

### DELETE /users/:id
**Delete a user by ID**

```
DELETE https://reqres.in/api/users/{id}
```

#### Response `204 No Content`
```
(empty body)
```

> REST spec: `204 No Content` with an empty body. A second DELETE on the same resource may return `204` (idempotent) or `404` depending on implementation.

---

## Response Code Reference

| Code  | Meaning              | When Returned                           |
|-------|----------------------|-----------------------------------------|
| `200` | OK                   | Successful GET, PUT, PATCH              |
| `201` | Created              | Successful POST (resource created)      |
| `204` | No Content           | Successful DELETE                       |
| `400` | Bad Request          | Malformed JSON, invalid input           |
| `401` | Unauthorized         | Missing or invalid auth token           |
| `403` | Forbidden            | Valid token but insufficient permissions|
| `404` | Not Found            | Resource with given ID doesn't exist    |
| `422` | Unprocessable Entity | Validation failed on business rules     |
| `429` | Too Many Requests    | Rate limit exceeded                     |
| `500` | Internal Server Error| Server-side crash — **should never be returned for client input errors** |

---

## Error Response Schema

```json
{
  "error":   "Error description string",
  "message": "Detailed human-readable message",
  "code":    400,
  "errors":  [
    {
      "field":   "name",
      "message": "Name is required"
    }
  ]
}
```

---

## Rate Limiting

| Tier     | Limit           | Header               |
|----------|-----------------|----------------------|
| Free     | 100 req/hr      | `X-RateLimit-Remaining` |
| Standard | 1,000 req/hr    | `X-RateLimit-Reset`     |
| Premium  | Unlimited       | -                       |

---

## Environment Variables

| Variable        | Description                        | Set By               |
|-----------------|------------------------------------|----------------------|
| `base_url`      | API base URL                       | Manual / environment |
| `auth_token`    | Bearer token for authentication    | Manual / CI secret   |
| `user_id`       | Created user ID (for CRUD chain)   | TC-C01 test script   |
| `created_email` | Email used in creation             | Pre-request script   |
| `dynamic_name`  | Generated random name              | Pre-request script   |
| `dynamic_job`   | Generated random job title         | Pre-request script   |
| `updated_name`  | Name used in PUT test              | Pre-request script   |
| `patch_job`     | Job used in PATCH test             | Pre-request script   |
| `boundary_name` | 255-char name for boundary test    | Pre-request script   |

---

*API Documentation v1.0 — QA Automation Engineer — 2025*
