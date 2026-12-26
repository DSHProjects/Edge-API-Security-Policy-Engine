# Edge Policy Gateway

A Java-based edge security policy simulator that evaluates incoming requests through a defense-in-depth security pipeline. The project combines IP-based rate limiting, token authentication, Broken Object Level Authorization (BOLA) protection, and request schema validation to determine whether requests should be allowed or denied.

## Overview

This project simulates how an API gateway can protect backend services by checking incoming requests before they reach the application.

Each request passes through multiple security checks. If a request fails any check, the gateway denies it with an appropriate status code and reason.

## Features

- **IP-Based Rate Limiting:** Implements a token bucket algorithm to limit requests per IP address, with configurable bucket capacity and refill rate.
- **Token Authentication:** Validates request tokens against registered users and their assigned roles.
- **BOLA Protection:** Prevents users from accessing resources owned by other users while allowing administrators to access resources.
- **Schema Validation:** Uses positive allowlist validation to ensure requests contain only permitted fields and valid values.
- **Defense-in-Depth Pipeline:** Processes requests through multiple security layers in a defined order.
- **Request Statistics:** Tracks allowed requests, denied requests, rate limits, authentication failures, and schema validation failures.

## Security Pipeline

Every request is evaluated in the following order:

1. **Rate Limiting** – Checks whether the request's IP address has available tokens.
2. **Authentication & Authorization** – Verifies the user's token and checks resource ownership.
3. **Schema Validation** – Ensures the request method, route, and body follow the expected format.
4. **Decision** – Returns an allow or deny result with an HTTP-style status code and reason.

## HTTP-Style Responses

| Status Code | Result | Description |
|---|---|---|
| 200 | ALLOW | Request passed all security checks. |
| 400 | SCHEMA_INVALID | Request body or format is invalid. |
| 401 | UNAUTHENTICATED | Missing or invalid authentication token. |
| 403 | BOLA_FORBIDDEN | User attempted to access another user's resource. |
| 403 | UNKNOWN_ROUTE | Requested route is not supported. |
| 429 | RATE_LIMIT | IP address exceeded its request limit. |

## Request Validation Rules

The simulator supports the following request rules:

**GET Requests**
- Request body must be empty or `-`.

**POST Requests**
- Must target an `/orders/` route.
- Must contain exactly two required fields: `item` and `amount`.
- Duplicate or unrecognized fields are rejected.
- `item` must contain 1–32 characters using letters, numbers, underscores, or hyphens.
- `amount` must be an integer between 1 and 10,000.

## Technologies Used

- Java
- Java Collections Framework
- HashMap and HashSet
- Token Bucket Algorithm
- Authentication and Authorization
- Input Validation
- API Security Concepts

## Project Structure

```text
Edge-Policy-Gateway/
├── Main.java
├── EdgePolicy.java
├── traces/
│   └── sample.trace
└── README.md
```

## Running the Project

**Requirements**
- Java Development Kit (JDK)

**1. Compile the source files**

```bash
javac Main.java EdgePolicy.java
```

**2. Run the simulator**

```bash
java Main traces/sample.trace
```

The program reads requests from a trace file, evaluates each request, and prints the results to the terminal.

## Trace File Format

The simulator uses a text-based trace file to configure rate limits, register authentication tokens, and define incoming requests.

Example:

```text
# Configure bucket capacity and refill rate
BUCKET 5 1.0

# Register tokens: TOKEN token userId role
TOKEN user-token-1 user1 user
TOKEN admin-token admin1 admin

# Requests: REQ timestampMs ip token method path body
REQ 1000 192.168.1.10 user-token-1 GET /users/user1 -
REQ 1100 192.168.1.10 user-token-1 GET /users/user2 -
REQ 1200 192.168.1.20 user-token-1 POST /orders/user1 item=Laptop;amount=2
REQ 1300 192.168.1.30 admin-token GET /users/user2 -
```

## Example Output

```text
ALLOW req=0 ip=192.168.1.10 user=user1 method=GET path=/users/user1 status=200
DENY req=1 ip=192.168.1.10 method=GET path=/users/user2 status=403 reason=BOLA_FORBIDDEN
ALLOW req=2 ip=192.168.1.20 user=user1 method=POST path=/orders/user1 status=200
ALLOW req=3 ip=192.168.1.30 user=admin1 method=GET path=/users/user2 status=200

STATS total=4 allowed=3 denied=1 rate_limited=0 auth_denied=1 schema_denied=0
```

*Output shown is an illustrative example.*

## What I Learned

Through this project, I gained practical experience implementing API security concepts in Java. I worked with token bucket rate limiting, authentication, resource ownership checks, and strict input validation. I also learned how multiple security layers work together to protect backend services and how to evaluate requests using a structured defense-in-depth approach.

---

**Project Focus:** API Security · Rate Limiting · Authentication · Authorization · Input Validation