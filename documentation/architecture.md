# SOC Platform Architecture

## 1. Architecture Overview

The Enterprise SOC Detection & Incident Investigation Platform follows a structured security analytics workflow.

Authentication event data is stored in Azure Data Explorer, where Kusto Query Language (KQL) is used to analyse events and identify suspicious activity.

Detection results are presented through an interactive SOC dashboard to support security monitoring and analyst investigations.

## 2. Architecture Components

### 2.1 Security Event Data

The platform uses synthetic authentication events representing successful and failed login attempts.

The events contain fields such as:

- TimeGenerated
- UserPrincipalName
- IPAddress
- Result
- ResultType
- Description

### 2.2 Data Storage

Azure Data Explorer stores the authentication events.

Database: MyDatabase

Table: SignInEvents

### 2.3 Detection and Investigation

KQL queries analyse authentication events to identify:

- Repeated failed login attempts.
- Potential brute-force activity.
- Password-spray indicators.
- Suspicious source IP addresses.
- Authentication anomalies.
- Successful logins following failed attempts.

### 2.4 SOC Dashboard

The dashboard presents security monitoring information through visualizations and investigation tables.

It includes authentication statistics, detection results, source IP analysis, incident severity, and user account risk indicators.

### 2.5 Analyst Investigation

The analyst reviews detection results, examines relevant evidence, assesses potential security impact, and determines appropriate investigation or response actions.

## 3. Data Flow

1. Synthetic authentication events are prepared.
2. Events are stored in Azure Data Explorer.
3. KQL queries analyse the stored events.
4. Detection results are presented through the SOC dashboard.
5. The analyst investigates suspicious activity and documents findings.

## 4. Security Considerations

- The project uses synthetic laboratory data.
- IP addresses belong to documentation ranges.
- Detection thresholds are illustrative laboratory settings.
- Detection results require analyst validation.
- The platform does not represent a production security monitoring deployment.

## 5. Architecture Status

Status: Initial architecture documented.

Further technical details and architecture improvements will be documented as the project develops.
