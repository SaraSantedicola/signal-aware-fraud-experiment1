# Synthetic Dataset Data Dictionary

## 1. Overview

This dataset is a controlled synthetic environment designed to demonstrate the operationalization and analysis of signal families in financial fraud detection. It contains fictional account-level, transactional, account-activity, and network-origin data.

The dataset represents 100 fictional accounts observed over 30 days, with transactions and non-transactional activities organized into sessions. The environment includes artificial identifiers, locations, network origins, and contextual attributes.

No real customer data, real IP addresses or real geolocation data are used.

## 2. Dataset components

| Dataset | Description |
|---|---|
| `accounts.csv` | Account-level attributes and behavioral context |
| `transactions_base.csv` | Financial transactions generated during the observation period |
| `account_activity_base.csv` | Non-monetary account activities |
| `network_registry.csv` | Synthetic network-origin registry |

## 3. Transactions

One row represents one financial transaction event, recording an executed or attempted movement of funds.

| Field | Description |
|---|---|
| `transaction_id` | Unique transaction identifier |
| `account_id` | Originating account |
| `session_id` | Session associated with the transaction |
| `device_id` | Device associated with the session |
| `channel` | Transaction channel |
| `location_id` | Artificial location identifier |
| `ip_address` | Synthetic network-origin IP address |
| `network_type` | Network classification |
| `asn_id` | Artificial autonomous system identifier |
| `latitude` | Artificial latitude associated with the location |
| `longitude` | Artificial longitude associated with the location |
| `timestamp` | Transaction timestamp |
| `amount` | Transaction amount |
| `counterparty_id` | Transaction counterparty |
| `transaction_type` | Transaction category |

## 4. Account activities

One row represents one non-monetary account event, such as a login, balance inquiry, statement view, or beneficiary consultation.

| Field | Description |
|---|---|
| `event_id` | Unique activity identifier |
| `account_id` | Account associated with the activity |
| `session_id` | Session associated with the activity |
| `device_id` | Device associated with the session |
| `channel` | Activity channel |
| `location_id` | Artificial location identifier |
| `ip_address` | Synthetic network-origin IP address |
| `network_type` | Network classification |
| `asn_id` | Artificial autonomous system identifier |
| `latitude` | Artificial latitude associated with the location |
| `longitude` | Artificial longitude associated with the location |
| `timestamp` | Activity timestamp |
| `activity_type` | Activity category |
| `outcome` | Activity outcome |
| `target_id` | Optional counterparty identifier associated with beneficiary-related activities. Populated only for `beneficiary_view` and `beneficiary_add`; null for all other activity types. |

The activity stream includes login, failed login, balance inquiry, limit inquiry, beneficiary view, beneficiary addition, statement view, and device registration events.

`target_id` is optional and is populated only for `beneficiary_view` and `beneficiary_add` activities. In both cases, it references an identifier from the synthetic counterparty population. It is null for all other activity types.

## 5. Accounts

One row represents one fictional account.

| Field | Description |
|---|---|
| `account_id` | Unique account identifier |
| `account_segment` | Synthetic account classification |
| `preferred_channel` | Preferred channel |
| `home_location_id` | Artificial home location |
| `preferred_network_id` | Preferred synthetic network |
| `account_start_date` | Account start date |

## 6. Network registry

One row represents one synthetic network entry.

| Field | Description |
|---|---|
| `network_id` | Unique network identifier |
| `ip_address` | Synthetic IP address |
| `network_type` | Network classification |
| `asn_id` | Artificial ASN identifier |

IP addresses are drawn from documentation-only IPv4 ranges. Network, ASN, and IP associations are artificial and are not intended to represent real-world network infrastructure or geolocation.

## 7. Session model

Sessions provide a shared context across transactional and non-transactional activities. Events within a session share the same account, device, channel, location, IP address, network type, and ASN.

Each session contains exactly one login event. Other activities and transactions occur at or after the session login timestamp.

## 8. Observation period and generation

| Parameter | Value |
|---|---|
| Accounts | 100 |
| Observation period | 30 days |
| Random seed | 42 |
| Generator version | 0.3.0 |
| Transactions | 10.382 |
| Account activities | 18.244 |
| Sessions | 5.237 |
| Counterparties | 200 |
| Devices | 120 |
| Locations | 12 |
| Networks | 60 |
| ASNs | 12 |

The dataset is generated programmatically using a fixed random seed. Regeneration under the same configuration and environment produces identical CSV outputs.

## 9. Limitations

The dataset is synthetic and designed for controlled methodological demonstration. It does not represent empirically observed customer behavior, actual fraud incidence, real geographic relationships, or production banking infrastructure. The generated baseline does not establish detection effectiveness or validate lifecycle stage assignments.