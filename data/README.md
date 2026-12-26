# Security Event Data

## 1. Purpose

This directory documents the authentication event data used by the Enterprise SOC Detection & Incident Investigation Platform.

The dataset supports security monitoring, authentication analysis, threat detection and incident investigation.

## 2. Data Source

The project uses synthetic authentication event records created for controlled cybersecurity laboratory exercises.

The data is stored and analysed using Microsoft Azure Data Explorer.

## 3. Dataset Schema

| Field | Description |
|---|---|
| TimeGenerated | Timestamp of the authentication event |
| UserPrincipalName | User account associated with the event |
| IPAddress | Source IP address |
| Result | Authentication outcome |
| ResultType | Authentication result code |
| Description | Event description |

## 4. Dataset Characteristics

The laboratory dataset contains:

- Successful authentication events.
- Failed authentication events.
- Multiple user accounts.
- Multiple source IP addresses.
- Authentication timestamps.

## 5. Data Handling

- The dataset is synthetic.
- No real user credentials are included.
- IP addresses use reserved documentation ranges.
- The dataset is intended for educational and testing purposes.

## 6. Data Storage

**Platform:** Azure Data Explorer

**Database:** MyDatabase

**Table:** SignInEvents

## 7. Limitations

The dataset does not represent the full complexity of a production enterprise identity environment. Detection results must be interpreted within the available data context.
