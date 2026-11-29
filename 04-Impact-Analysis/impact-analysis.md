# STAGE 04 – IMPACT ANALYSIS

**Project:** Networkwalks Week 4 – Penetration Testing  
**Target Application:** Mediroza Hospital Web Application  
**Target URL:** `https://medirozahospital.com`  
**Assessment Methodology:** Black-Box Web Application Security Assessment  
**Assessment Environment:** Kali Linux  
**Assessment Phase:** 04 – Impact Analysis  
**Report Classification:** Security Assessment – Confidential

---

## 4.1 Executive Summary

This phase evaluates the potential technical, operational, financial, legal, and reputational consequences of the security weaknesses documented during Stage 03 – Exploitation.

The assessment identified several areas of security concern involving application directory exposure, authentication controls, database error handling, and the protection of sensitive organisational information.

The most significant concerns relate to the reported patient portal authentication weakness and the sensitive staff and shareholder information contained in a database backup supplied during the wider assessment.

These issues are particularly important because the application is associated with healthcare services, where confidentiality, integrity, and availability are essential to protecting patient information and maintaining operational trust.

The impact analysis indicates that weaknesses in authentication and access-control enforcement could create opportunities for unauthorised access to protected application resources. In addition, the exposure of application directory structures and database error information may provide useful technical intelligence to individuals attempting to identify further weaknesses.

The supplied database backup also demonstrates the sensitivity of the information handled within the application's broader environment. However, its original source and public accessibility were not independently verified during this assessment.

The findings are therefore evaluated according to the evidence available, with distinctions made between directly observed behaviour, reported assessment results, and potential consequences requiring further validation.

### Key Risk Areas

| Risk Area | Potential Consequence | Priority |
|---|---|---|
| Patient portal authentication | Unauthorised access to protected patient resources | Critical – Provisional |
| Patient reports access | Potential disclosure of confidential medical information | High – Provisional |
| Staff and shareholder information | Exposure of sensitive employee and financial records | Critical – Provisional |
| Patient directory listing | Disclosure of application structure and resource paths | Medium |
| Database error disclosure | Leakage of database implementation information | Medium |
| Error-log access | Direct access was restricted during testing | Informational |

---

## 4.2 Scope of Impact Assessment

The impact assessment considers the potential consequences of the findings documented during the exploitation phase.

The analysis evaluates the following security dimensions:

1. **Technical Impact:** The effect of a weakness on application security, access controls, and information protection.
2. **Confidentiality Impact:** The potential disclosure of information to unauthorised parties.
3. **Integrity Impact:** The potential for unauthorised modification or manipulation of information.
4. **Availability Impact:** The potential disruption or denial of access to application resources.
5. **Operational Impact:** The consequences for normal business activities and service delivery.
6. **Financial Impact:** Potential costs associated with investigation, recovery, legal obligations, and remediation.
7. **Reputational Impact:** The effect of security incidents on organisational credibility and stakeholder confidence.

The assessment is based on the observations and evidence available at the time of reporting. It does not assume that every potential consequence has already occurred.

---

## 4.3 Impact Assessment of Identified Findings

### 4.3.1 Patient Directory Listing Exposure

**Reference:** Stage 03 – Finding 3.2  
**Affected Resource:** `/patient/`  
**Severity:** Medium

#### Technical Impact

The patient directory exposed a browsable listing of application resources, including report directories, authentication endpoints, download functionality, and an error-log resource.

This behaviour reveals information about the application's directory structure and available components.

Although directory listing does not automatically establish unauthorised access to the listed resources, it reduces the amount of reconnaissance required to identify application functionality.

#### Potential Security Consequences

- Disclosure of application directory structure.
- Identification of potentially sensitive application endpoints.
- Increased visibility into the organisation's web application architecture.
- Assistance with further security reconnaissance.
- Greater opportunity to identify misconfigured resources.

#### Business Impact

The exposure may increase the likelihood of targeted attacks by making internal application paths easier to identify.

It may also indicate weaknesses in the organisation's web server configuration and information exposure controls.

#### Recommended Risk Treatment

Disable directory indexing on sensitive application directories and enforce appropriate access controls on individual resources.

---

### 4.3.2 Patient Reports Directory Access Restriction

**Reference:** Stage 03 – Finding 3.3  
**Affected Resource:** `/patient/reports/`  
**Observed Response:** HTTP 403 Forbidden  
**Severity:** Informational

#### Technical Impact

The patient reports directory returned an HTTP 403 Forbidden response during unauthenticated access testing.

This indicates that direct directory access was restricted at the time of assessment.

However, the response does not establish that every document within the directory is protected by appropriate authentication and authorisation controls.

#### Potential Security Consequences

If individual documents are not independently protected, direct resource access could potentially expose confidential medical information.

