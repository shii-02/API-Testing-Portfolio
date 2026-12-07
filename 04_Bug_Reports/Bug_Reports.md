# API Bug Reports

This document contains bug reports identified during API testing using Postman and JSONPlaceholder.

---

## BUG-001: API allows creating a post without the required title field

**Related Test Case:** API_TC011

**Severity:** Medium

**Priority:** High

**Environment:** Postman – JSONPlaceholder API

**Preconditions:**
- The API endpoint is accessible.
- Postman is available.

**Steps to Reproduce:**
1. Open Postman.
2. Create a new POST request.
3. Enter the endpoint URL: `https://jsonplaceholder.typicode.com/posts`
4. Select Body → raw → JSON.
5. Enter the following JSON data without the `title` field:

```json
{
  "body": "Learning API Testing",
  "userId": 1
}
```

6. Click the Send button.
7. Check the response status code and response body.

**Expected Result:**

The API should reject the request because the required title field is missing.

**Actual Result:**

The API returned a 201 Created status code, and the response body contained the body, userId, and id fields, but the required title field was missing.

**Status:** Open

---

## BUG-002: API allows creating a post with an invalid userId data type

**Related Test Case:** API_TC012

**Severity:** High

**Priority:** High

**Environment:** Postman – JSONPlaceholder API

**Preconditions:**
- The API endpoint is accessible.
- Postman is available.

**Steps to Reproduce:**
1. Open Postman.
2. Create a new POST request.
3. Enter the endpoint URL: `https://jsonplaceholder.typicode.com/posts`
4. Select Body → raw → JSON.
5. Enter the following JSON data:

```json
{
  "title": "QA Practice",
  "body": "Learning API Testing",
  "userId": "abc"
}
```

6. Click the Send button.
7. Check the response status code and response body.

**Expected Result:**

The API should reject the request because the userId must be a valid number.

**Actual Result:**

The API returned a 201 Created status code and accepted the string value "abc" as the userId.

**Status:** Open

---

**Note:** These findings are based on assumed validation requirements for practice purposes. JSONPlaceholder is a simulated API and does not provide a production validation contract. The findings should not be interpreted as confirmed production defects.
