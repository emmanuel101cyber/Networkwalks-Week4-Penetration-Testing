# FINAL PENETRATION TEST REPORT

## Mediroza General Hospital – Web Application Security Assessment

| Report Information | Details |
|---|---|
| **Assessment Type** | Black-Box Web Application Penetration Test |
| **Target Application** | Mediroza General Hospital |
| **Target Domain** | `https://medirozahospital.com` |
| **Assessment Programme** | Networkwalks Week 4 Penetration Testing |
| **Testing Approach** | Black-Box Security Assessment |
| **Primary Focus** | Web Application Security and Authentication Controls |
| **Report Classification** | Confidential – Security Assessment |
| **Report Date** | 29 November 2026 |
| **Prepared By** | Penetration Testing Assessment Team |

---

# 1. EXECUTIVE SUMMARY

## 1.1 Overview

This report presents the results of a black-box web application security assessment conducted against the publicly accessible web application associated with Mediroza General Hospital.

The assessment was undertaken as part of the Networkwalks Week 4 Penetration Testing programme, with the objective of identifying potential security weaknesses, evaluating the effectiveness of existing security controls, and assessing the potential business and technical consequences of identified exposures.

The assessment focused on the application's publicly accessible components, including patient-facing directories, authentication endpoints, application responses, and other observable web resources.

The testing identified several security concerns involving directory exposure, authentication-related behaviour, database error disclosure, and the handling of potentially sensitive information.

The findings indicate that certain application resources and security controls require further investigation and remediation. Particular attention should be given to access control, authentication enforcement, information disclosure, and the protection of sensitive records.

However, not every observation could be independently validated as a confirmed security compromise. Findings whose evidence or source could not be independently established are explicitly identified as provisional or requiring further verification.

## 1.2 Overall Security Assessment

Based on the available assessment evidence, the application demonstrates security weaknesses that warrant remediation and further validation.

The most significant areas of concern are:

- Exposure of the patient directory structure.
- Authentication-related weaknesses requiring validation.
- Database error information disclosure.
- Potential exposure of sensitive organisational records.
- The need for stronger access-control enforcement and security monitoring.

The overall assessment should be treated as a preliminary security evaluation rather than confirmation of a complete compromise of the hospital's systems or production databases.

## 1.3 Key Assessment Outcomes

| Assessment Area | Result |
|---|---|
| Public Directory Exposure | Observed |
| Patient Reports Directory Access | Access restriction observed |
| Patient Download Endpoint | Authentication redirect observed |
| Patient Portal Endpoint | Authentication redirect observed |
| Error Log Access | Access restriction observed |
| Database Error Disclosure | Observed |
| Patient Authentication Weakness | Reported; independent validation required |
| Staff and Shareholder Database Backup | Supplied backup reviewed; public exposure not independently established |
| Data Integrity Compromise | Not established |
| Service Availability Impact | Not established |

---

# 2. ASSESSMENT OBJECTIVES

The primary objectives of this assessment were to:

1. Identify publicly accessible web application resources and potential information exposure.
2. Evaluate the behaviour of patient-facing authentication endpoints.
3. Assess whether access restrictions were consistently enforced.
4. Identify application error messages that could disclose implementation or database information.
5. Examine available evidence relating to potentially sensitive organisational information.
6. Evaluate the potential confidentiality, integrity, and availability implications of identified weaknesses.
7. Provide actionable recommendations to improve the application's security posture.

---

# 3. SCOPE OF ASSESSMENT

## 3.1 In-Scope Target

The assessment focused on the following publicly accessible web application:

**Target:** `https://medirozahospital.com`

The assessment considered publicly observable application components associated with the target, including:

- Public-facing website resources.
- Patient-facing application directories.
- Patient authentication endpoints.
- Patient portal resources.
- Patient download functionality.
- Observable application error responses.
- Publicly accessible directory and resource behaviour.

## 3.2 Assessment Boundaries

The assessment was conducted within the stated black-box assessment scope.

The following activities were outside the intended assessment scope:

- Social engineering.
- Denial-of-service testing.
- Testing unrelated third-party infrastructure.
- Unauthorised access to systems outside the defined target.
- Destructive modification or deletion of application data.

