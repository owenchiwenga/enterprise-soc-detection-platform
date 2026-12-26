# Incident Investigation Queries

## Purpose

This directory contains KQL queries used to support security incident investigation and analysis.

The queries help analysts examine authentication events, establish event timelines, correlate suspicious activity and identify accounts that may require further investigation.

## Investigation Categories

### 1. Failed-to-Successful Login Correlation
Identify successful authentication events that occur after failed login attempts.

### 2. Authentication Event Correlation
Examine related authentication events associated with the same user account.

### 3. Incident Timeline Analysis
Establish the sequence of relevant authentication events.

### 4. Incident Evidence Collection
Summarize relevant users, source IP addresses, timestamps and authentication outcomes.

### 5. Incident Severity Assessment
Support investigation prioritization using documented laboratory criteria.

## Data Source

- Database: MyDatabase
- Table: SignInEvents

## Investigation Principles

- Validate detection results against underlying events.
- Distinguish observed evidence from assumptions.
- Document relevant timestamps and source IP addresses.
- Avoid treating suspicious activity as confirmed compromise without sufficient evidence.
- Record investigation findings and recommended actions.

All investigations use synthetic laboratory data.