#### Business Impact

Unauthorised disclosure of medical reports could affect patient confidentiality, organisational trust, and compliance with applicable privacy obligations.

#### Recommended Risk Treatment

Maintain directory-level restrictions and independently enforce server-side authorisation checks for every sensitive document and download request.

---

### 4.3.3 Patient Download Endpoint

**Reference:** Stage 03 – Finding 3.4  
**Affected Resource:** `/patient/download.php`  
**Observed Response:** HTTP 302 Found  
**Severity:** Informational

#### Technical Impact

The download endpoint redirected unauthenticated requests to the login page.

This demonstrates the presence of an authentication-related control at the endpoint.

However, redirect behaviour alone cannot confirm whether document-level authorisation is correctly implemented.

#### Potential Security Consequences

If document ownership and authorisation are not validated server-side, an authenticated user could potentially access resources belonging to another user.

#### Business Impact

Insufficient document-level access control could create confidentiality risks involving medical records and other sensitive documents.

#### Recommended Risk Treatment

Implement server-side authorisation checks for every download request. The application should verify that the authenticated user is permitted to access the specific requested document.

---

### 4.3.4 Patient Portal Authentication Redirect

**Reference:** Stage 03 – Finding 3.5  
**Affected Resource:** `/patient/portal.php`  
**Observed Response:** HTTP 302 Found  
**Severity:** Informational

#### Technical Impact

An unauthenticated request to the patient portal endpoint resulted in a redirect to the login page.

This indicates that the application attempted to restrict direct portal access.

The response alone does not establish the effectiveness of the complete authentication mechanism.

#### Potential Security Consequences

If authentication controls are inconsistently implemented across application endpoints, protected resources may remain accessible through alternative application paths.

#### Business Impact

Weak authentication enforcement could affect the confidentiality of patient information and reduce confidence in the reliability of the hospital's digital services.

#### Recommended Risk Treatment

Ensure that authentication and authorisation checks are consistently enforced on the server side for every protected application resource.

---

### 4.3.5 Patient Error Log Access Restriction

**Reference:** Stage 03 – Finding 3.6  
**Affected Resource:** `/patient/error_log`  
**Observed Response:** HTTP 403 Forbidden  
**Severity:** Informational

#### Technical Impact

The application returned HTTP 403 Forbidden when direct access to the error-log resource was attempted.

This indicates that access to the resource was restricted during testing.

No log contents were retrieved.

#### Potential Security Consequences

If application logs are improperly exposed, they may reveal internal paths, application errors, database details, session information, or other sensitive implementation data.

No such exposure was confirmed during this assessment.

#### Business Impact

Proper log protection supports incident investigation and reduces the possibility of sensitive operational information being disclosed.

#### Recommended Risk Treatment

Continue restricting direct public access to logs and store them in appropriately protected locations with access limited to authorised administrators.

---

### 4.3.6 Database Error Information Disclosure

**Reference:** Stage 03 – Finding 3.7  
**Affected Resource:** `/patient/login.php`  
**Severity:** Medium – Provisional

#### Technical Impact

Malformed input submitted during testing resulted in a database-related SQL syntax warning.

This suggests that the application may expose internal database error information through its responses.

Verbose error messages can disclose implementation details that should remain inaccessible to ordinary application users.

#### Potential Security Consequences

- Disclosure of database-related implementation details.
- Identification of database error behaviour.
- Assistance with application fingerprinting.
- Increased information available for further vulnerability analysis.
- Potential assistance in identifying unsafe query construction.

The observed response does not independently establish successful SQL injection or database compromise.

#### Business Impact

Database error disclosure may increase the likelihood of successful attacks when combined with other application weaknesses.

It may also indicate insufficient production error-handling practices.

#### Recommended Risk Treatment

- Use parameterised database queries.
- Disable detailed database errors in production.
- Return generic application error messages.
- Store technical error information in protected server-side logs.
- Conduct a secure code review of database interaction components.

---

### 4.3.7 Patient Portal Authentication Weakness

**Reference:** Stage 03 – Finding 3.8  
**Affected Resource:** `/patient/login.php` and patient portal  
**Severity:** Critical – Provisional

#### Technical Impact

The assessment notes document a reported authentication bypass involving the patient portal.

Access to the patient portal interface was reportedly obtained following the authentication test.

This raises concerns regarding the effectiveness of the application's authentication and access-control implementation.

If independently verified, the weakness could allow unauthorised individuals to access functionality intended for authenticated patients.

#### Confidentiality Impact

Potential consequences include:

- Unauthorised access to patient portal resources.
- Potential exposure of confidential medical information.
- Disclosure of personal information.
- Compromise of patient privacy.

#### Integrity Impact