The assessment did not establish access to the hospital's internal network or independently verify the security of its wider infrastructure.

## 3.3 Assessment Limitations

The assessment was performed without an isolated testing environment, dedicated test credentials, or a confirmed production-equivalent dataset.

Consequently, certain application behaviours could not be independently reproduced under controlled conditions.

This limitation is particularly relevant to authentication-related observations and the supplied database backup discussed in this report.

---

# 4. METHODOLOGY

The assessment followed a structured penetration-testing workflow.

## 4.1 Reconnaissance and Information Gathering

The initial phase involved collecting publicly observable information about the target application.

Activities included:

- Reviewing publicly accessible website resources.
- Identifying application technologies and observable metadata.
- Examining publicly referenced application endpoints.
- Reviewing available sitemap information.
- Identifying potential application entry points.

## 4.2 Enumeration

The enumeration phase focused on identifying application directories, resources, and accessible endpoints.

The assessment examined:

- Patient-facing directories.
- Report-related resources.
- Download functionality.
- Authentication-related endpoints.
- Application error-handling behaviour.

## 4.3 Exploitation and Security Validation

The exploitation phase examined selected application behaviours to determine whether potential weaknesses could be demonstrated.

The available evidence included:

- HTTP response codes and redirects.
- Directory listing behaviour.
- Access restriction responses.
- Database-related error messages.
- Authentication-related observations.
- Supplied database backup material.

Testing results were interpreted according to the strength and reliability of the available evidence.

## 4.4 Impact Analysis

The impact analysis evaluated the potential consequences of identified weaknesses across three primary security dimensions:

- **Confidentiality:** Potential unauthorised disclosure of information.
- **Integrity:** Potential unauthorised modification of information.
- **Availability:** Potential disruption or denial of legitimate access to services.

Business implications and remediation priorities were also considered.

---

# 5. CONSOLIDATED SECURITY FINDINGS

The following table summarises the principal observations from the assessment.

| Finding | Observation | Assessment Status | Priority |
|---|---|---|---|
| F-01 | Patient directory listing exposure | Observed | High |
| F-02 | Patient reports directory access restriction | Restriction observed; individual document controls require validation | Informational |
| F-03 | Patient download endpoint authentication redirect | Authentication redirect observed | Informational |
| F-04 | Patient portal authentication redirect | Authentication redirect observed | Informational |
| F-05 | Patient error log access restriction | Restriction observed | Informational |
| F-06 | Database error information disclosure | Observed | Medium |
| F-07 | Patient portal authentication weakness | Reported; independent validation required | High – Provisional |
| F-08 | Staff and shareholder database backup exposure | Supplied backup reviewed; source and public exposure unverified | High – Provisional |

**Important:** These priorities are assessment recommendations, not independently confirmed exploitability ratings. The provisional findings require additional validation before being treated as confirmed vulnerabilities.

---

# 6. DETAILED FINDINGS

## 6.1 F-01 – Patient Directory Listing Exposure

**Severity:** High  
**Status:** Observed  
**Affected Resource:** `/patient/`

### Description

The patient-facing application directory was observed returning a directory listing instead of restricting access to the directory index.

The response exposed the names of several resources, including:

- `reports/`
- `download.php`
- `error_log`
- `login.php`
- `logout.php`
- `portal.php`

This behaviour provides unauthenticated visitors with information about the application's internal directory structure and available patient-facing resources.

Although directory listing does not independently demonstrate access to the contents of every listed resource, it unnecessarily exposes application structure.

### Potential Impact

An attacker could use the disclosed resource names to identify additional application entry points and focus subsequent security assessments on potentially sensitive functionality.

Where directory-level exposure is combined with weaknesses in access-control enforcement, the risk of unauthorised information access may increase.

### Recommendation

- Disable directory indexing on web server directories.
- Configure explicit index files where appropriate.
- Restrict direct access to sensitive application resources.
- Review web server configuration for unintended directory exposure.
- Apply consistent access-control policies to patient-facing resources.

### Supporting Evidence

`03-01-patient-directory-listing.png`

---

