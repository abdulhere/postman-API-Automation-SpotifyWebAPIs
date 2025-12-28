# MySpotifyTest – API Test Automation with Postman

This project demonstrates API testing and automation concepts using **Spotify Web APIs** and **Postman**.  
It focuses on real-world authentication handling, token lifecycle management, and meaningful API validations rather than just tool usage.

---

## What This Project Covers

- REST API testing using Postman
- OAuth 2.0 authentication
  - Client Credentials flow (public APIs)
  - Authorization Code flow (user-specific APIs)
- Automated access token refresh using refresh tokens
- Environment-based token management
- Folder-scoped pre-request scripts for clean design
- Response validations using Postman test scripts

---

## Key Concepts Implemented

- Separation of **Auth**, **Public APIs**, and **User APIs**
- Centralized and reusable authentication logic
- Token expiry tracking using absolute timestamps
- Conditional token refresh to avoid unnecessary auth calls
- Happy-path and basic negative validations
- Clean collection structure aligned with real-world API testing practices

---

## Collection Structure

- **Auth**
  - Browser-based authorization
  - OAuth code-to-token exchange
- **PublicAPIs**
  - APIs using Client Credentials token
- **UserAPIs**
  - APIs requiring user context
  - Folder-level pre-request script for token refresh

---

## How to Run

1. Import the Postman collection: `MySpotifyTest.postman_collection.json`
2. Import the environment: `MySpotifyTest.postman_environment.json`
3. Set `client_id` and `client_secret` in the environment
4. Perform one-time authorization to obtain the refresh token
5. Run any API request — access tokens are refreshed automatically when expired

---

## Sample Validations

- HTTP status code checks
- Response time thresholds
- Content-Type validation
- JSON structure verification
- Key field presence checks

---

## Tools & Technologies

- Postman
- REST APIs
- OAuth 2.0
- JavaScript (Postman scripting)

---

## Notes

- No secrets or tokens are committed to the repository
- This project is designed to demonstrate **API testing fundamentals and design thinking**, not to replicate Spotify business logic


## Sample Execution

![Sample API Run](Docs/SampleRun.png)

---