If authenticated functionality permits modification of patient information, inadequate access controls could potentially allow unauthorised changes to protected records.

No successful modification of patient records was established during this assessment.

#### Availability Impact

No service disruption or denial-of-service impact was demonstrated.

#### Business Impact

A confirmed authentication bypass in a healthcare application would represent a serious security concern.

Potential consequences include:

- Loss of patient confidence.
- Privacy complaints.
- Increased incident response costs.
- Regulatory scrutiny.
- Reputational damage.
- Potential legal consequences arising from unauthorised access to personal information.

#### Recommended Risk Treatment

1. Review the authentication implementation.
2. Replace unsafe SQL query construction with parameterised queries.
3. Enforce server-side authentication checks.
4. Apply object-level authorisation to patient resources.
5. Implement secure session management.
6. Review session cookie security attributes.
7. Introduce appropriate authentication monitoring.
8. Conduct a controlled security retest after remediation.

The potential severity should remain provisional until the weakness and its accessible scope are independently validated.

---

### 4.3.8 Staff and Shareholder Database Backup

**Reference:** Stage 03 – Finding 3.9  
**Affected Resource:** `mediroza_db_backup_2019.sql`  
**Database:** `mediroza_hr`  
**Severity:** Critical – Provisional

#### Technical Impact

A database backup associated with the hospital application was supplied during the wider assessment by another assessment team member.

The supplied SQL dump contained staff and shareholder information.

The records included categories of information such as:

- Employee names and job titles.
- Department details.
- Contact information.
- National identification information.
- Monthly salary information.
- Employment dates.
- Shareholder names.
- Shareholding percentages and classifications.

This material demonstrates the sensitivity of information associated with the application's broader data environment.

However, the backup's original acquisition method and public accessibility were not independently established.

#### Confidentiality Impact

If equivalent information were accessible to unauthorised individuals, the potential consequences could include:

- Exposure of employee personal information.
- Disclosure of confidential salary records.
- Exposure of shareholder information.
- Identity-related abuse.
- Targeted phishing and impersonation.
- Unauthorised disclosure of organisational financial information.

#### Integrity Impact

If an attacker obtained unauthorised write access to the underlying database, employee or shareholder records could potentially be manipulated.

No database modification was established through the supplied backup.

#### Availability Impact

No database deletion, service disruption, or availability impact was demonstrated.

#### Business Impact

The exposure of employee and shareholder information could create significant organisational consequences.

Potential effects include financial loss, privacy complaints, reputational damage, incident investigation costs, and regulatory scrutiny.

#### Recommended Risk Treatment

- Store database backups outside publicly accessible web directories.
- Encrypt backups at rest and during transfer.
- Restrict access to authorised personnel.
- Apply appropriate backup retention and secure deletion policies.
- Review historical backups for sensitive information.
- Maintain audit logs for backup access.
- Establish procedures for secure backup handling.

#### Assessment Limitation

The database backup was supplied by another assessment team member. It was not independently established that the file was publicly accessible or obtained directly from the live production environment.

Accordingly, the finding represents a sensitive-data handling concern based on supplied assessment material, not confirmed public exposure of the production database.

---

## 4.4 Consolidated CIA Impact Analysis

The Confidentiality, Integrity, and Availability model provides a framework for evaluating how the identified weaknesses could affect the security of the application.

| Finding | Confidentiality | Integrity | Availability |
|---|---|---|---|
| Patient directory listing | Potential information disclosure | No demonstrated impact | No demonstrated impact |
| Patient reports directory restriction | No confirmed disclosure | No demonstrated impact | No demonstrated impact |
| Patient download endpoint | Potential document access-control risk | No demonstrated impact | No demonstrated impact |
| Patient portal authentication redirect | Authentication control observed | No demonstrated impact | No demonstrated impact |
| Patient error-log restriction | No confirmed disclosure | No demonstrated impact | No demonstrated impact |
| Database error disclosure | Internal implementation information disclosed | No demonstrated impact | No demonstrated impact |
| Patient portal authentication weakness | Potential unauthorised information access | Potential risk requiring verification | No demonstrated impact |
| Staff/shareholder database backup | Sensitive information present in supplied material | No modification established | No availability impact established |

### Overall CIA Assessment

**Confidentiality:** The most significant area of concern. The reported patient portal weakness and the sensitive information contained in the supplied database backup warrant priority review.

**Integrity:** No successful unauthorised modification of patient, employee, or shareholder records was established. However, weaknesses in authentication and authorisation may create potential integrity risks.

**Availability:** No successful denial-of-service attack, system disruption, or service outage was demonstrated during the assessment.

---

## 4.5 Business Impact Assessment

The identified weaknesses may affect several areas of organisational operations.