## 6.2 F-02 – Patient Reports Directory Access Restriction

**Severity:** Informational  
**Status:** Access restriction observed  
**Affected Resource:** `/patient/reports/`

### Description

An unauthenticated request to the patient reports directory returned an HTTP 403 Forbidden response.

This indicates that the server restricted the directory request during the assessment.

However, this response alone does not establish whether every individual document within the directory is protected against direct access.

### Potential Impact

If individual report files are not independently protected, users may potentially access sensitive documents through direct resource requests.

### Recommendation

- Enforce authentication and authorisation at the individual document level.
- Prevent direct public access to sensitive report files.
- Store confidential documents outside publicly accessible web directories.
- Implement server-side permission checks before serving patient documents.

### Supporting Evidence

`03-02-patient-reports-directory-access.png`

---

## 6.3 F-03 – Patient Download Endpoint Authentication Redirect

**Severity:** Informational  
**Status:** Authentication redirect observed  
**Affected Resource:** `/patient/download.php`

### Description

An unauthenticated request to the patient download endpoint returned an HTTP 302 redirect to the patient login page.

This indicates that the endpoint applied an authentication-related restriction to the tested unauthenticated request.

The assessment did not independently establish whether the endpoint consistently enforces authorisation for every document identifier or download request.

### Recommendation

- Enforce server-side authentication and authorisation checks.
- Validate document ownership before processing downloads.
- Prevent insecure direct object references.
- Ensure that download URLs cannot be used to retrieve another user's documents.
- Log and monitor unauthorised document access attempts.

### Supporting Evidence

`03-03-patient-download-authentication-redirect.png`

---

## 6.4 F-04 – Patient Portal Authentication Redirect

**Severity:** Informational  
**Status:** Authentication redirect observed  
**Affected Resource:** `/patient/portal.php`

### Description

An unauthenticated request to the patient portal endpoint returned an HTTP 302 redirect to the patient login page.

This demonstrates that the tested unauthenticated request was redirected to the authentication interface.

The response does not, by itself, establish the effectiveness of the portal's complete session-management or authorisation mechanisms.

### Recommendation

- Enforce authentication on all protected portal resources.
- Validate session state on every protected request.
- Implement secure session expiration and invalidation.
- Apply appropriate session cookie security attributes.
- Ensure that sensitive patient information is never returned before successful authorisation.

### Supporting Evidence

`03-04-patient-portal-authentication-redirect.png`

---

## 6.5 F-05 – Patient Error Log Access Restriction

**Severity:** Informational  
**Status:** Access restriction observed  
**Affected Resource:** `/patient/error_log`

### Description

A request to the patient error log resource returned an HTTP 403 Forbidden response.

This indicates that direct access to the tested error log resource was restricted.

The assessment did not retrieve or inspect the contents of the error log.

### Recommendation

- Store application logs outside publicly accessible directories.
- Restrict log access to authorised administrators.
- Apply appropriate file-system permissions.
- Ensure application errors do not expose sensitive information to unauthenticated users.
- Establish secure log retention and monitoring procedures.

### Supporting Evidence

`03-05-patient-error-log-access-denied.png`

---

## 6.6 F-06 – Database Error Information Disclosure

**Severity:** Medium  
**Status:** Observed  
**Affected Resource:** Patient login functionality

### Description

During the assessment, malformed input submitted to the patient login functionality produced a database-related error response containing SQL syntax information.

The response suggests that application-level error handling may expose details about the underlying database interaction.

Although the behaviour indicates information disclosure, it does not independently prove that SQL injection was successfully achieved.

### Potential Impact

Detailed database error messages can reveal implementation information that may assist an attacker in understanding the application's database interaction and error-handling behaviour.

This information may make subsequent vulnerability discovery easier.

### Recommendation

- Use parameterised SQL queries and prepared statements.
- Implement generic error messages for unauthenticated users.
- Disable detailed database error output in production.
- Record technical exceptions in protected server-side logs.
- Conduct secure code reviews of database interaction logic.

### Supporting Evidence

`03-06-sql-injection-database-error.png`

---

## 6.7 F-07 – Patient Portal Authentication Weakness

