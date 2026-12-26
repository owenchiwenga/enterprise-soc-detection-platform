# Authentication Monitoring Queries

## Purpose

This directory contains KQL queries used to monitor and analyse authentication activity within the SOC laboratory environment.

The queries examine successful and failed login attempts to help identify unusual authentication behaviour and potential security threats.

## Monitoring Objectives

- Measure total authentication attempts.
- Identify successful and failed logins.
- Calculate authentication failure rates.
- Analyse failed login attempts by user.
- Examine authentication activity over time.
- Identify unusual login patterns.

## Data Source

- Database: MyDatabase
- Table: SignInEvents

## Data Fields

| Field | Description |
|---|---|
| TimeGenerated | Time the authentication event occurred |
| UserPrincipalName | Account associated with the event |
| IPAddress | Source IP address |
| Result | Authentication outcome |
| ResultType | Authentication result code |
| Description | Event description |

## Query Development

Queries in this directory are designed to support authentication monitoring, security analysis and further investigation.

All queries are evaluated against synthetic laboratory data.