| Business Area | Potential Consequence | Impact Level |
|---|---|---|
| Patient confidentiality | Potential disclosure of sensitive medical information | Critical |
| Employee privacy | Exposure of personal and salary information | High |
| Shareholder confidentiality | Disclosure of ownership and financial information | High |
| Digital service trust | Reduced confidence in the hospital's online services | High |
| Regulatory compliance | Potential privacy and data protection concerns | High |
| Incident response | Investigation and remediation costs | Medium–High |
| Operational continuity | Potential disruption if security incidents require service restrictions | Medium |

These are potential business consequences, not confirmation that an incident or regulatory violation has occurred.

---

## 4.6 Risk Prioritisation

The following table consolidates the findings and their recommended remediation priorities.

| ID | Finding | Severity | Remediation Priority |
|---|---|---|---|
| F-01 | Patient directory listing exposure | Medium | Medium |
| F-02 | Patient reports directory access restriction | Informational | Maintain existing controls |
| F-03 | Patient download endpoint redirect | Informational | Verify document-level authorisation |
| F-04 | Patient portal authentication redirect | Informational | Verify authentication enforcement |
| F-05 | Patient error-log access restriction | Informational | Maintain existing controls |
| F-06 | Database error information disclosure | Medium – Provisional | High |
| F-07 | Patient portal authentication weakness | Critical – Provisional | Immediate |
| F-08 | Staff and shareholder database backup | Critical – Provisional | Immediate review |

### Prioritisation Rationale

**Immediate Priority**

The reported authentication weakness requires urgent verification because of its potential implications for patient confidentiality.

The supplied database backup should also be handled as sensitive material, with its provenance and authorised storage arrangements reviewed.

**High Priority**

Database error handling should be improved to prevent the disclosure of internal implementation details.

**Medium Priority**

Directory listing should be disabled on sensitive application paths.

**Control Maintenance**

Existing access restrictions observed on the patient reports directory, download endpoint, portal endpoint, and error-log resource should be retained and independently validated.

---

## 4.7 Recommended Security Improvement Plan

The following remediation plan outlines the recommended actions for improving the security posture of the application.

### Phase 1 – Immediate Security Review

- Investigate the reported patient portal authentication weakness.
- Review patient authentication and authorisation logic.
- Verify that patient resources cannot be accessed without appropriate permissions.
- Review the provenance and storage of the supplied database backup.
- Ensure sensitive assessment material is securely handled.

### Phase 2 – Application Security Hardening

- Disable directory indexing on sensitive directories.
- Implement parameterised SQL queries.
- Improve application error handling.
- Enforce server-side authorisation for individual documents.
- Review session management and cookie security.
- Restrict access to application logs.

### Phase 3 – Monitoring and Governance

- Monitor unusual authentication activity.
- Review application and web server logs.
- Implement secure backup management procedures.
- Establish regular vulnerability assessments.
- Maintain an incident response procedure.
- Conduct periodic access-control reviews.

### Phase 4 – Verification and Retesting

Following remediation, a controlled retest should be conducted to verify that:

1. Authentication weaknesses have been corrected.
2. Patient resources enforce appropriate access controls.
3. Sensitive directories no longer expose unnecessary listings.
4. Database errors are handled securely.
5. Application logs and backups remain inaccessible to unauthorised users.
6. Session management controls operate as intended.

Retesting should use authorised test accounts and synthetic data rather than real patient records.

---

## 4.8 Assessment Limitations

The impact analysis is based on the evidence documented during the assessment.

The following limitations should be considered when interpreting the results:

1. The assessment was conducted as a black-box exercise using the available target information.
2. The original source and public accessibility of the supplied database backup were not independently verified.
3. The full scope of information accessible through the reported patient portal weakness was not established.
4. No successful modification of patient, employee, or shareholder records was demonstrated.
5. No denial-of-service testing or service disruption was demonstrated.
6. Findings classified as provisional require further validation before final severity determination.

These limitations are included to ensure that the report distinguishes observed evidence from potential security consequences.

---

## 4.9 Conclusion

The impact analysis demonstrates that the weaknesses identified during Stage 03 may create meaningful security and business risks for the assessed web application.

The most significant concerns relate to the reported patient portal authentication weakness and the handling of sensitive staff and shareholder information.

The potential consequences extend beyond the technical security of the application and include patient confidentiality, employee privacy, organisational reputation, regulatory obligations, and operational trust.

Although certain application resources demonstrated access restrictions during testing, these controls should be independently validated to ensure that protection is consistently enforced across individual resources.

The organisation should prioritise the investigation of authentication weaknesses, strengthen server-side access controls, improve database error handling, and ensure that sensitive backups are securely managed.

A controlled security retest following remediation is recommended to confirm that the identified weaknesses have been adequately addressed.

---

**End of Stage 04 – Impact Analysis**
