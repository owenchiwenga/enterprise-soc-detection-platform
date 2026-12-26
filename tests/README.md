# Detection Testing and Validation

## 1. Purpose

This directory documents the testing and validation procedures used to assess the KQL detection queries developed for the Enterprise SOC Detection & Incident Investigation Platform.

## 2. Testing Objectives

- Verify that KQL queries execute successfully.
- Confirm that query results match expected laboratory data.
- Validate detection conditions and thresholds.
- Identify false positives and detection limitations.
- Ensure investigation findings are supported by event evidence.

## 3. Detection Testing Categories

### Authentication Monitoring
Validate successful and failed authentication counts and failure-rate calculations.

### Brute-Force Detection
Test whether repeated failed login attempts meet the configured laboratory threshold.

### Password-Spray Indicators
Test whether a source IP address attempts authentication against multiple user accounts.

### Suspicious IP Analysis
Validate failed authentication counts and affected accounts by source IP.

### Authentication Correlation
Verify whether successful logins occur after preceding failed authentication events.

### Risk Assessment
Check whether account risk indicators are consistent with the documented laboratory scoring criteria.

## 4. Validation Principles

Each test should document:

- Test objective.
- Input data.
- Detection logic.
- Expected result.
- Actual result.
- Pass or fail status.
- Observations and limitations.

## 5. Testing Environment

**Platform:** Azure Data Explorer

**Query Language:** Kusto Query Language (KQL)

**Database:** MyDatabase

**Table:** SignInEvents

## 6. Testing Limitations

Testing is performed against synthetic laboratory data.

Successful query execution does not automatically establish detection accuracy in a production environment.

Further testing against diverse datasets would be required before operational deployment.
