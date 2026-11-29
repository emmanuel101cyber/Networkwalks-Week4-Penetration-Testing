# Networkwalks Week 4 – Web Application Penetration Testing

### Mediroza General Hospital | Black-Box Security Assessment

![Project](https://img.shields.io/badge/Project-Penetration%20Testing-blue?style=for-the-badge)
![Methodology](https://img.shields.io/badge/Methodology-Black--Box-orange?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Web%20Application-purple?style=for-the-badge)
![Tools](https://img.shields.io/badge/Tools-Kali%20Linux-red?style=for-the-badge)
![Documentation](https://img.shields.io/badge/Documentation-Completed-success?style=for-the-badge)
![GitHub](https://img.shields.io/badge/Hosted%20On-GitHub-black?style=for-the-badge)

---

## 1. Project Overview

This repository documents my practical participation in the **Networkwalks Week 4 Penetration Testing Programme**, involving a black-box web application security assessment of the publicly accessible Mediroza General Hospital website.

The assessment focused on identifying potential security weaknesses within the application's publicly observable components, examining authentication-related behaviour, evaluating access restrictions, and documenting the potential security and business implications of identified findings.

The project follows a structured penetration-testing workflow, progressing through reconnaissance, exploitation, impact analysis, and final reporting.

Beyond identifying potential vulnerabilities, this assessment emphasises technical evidence, responsible security testing, risk evaluation, and practical remediation recommendations.

| Project Information | Details |
|---|---|
| Programme | Networkwalks Week 4 |
| Assessment Type | Black-Box Web Application Penetration Testing |
| Target Application | Mediroza General Hospital |
| Target URL | `https://medirozahospital.com` |
| Testing Environment | Kali Linux |
| Primary Focus | Web Application Security |
| Documentation Platform | GitHub |

---

## 2. Assessment Objectives

The primary objectives of this assessment were to:

- Identify publicly exposed application resources and directories.
- Examine the security of patient-facing application endpoints.
- Evaluate authentication-related behaviour and access restrictions.
- Identify potential information disclosure vulnerabilities.
- Examine application error-handling behaviour.
- Assess the potential confidentiality, integrity, and availability implications of identified weaknesses.
- Develop practical recommendations for improving application security.
- Produce professional technical documentation and a consolidated penetration-testing report.

---

## 3. Assessment Scope

The assessment focused on the publicly accessible web application and its observable components.

### In-Scope Areas

- Public-facing website resources.
- Patient application directories.
- Patient login functionality.
- Patient portal endpoints.
- Patient download functionality.
- Application error responses.
- Directory and resource access behaviour.
- Available evidence relating to potentially sensitive organisational information.

### Out-of-Scope Activities

- Social engineering.
- Denial-of-service testing.
- Testing unrelated third-party infrastructure.
- Unauthorised testing of systems outside the defined target.
- Destructive modification or deletion of application data.

### Assessment Limitations

The assessment was conducted without a dedicated isolated testing environment or dedicated test credentials.

Some findings, particularly authentication-related observations and the supplied database backup, require further independent validation.

Findings should therefore be interpreted according to their documented evidence and validation status.

---

## 4. Assessment Methodology

The assessment followed a structured penetration-testing approach.

### 4.1 Reconnaissance

The initial phase involved gathering publicly available information about the target application, identifying its observable technologies, and reviewing publicly accessible resources.

### 4.2 Exploitation and Security Testing

Selected application behaviours were examined to identify and assess potential security weaknesses.

The testing focused on directory exposure, authentication-related behaviour, access restrictions, application responses, and information disclosure.

### 4.3 Impact Analysis

Identified findings were evaluated based on their potential technical and business consequences.

The analysis considered confidentiality, integrity, availability, business exposure, and remediation priorities.

### 4.4 Final Reporting

The final phase consolidated the assessment observations, supporting evidence, risk assessments, limitations, and recommended security improvements into a formal penetration-testing report.

---

## 5. Technical Findings Summary

The assessment documented several security observations involving directory exposure, authentication-related behaviour, database error disclosure, and potentially sensitive organisational information.

| ID | Finding | Assessment Status |
|---|---|---|
| F-01 | Patient Directory Listing Exposure | Observed |
| F-02 | Patient Reports Directory Access Restriction | Restriction Observed |
| F-03 | Patient Download Endpoint Authentication Redirect | Redirect Observed |
| F-04 | Patient Portal Authentication Redirect | Redirect Observed |
| F-05 | Patient Error Log Access Restriction | Restriction Observed |
| F-06 | Database Error Information Disclosure | Observed |
| F-07 | Patient Portal Authentication Weakness | Provisional |
| F-08 | Potential Exposure of Staff and Shareholder Records | Provisional |

### Key Observations

**Patient Directory Listing Exposure**

The patient application directory returned a directory listing that disclosed the names of several application resources.

**Access-Control Behaviour**

Some patient-facing resources returned HTTP 403 Forbidden or HTTP 302 redirect responses when accessed without authentication.

**Database Error Disclosure**

Malformed input to the patient login functionality produced a database-related error containing SQL syntax information.

**Authentication-Related Weakness**

A patient portal authentication weakness was reported during the assessment. Independent controlled validation is still required.

**Sensitive Information Handling**

A supplied database backup containing staff and shareholder information was reviewed. Its public accessibility and production origin were not independently established.

---

## 6. Tools and Technologies

The assessment involved the use of cybersecurity tools and command-line utilities for information gathering, application inspection, and evidence documentation.

| Tool / Technology | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| Nmap | Network and service reconnaissance |
| Zenmap | Graphical interface for Nmap |
| WhatWeb | Web technology identification |
| WHOIS | Domain registration information gathering |
| cURL | HTTP request and response inspection |
| Web Browser | Application behaviour and resource inspection |
| GitHub | Version control and technical documentation |
| Markdown | Report writing and evidence organisation |

---

## 7. Risk Assessment

The assessment considered the potential impact of identified findings across three fundamental information security principles.

- **Confidentiality:** Protection against unauthorised disclosure of information.
- **Integrity:** Protection against unauthorised modification of information.
- **Availability:** Ensuring legitimate users can access services when required.

### Risk Prioritisation

| Priority | Finding | Recommended Action |
|---|---|---|
| High | Patient directory listing exposure | Disable directory indexing and review resource permissions. |
| High – Provisional | Patient portal authentication weakness | Conduct controlled validation and review authentication controls. |
| High – Provisional | Potential staff and shareholder backup exposure | Verify backup provenance and investigate storage locations. |
| Medium | Database error information disclosure | Implement secure error handling and review database queries. |
| Informational | Patient reports directory access restriction | Validate individual document authorisation. |
| Informational | Patient download authentication redirect | Review document-level access enforcement. |
| Informational | Patient portal authentication redirect | Review session and authorisation controls. |
| Informational | Patient error log access restriction | Maintain protected log storage and permissions. |

---

## 8. Recommended Security Improvements

The following improvements were identified as important remediation priorities:

1. Disable directory indexing on sensitive application directories.
2. Strengthen authentication and session-management mechanisms.
3. Enforce server-side authorisation checks on protected resources.
4. Use parameterised SQL queries and prepared statements.
5. Prevent detailed database errors from being displayed to unauthenticated users.
6. Store sensitive database backups outside publicly accessible directories.
7. Encrypt sensitive backups and restrict access.
8. Implement centralised application security logging and monitoring.
9. Conduct regular vulnerability assessments and penetration tests.
10. Establish a secure software development and maintenance process.

---

## 9. Evidence and Documentation

Technical evidence was organised alongside the exploitation documentation.

Screenshots provide supporting context for the observations recorded during the assessment.

Evidence was named systematically to make individual observations easier to identify and reference.

Sensitive information must remain redacted. Raw database backups, credentials, patient records, and personally identifiable information must not be published in this repository.

---

## 10. Project Deliverables

The project produced the following assessment documentation:

| Deliverable | Description |
|---|---|
| Reconnaissance Report | Initial information gathering and target discovery. |
| Exploitation Report | Technical observations, security testing results, and supporting evidence. |
| Impact Analysis Report | Evaluation of potential technical and business consequences. |
| Final Penetration Test Report | Consolidated findings, assessment limitations, and remediation recommendations. |

---

## 11. Key Learning Outcomes

This assessment provided practical exposure to several areas of web application security.

Key learning areas included:

- Understanding the penetration-testing lifecycle.
- Conducting black-box security assessments.
- Identifying publicly exposed web resources.
- Interpreting HTTP response codes and application behaviour.
- Understanding authentication and access-control mechanisms.
- Recognising database error information disclosure.
- Evaluating the security implications of sensitive information exposure.
- Collecting and organising technical evidence.
- Performing risk and impact analysis.
- Writing structured penetration-testing reports.
- Communicating technical findings and remediation recommendations.

The project also reinforced the importance of distinguishing confirmed vulnerabilities from observations that require additional validation.

---

## 12. Disclaimer

This repository was created for cybersecurity education, professional development, and authorised assessment documentation under the Networkwalks Week 4 programme.

All testing activities were intended to remain within the defined assessment scope.

The documentation reflects the evidence and observations available during the assessment. Provisional findings are explicitly identified and should not be interpreted as independently confirmed compromises.

No sensitive patient information, credentials, or unredacted personal records should be distributed through this repository.

---

## 13. Conclusion

The Networkwalks Week 4 Penetration Testing Project provided an opportunity to apply practical web application security assessment techniques within a structured testing workflow.

Through reconnaissance, exploitation analysis, impact assessment, and final reporting, the project examined several security-related behaviours associated with the target application.

Beyond identifying potential weaknesses, the assessment emphasised evidence-based reporting, responsible handling of sensitive information, risk prioritisation, and actionable remediation.

This repository represents the technical documentation and practical learning outcomes of the assessment.

---

### Project Information

**Project:** Networkwalks Week 4 – Web Application Penetration Testing

**Assessment Type:** Black-Box Web Application Security Assessment

**Target:** Mediroza General Hospital

**Documentation:** Reconnaissance, Exploitation, Impact Analysis and Final Report

**Status:** Assessment Documentation Completed

**Author:** Oluwaferanmi Idowu

---
