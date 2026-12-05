
# Cloud Security Assessment Guide

Maintained by Woollemia InfoSec

## 1. Introduction

This guide outlines important security areas to assess during authorized cloud security assessments for AWS and Microsoft Azure environments.

## 2. Scope and Asset Discovery

- Obtain authorization for the cloud environment.
- Identify AWS accounts and Azure subscriptions.
- Review cloud architecture.
- Identify virtual machines and cloud resources.
- Document critical assets and services.

## 3. Identity and Access Management (IAM)

- Review user and role permissions.
- Identify excessive privileges.
- Check multi-factor authentication.
- Review service accounts and access keys.
- Assess role-based access controls.
- Verify least-privilege implementation.

## 4. Storage Security

- Review cloud storage permissions.
- Check for publicly accessible storage.
- Assess encryption at rest.
- Review access policies.
- Verify sensitive data protection.

## 5. Network Security

- Review security groups and network security groups.
- Assess firewall configurations.
- Check publicly exposed services.
- Review virtual network segmentation.
- Assess private connectivity.

## 6. Compute and Workload Security

- Review virtual machine configurations.
- Identify outdated operating systems.
- Assess exposed management interfaces.
- Review workload access controls.
- Check security patching practices.

## 7. Logging and Monitoring

- Review cloud activity logs.
- Verify audit logging is enabled.
- Assess security alert configurations.
- Review monitoring coverage.
- Check log retention policies.

## 8. Encryption and Secrets Management

- Review encryption configurations.
- Assess key management practices.
- Check secrets storage.
- Identify exposed credentials.
- Review key rotation policies.

## 9. AWS Security Review

- Review IAM policies and roles.
- Assess S3 bucket permissions.
- Review security groups.
- Check CloudTrail configuration.
- Assess cloud security monitoring.

## 10. Microsoft Azure Security Review

- Review Microsoft Entra ID permissions.
- Assess Azure role assignments.
- Review Storage Account access.
- Check Network Security Groups.
- Assess Azure Activity Logs and monitoring.

## 11. Evidence and Reporting

For every confirmed finding, document:
- Finding title
- Affected cloud resource
- Severity
- Description
- Evidence
- Business impact
- Remediation recommendations

## 12. Remediation and Retesting

Recommend corrective actions, prioritize risks and verify fixes through authorized retesting.

## Disclaimer

Perform cloud security assessments only with explicit authorization and approved access.

---

Maintained by Woollemia InfoSec  
Website: https://woollemia.com/
