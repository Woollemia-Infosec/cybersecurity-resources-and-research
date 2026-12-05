
# API Security Assessment Guide

Maintained by Woollemia InfoSec

## 1. Introduction

This guide explains key areas to review during an authorized API security assessment.

## 2. API Discovery and Documentation

- Identify available API endpoints.
- Review API documentation.
- Identify supported HTTP methods.
- Understand request and response structures.
- Identify authentication mechanisms.

## 3. Authentication Testing

- Review authentication requirements.
- Check token validation.
- Assess JWT implementation.
- Review token expiration and renewal.
- Verify authentication on sensitive endpoints.

## 4. Authorization Testing

- Review object-level authorization (BOLA).
- Check function-level authorization.
- Verify role-based access controls.
- Ensure users cannot access unauthorized records.
- Validate server-side permission enforcement.

## 5. Input Validation

- Review parameter validation.
- Check data type and length restrictions.
- Assess unexpected input handling.
- Review injection risks.
- Verify server-side validation.

## 6. Rate Limiting

- Check request throttling.
- Review login and OTP request limits.
- Assess protection against automated abuse.
- Verify appropriate error responses.

## 7. Data Exposure

- Check whether API responses expose sensitive information.
- Review unnecessary personal data.
- Assess error messages.
- Verify sensitive information is not included in logs or responses unnecessarily.

## 8. API Configuration

- Review CORS configuration.
- Check HTTPS enforcement.
- Assess HTTP methods.
- Review security headers.
- Check API versioning and deprecated endpoints.

## 9. Evidence and Reporting

For each confirmed finding, document:
- Vulnerability name
- Affected endpoint
- Severity
- Description
- Reproduction steps
- Evidence
- Business impact
- Remediation

## 10. Remediation and Retesting

Provide remediation guidance and verify fixes through authorized retesting.

## Disclaimer

Perform API security testing only with explicit authorization.

---

Maintained by Woollemia InfoSec  
Website: https://woollemia.com/