**Severity:** High – Provisional  
**Status:** Reported; independent validation required  
**Affected Component:** Patient authentication and portal functionality

### Description

An authentication weakness was reported during the assessment, involving the patient portal's login functionality.

The reported behaviour indicated that access to the patient portal may have been possible through an unexpected authentication response.

The available evidence includes authentication-related screenshots and subsequent portal interface observations.

However, the assessment did not establish a sufficiently controlled and independently reproducible test to confirm the exact vulnerability mechanism.

Accordingly, this finding should be treated as provisional pending controlled validation.

### Potential Impact

If authentication enforcement can be bypassed, an unauthorised individual may potentially gain access to protected portal functionality.

Depending on the permissions associated with the affected session, this could expose confidential patient information or other restricted resources.

### Recommendation

- Review the patient authentication implementation.
- Use parameterised queries for all database-backed authentication operations.
- Enforce server-side authentication checks.
- Implement secure session creation and validation.
- Apply account-level access controls.
- Conduct controlled authentication testing using authorised test accounts.
- Review authentication logs for suspicious activity.

### Supporting Evidence

- `03-07-invalid-credentials-baseline.png`
- `03-08-patient-portal-authentication-bypass.png`
- `03-09-patient-portal-dashboard.png`

---

## 6.8 F-08 – Potential Exposure of Staff and Shareholder Records

**Severity:** High – Provisional  
**Status:** Supplied backup reviewed; source and public accessibility unverified  
**Affected Resource:** `mediroza_db_backup_2019.sql`  
**Database:** `mediroza_hr`

### Description

A database backup associated with the hospital application was supplied during the wider assessment and reviewed as part of the information exposure analysis.

The supplied SQL dump contained staff and shareholder records, including categories of information such as:

- Employee names and job titles.
- Department information.
- Work contact details.
- National identification fields.
- Monthly salary information.
- Employment dates.
- Shareholder names and shareholding details.

The file header identified the backup as belonging to the Mediroza application environment and referenced a backup date of 27 August 2019.

However, the assessment did not independently establish that this backup was publicly accessible from the target website or that it represented the current production database.

The backup's provenance and apparent date inconsistencies require further validation.

### Potential Impact

If an equivalent backup containing this information were exposed publicly, the consequences could include:

- Unauthorised disclosure of employee information.
- Exposure of confidential salary information.
- Disclosure of shareholder information.
- Increased risk of targeted social engineering.
- Reputational and regulatory consequences.

### Recommendation

- Verify the origin and ownership of the supplied backup.
- Determine whether equivalent backups are stored within publicly accessible directories.
- Remove sensitive database backups from web-accessible locations.
- Encrypt backup files at rest and in transit.
- Restrict backup access to authorised personnel.
- Implement backup retention and secure disposal policies.
- Review access logs for unauthorised backup retrieval.
- Ensure that any exposed personal information is handled through an appropriate incident-response process.

### Supporting Evidence

`03-11-staff-and-shareholder-database-backup-exposure-redacted.png`

**Evidence handling note:** The original SQL dump contains sensitive personal and financial information. It must not be published in the public GitHub repository. Only appropriately redacted evidence should be retained in the portfolio.

---

# 7. OVERALL RISK ASSESSMENT

## 7.1 Risk Overview

The assessment identified weaknesses that may affect the confidentiality of information and the effectiveness of application access controls.

The highest-priority concerns relate to directory exposure, the reported patient authentication weakness, and the potential exposure of sensitive organisational records.

The provisional findings require additional verification before their final severity can be established.

## 7.2 Confidentiality, Integrity and Availability

| Security Property | Assessment |
|---|---|
| Confidentiality | Potentially affected by directory exposure and the reported authentication weakness. Sensitive backup contents were reviewed, but public exposure was not established. |
| Integrity | No confirmed unauthorised modification of application data was established. |
| Availability | No confirmed service disruption or denial-of-service impact was established. |

## 7.3 Risk Prioritisation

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

# 8. REMEDIATION ROADMAP

The following remediation activities are recommended.

## 8.1 Immediate Actions

**Priority: Critical to High**

