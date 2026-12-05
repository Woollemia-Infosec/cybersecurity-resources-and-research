
# Web Application Security Testing Guide

Maintained by Woollemia InfoSec

## 1. Introduction

This guide provides a structured methodology for assessing web application security. It is intended for authorized security testing and educational purposes.

## 2. Scope and Authorization

Before testing:
- Obtain written authorization.
- Confirm the target domains and applications.
- Define testing boundaries and excluded systems.
- Agree on testing timelines.
- Establish an emergency contact.

## 3. Application Mapping

- Identify application entry points.
- Review publicly accessible pages.
- Identify forms, parameters and API endpoints.
- Understand user roles and access levels.
- Identify authentication mechanisms.

## 4. Authentication Testing

- Review login and logout functionality.
- Assess password policy enforcement.
- Check account lockout protections.
- Review password reset workflows.
- Verify multi-factor authentication where applicable.

## 5. Authorization and IDOR Testing

- Verify access controls for each user role.
- Check whether users can access another user's records.
- Review administrative functionality.
- Validate server-side authorization checks.
- Confirm that restricted resources cannot be accessed directly.

## 6. Input Validation Testing

Assess input handling for:
- Cross-Site Scripting (XSS)
- SQL Injection
- Command Injection
- Server-side input validation weaknesses
- Improper output encoding

Use safe test cases within the approved scope.

## 7. Session Management

- Review session identifier generation.
- Check session rotation after authentication.
- Verify logout invalidates the session.
- Review cookie Secure and HttpOnly attributes.
- Check SameSite cookie configuration.
- Assess session expiration.

## 8. Security Configuration

Review:
- Content Security Policy
- HTTP Strict Transport Security
- X-Content-Type-Options
- X-Frame-Options or frame-ancestors
- TLS configuration
- Unnecessary information disclosure
- Default or exposed configuration files

## 9. File Upload Testing

- Review permitted file types.
- Check file size restrictions.
- Verify server-side file validation.
- Confirm uploaded files cannot execute unexpectedly.
- Review access controls for uploaded content.

## 10. Business Logic Testing

- Review sensitive business workflows.
- Check transaction and payment validation.
- Assess workflow authorization.
- Identify possible abuse of application functionality.
- Verify server-side enforcement of business rules.

## 11. Evidence Collection

For every confirmed finding, record:
- Vulnerability title
- Affected URL or endpoint
- Severity
- Description
- Reproduction steps
- Evidence screenshots
- Business impact
- Recommended remediation

Do not include real user credentials or unnecessary sensitive information in reports.

## 12. Remediation and Retesting

- Provide practical remediation recommendations.
- Discuss findings with authorized stakeholders.
- Retest corrected vulnerabilities.
- Document whether each issue is resolved or remains open.

## 13. Responsible Testing

Perform security testing only on systems with explicit permission. Avoid destructive actions, unauthorized data access and service disruption.

---

Maintained by Woollemia InfoSec  
Website: https://woollemia.com/
