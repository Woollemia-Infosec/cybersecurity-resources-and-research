
# AI and LLM Security Assessment Guide

Maintained by Woollemia InfoSec

## 1. Introduction

This guide outlines important security areas to assess in applications powered by Artificial Intelligence (AI) and Large Language Models (LLMs).

## 2. Scope and Authorization

- Identify the AI application and its purpose.
- Understand the model and application architecture.
- Identify connected APIs and external services.
- Define approved testing boundaries.
- Obtain explicit authorization.

## 3. Prompt Injection

- Review how the application handles untrusted prompts.
- Assess whether user input can override intended instructions.
- Check whether external content can influence model behavior.
- Review safeguards for sensitive operations.

## 4. Sensitive Information Disclosure

- Check whether responses expose confidential information.
- Review access controls for retrieved data.
- Assess conversation and session isolation.
- Verify that sensitive information is not unnecessarily retained or exposed.

## 5. Insecure Output Handling

- Review how model-generated output is processed.
- Check output validation and sanitization.
- Assess whether generated content is safely handled by downstream systems.
- Review risks when AI output is used in application workflows.

## 6. Improper Access Control

- Review authorization for AI features.
- Verify access restrictions for connected data sources.
- Check user and tenant separation.
- Assess permissions for AI-powered actions and tools.

## 7. Excessive Agency

- Review the permissions given to AI agents.
- Check whether sensitive actions require user approval.
- Assess restrictions on external tools and integrations.
- Verify that agent actions are logged and monitored.

## 8. Model and Supply Chain Security

- Review model sources and dependencies.
- Assess third-party AI integrations.
- Check model and package integrity.
- Review security updates and dependency management.

## 9. Denial of Service and Resource Consumption

- Review request limits.
- Assess token and resource consumption controls.
- Check protections against automated abuse.
- Review usage monitoring and alerting.

## 10. Logging and Monitoring

- Review AI interaction logging.
- Check sensitive data handling in logs.
- Assess monitoring for suspicious activity.
- Verify appropriate incident response procedures.

## 11. Evidence and Reporting

For every confirmed finding, document:
- Vulnerability title
- Affected AI application or component
- Severity
- Description
- Evidence
- Business impact
- Remediation recommendations

## 12. Remediation and Retesting

Provide practical recommendations and verify security improvements through authorized retesting.

## Disclaimer

Perform AI and LLM security assessments only with explicit authorization.

---

Maintained by Woollemia InfoSec  
Website: https://woollemia.com/
