
# Mobile Application Security Testing Guide

Maintained by Woollemia InfoSec

## 1. Introduction

This guide outlines important security areas to assess during authorized Android and iOS application security testing.

## 2. Application Information

- Identify the application name and version.
- Identify supported Android and iOS versions.
- Review application permissions.
- Understand application functionality.
- Identify backend API communication.

## 3. Data Storage Security

- Check for sensitive information stored locally.
- Review SharedPreferences and local databases on Android.
- Review Keychain usage on iOS.
- Check whether sensitive data is stored in plain text.
- Review cached files and application logs.

## 4. Authentication and Authorization

- Review login and logout functionality.
- Assess password and authentication policies.
- Verify session handling.
- Check authorization for sensitive operations.
- Review biometric authentication implementation.

## 5. Network Communication

- Verify HTTPS communication.
- Review TLS configuration.
- Check certificate validation.
- Assess sensitive information transmitted over the network.
- Review certificate pinning where applicable.

## 6. Platform Security

### Android
- Review AndroidManifest.xml configuration.
- Check exported activities, services and receivers.
- Review application permissions.
- Assess WebView security configuration.
- Check backup and debugging settings.

### iOS
- Review application entitlements.
- Check URL schemes and deep links.
- Review Keychain data protection.
- Assess App Transport Security configuration.
- Check application permissions and privacy controls.

## 7. Code and Runtime Security

- Review application debug settings.
- Check for exposed secrets in application packages.
- Assess insecure cryptographic practices.
- Review runtime security controls.
- Check for unnecessary information disclosure.

## 8. WebView and Deep Link Security

- Review WebView configuration.
- Check URL validation.
- Assess deep link handling.
- Verify that sensitive actions require authorization.
- Review external content loading.

## 9. Evidence and Reporting

For each confirmed finding, document:
- Vulnerability title
- Affected application and version
- Severity
- Description
- Reproduction steps
- Evidence screenshots
- Business impact
- Remediation recommendations

## 10. Remediation and Retesting

Provide practical remediation guidance and verify fixes through authorized retesting.

## Disclaimer

Perform mobile application security testing only with explicit authorization.

---

Maintained by Woollemia InfoSec  
Website: https://woollemia.com/