1. Review patient portal authentication and session-management logic.
2. Disable directory indexing on sensitive application directories.
3. Verify whether any database backups are stored in publicly accessible locations.
4. Confirm that patient documents require server-side authorisation.
5. Review access logs for suspicious requests involving sensitive resources.

## 8.2 Short-Term Actions

**Priority: High to Medium**

1. Implement prepared statements for database queries.
2. Disable detailed database error messages in production.
3. Review file-system permissions for application resources.
4. Apply secure session cookie attributes.
5. Introduce centralised security logging and monitoring.
6. Review backup encryption and retention procedures.

## 8.3 Long-Term Security Improvements

**Priority: Medium**

1. Establish a secure software development lifecycle.
2. Conduct periodic web application penetration testing.
3. Implement routine vulnerability assessments.
4. Introduce formal access-control reviews.
5. Establish an incident-response procedure.
6. Conduct regular security awareness training.
7. Maintain an asset and configuration inventory.

---

# 9. ASSESSMENT LIMITATIONS AND DISCLAIMERS

The findings in this report are based on the observations and evidence available during the assessment.

The following limitations must be considered when interpreting the results:

1. Testing was conducted against the publicly accessible target rather than an isolated production-equivalent environment.
2. Dedicated test credentials and a controlled test dataset were not available.
3. Some authentication-related behaviour could not be independently reproduced under controlled conditions.
4. The supplied database backup's source and public accessibility were not independently established.
5. An HTTP response indicating restricted access does not prove that all related resources are protected.
6. A database error message containing SQL syntax information does not independently establish successful SQL injection.
7. The assessment did not establish a complete compromise of the hospital's internal network, database infrastructure, or production environment.
8. The assessment did not establish confirmed data modification or service disruption.

The absence of a confirmed finding should not be interpreted as proof that the relevant component is free from vulnerabilities.

A more comprehensive assessment using authorised test accounts, a controlled environment, and application-owner cooperation would provide stronger validation.

---

# 10. CONCLUSION

The Networkwalks Week 4 black-box web application security assessment identified several security concerns affecting the publicly observable Mediroza General Hospital web application.

The most notable observations involved patient directory listing exposure, database error information disclosure, and authentication-related behaviour requiring further validation.

The assessment also reviewed a supplied database backup containing sensitive categories of staff and shareholder information. However, its public accessibility and relationship to the current production environment were not independently established.

Although some tested endpoints returned authentication redirects or access-denied responses, these controls should be evaluated comprehensively to ensure that individual resources are consistently protected.

The findings demonstrate the importance of implementing strong authentication mechanisms, effective access-control policies, secure error handling, and appropriate protection of sensitive application resources.

Addressing the recommendations in this report would help strengthen the application's security posture and reduce the risk of unauthorised information disclosure.

**Final Assessment Position:** Security weaknesses were identified and documented. Certain higher-impact findings remain provisional and require controlled, independent validation before being classified as confirmed vulnerabilities.

---

# 11. EVIDENCE AND SUPPORTING DOCUMENTATION

The following assessment documents provide additional technical detail and supporting evidence.

| Document | Description |
|---|---|
| Stage 03 – Exploitation | Detailed technical observations, testing results, and supporting screenshots. |
| Stage 04 – Impact Analysis | Evaluation of potential business and technical consequences. |
| Stage 05 – Final Penetration Test Report | Consolidated assessment results and remediation recommendations. |

## 11.1 Stage 03 – Exploitation Evidence

**Technical report:**  
`../03-Exploitation/exploitation.md`

**Evidence directory:**  
`../03-Exploitation/03-Exploitation/screenshots/`

## 11.2 Stage 04 – Impact Analysis

**Impact analysis report:**  
`../04-Impact-Analysis/impact-analysis.md`

---

# 12. REPORT COMPLETION

**Assessment Programme:** Networkwalks Week 4 Penetration Testing

**Assessment Type:** Black-Box Web Application Penetration Test

**Target:** `https://medirozahospital.com`

**Report:** Final Penetration Test Report

**Prepared By:** Penetration Testing Assessment Team

**Report Date:** 29 November 2026

**Document Status:** Final Assessment Documentation

---

**END OF REPORT**
