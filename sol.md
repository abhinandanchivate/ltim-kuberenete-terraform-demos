# Code Catalyst – Assignment 5A – FINRA CAT Linkage Error

## Complete Solution Using 4D Framework (Discover → Define → Ideate → Deliver)

---

# PHASE I – DISCOVER (Understand the Landscape)

## 5W1H Analysis

### What is happening?

A broker-dealer submitted a CAT file indicating that 5,000 orders were routed to NASDAQ.

However, NASDAQ's CAT submission cannot match those orders using the `RoutedOrderID`.

As a result, FINRA cannot link the broker records with exchange records, causing a CAT Linkage Error.

---

### Why does it matter?

CAT exists to provide regulators complete visibility into an order's lifecycle.

Without successful linkage:

* Order route cannot be tracked.
* Execution trail breaks.
* Regulatory visibility is lost.
* Compliance violations may occur.
* Potential fines and audit findings.
* Resubmission required within 3 business days.

---

### Who is involved?

| Stakeholder           | Responsibility               |
| --------------------- | ---------------------------- |
| Trading Desk          | Creates orders               |
| OMS Team              | Generates RoutedOrderID      |
| Exchange Gateway Team | Routes orders to NASDAQ      |
| NASDAQ                | Receives orders              |
| CAT Reporting Team    | Generates CAT submissions    |
| Compliance Team       | Ensures regulatory reporting |
| FINRA                 | Matches CAT records          |
| Operations Team       | Fixes linkage errors         |

---

### When does it occur?

* During daily CAT reporting.
* During file generation.
* During reconciliation between Broker CAT file and NASDAQ CAT file.

---

### Where could the issue occur?

```text
Trading System
      ↓
OMS
      ↓
Exchange Gateway
      ↓
NASDAQ
      ↓
CAT Submission Engine
      ↓
FINRA CAT
```

Possible failure points:

* OMS
* Exchange Gateway
* ETL Layer
* CAT File Generator
* Data Transformation Layer

---

### How does the process work?

```text
Trader Places Order
          ↓
OMS Generates RoutedOrderID
          ↓
Order Routed to NASDAQ
          ↓
NASDAQ Receives Order
          ↓
Broker CAT File Created
          ↓
NASDAQ CAT File Created
          ↓
FINRA Matches RoutedOrderID
          ↓
Success / Linkage Error
```

---

# PHASE II – DEFINE (Find Root Cause)

## Problem Statement

5,000 CAT records cannot be linked because RoutedOrderIDs between Broker and NASDAQ do not match.

---

# Applying 5 Whys

## Why #1

Why are records not linked?

Because RoutedOrderIDs do not match.

---

## Why #2

Why do RoutedOrderIDs not match?

Because Broker CAT file contains IDs different from NASDAQ records.

---

## Why #3

Why are different IDs being reported?

Because CAT reporting system transformed or mapped IDs incorrectly.

---

## Why #4

Why was incorrect mapping performed?

Because wrong source field was selected during ETL process.

---

## Why #5

Why was wrong source field selected?

Because no reconciliation or validation rule exists between:

* OMS RoutedOrderID
* Exchange Acknowledgement ID
* CAT Submission ID

---

# Root Cause Candidates

| Hypothesis                | Validation Check       |
| ------------------------- | ---------------------- |
| Wrong ID mapping          | Compare OMS vs CAT     |
| Data truncation           | Check field lengths    |
| Case sensitivity issue    | Compare exact values   |
| Special character removal | Review transformations |
| Duplicate IDs             | Check uniqueness       |
| Wrong trading date        | Compare timestamps     |
| Missing NASDAQ ACK        | Verify exchange logs   |
| Partial file generation   | Verify record counts   |

---

# Most Likely Root Cause

### Data Mapping / Transformation Defect

The CAT submission process likely reported a different identifier than the RoutedOrderID originally sent to NASDAQ.

---

# PHASE III – IDEATE (Design Solutions)

---

# Solution Options

## Option A

Rewrite complete CAT reporting module.

### Pros

* Clean architecture

### Cons

* High cost
* High risk
* Long timeline

---

## Option B

Implement Reconciliation Engine.

### Pros

* Quick implementation
* High impact
* Compliance focused

### Cons

* Additional processing layer

---

## Option C

Manual Daily Verification.

### Pros

* Low cost

### Cons

* Human error
* Not scalable

---

## Option D

Automated Validation & Alerting.

### Pros

* Prevents future failures
* Fast detection

### Cons

* Requires monitoring setup

---

# Evaluation Matrix

| Solution              | Cost   | Impact | Decision |
| --------------------- | ------ | ------ | -------- |
| Rewrite CAT Platform  | High   | High   | Reject   |
| Reconciliation Engine | Medium | High   | Select   |
| Manual Verification   | Low    | Low    | Reject   |
| Validation + Alerting | Medium | High   | Select   |

---

# Final Solution

Implement:

### 1. Reconciliation Engine

AND

### 2. Automated Validation & Alerting

---

# MoSCoW Prioritization

## Must Have

* RoutedOrderID Validation
* Exchange ACK Validation
* Duplicate Detection
* Reconciliation Engine
* Audit Logging
* Alerting

---

## Should Have

* Dashboard
* Daily Reports
* Compliance Metrics

---

## Could Have

* AI-Based Root Cause Analysis
* Predictive Linkage Failure Detection

---

## Won't Have

* Full Platform Rewrite

---

# USER STORIES & ACCEPTANCE CRITERIA

---

# User Story 1 – RoutedOrderID Validation

As a CAT Reporting Analyst,

I want the system to validate RoutedOrderIDs before CAT submission,

So that linkage errors are prevented.

### Acceptance Criteria

AC1

Given CAT file generation,

When validation executes,

Then every RoutedOrderID must exist in OMS.

---

AC2

Given OMS record exists,

When validation executes,

Then matching Exchange ACK must exist.

---

AC3

Given mismatch exists,

When validation executes,

Then record is rejected.

---

AC4 (NFR)

Validation of 5,000 orders completes within 60 seconds.

---

# User Story 2 – Reconciliation Dashboard

As a Compliance Officer,

I want visibility into CAT linkage issues,

So that problems can be fixed before deadlines.

### Acceptance Criteria

AC1

Display total submitted records.

AC2

Display matched records.

AC3

Display unmatched records.

AC4

Allow export to CSV.

AC5

Refresh every 5 minutes.

---

# User Story 3 – Automated Alerting

As an Operations Manager,

I want automatic notifications,

So that corrective actions start immediately.

### Acceptance Criteria

AC1

Generate alert when mismatch count > 0.

AC2

Send Email.

AC3

Send Teams/Slack notification.

AC4

Create incident ticket.

AC5 (NFR)

Alert generated within 5 minutes.

---

# PHASE IV – DELIVER

# Happy Path

```text
Trader Creates Order
          ↓
OMS Generates RoutedOrderID
          ↓
Order Routed to NASDAQ
          ↓
NASDAQ ACK Received
          ↓
CAT File Generated
          ↓
Validation Passes
          ↓
Reconciliation Passes
          ↓
CAT Submitted
          ↓
FINRA Links Records
```

---

# Horror Path 1 – Wrong RoutedOrderID

```text
OMS ID = ORD12345
CAT ID = ORD12346
        ↓
Validation Failure
        ↓
Submission Blocked
        ↓
Alert Generated
        ↓
Operations Investigation
```

---

# Horror Path 2 – Missing Exchange ACK

```text
OMS Routed Order
        ↓
Network Failure
        ↓
NASDAQ ACK Missing
        ↓
Reconciliation Failure
        ↓
Exception Queue
        ↓
Manual Review
```

---

# Horror Path 3 – Duplicate RoutedOrderID

```text
Order A → ID100
Order B → ID100
       ↓
Duplicate Detector
       ↓
Validation Failure
       ↓
Submission Blocked
```

---

# Immediate Remediation Plan

Day 1

* Pull OMS routing logs.
* Pull NASDAQ acknowledgements.
* Pull CAT submission file.

---

Day 2

* Compare RoutedOrderIDs.
* Identify mismatches.
* Correct mapping.

---

Day 3

* Generate corrected CAT file.
* Validate records.
* Resubmit to FINRA.

---

# Future-State Architecture

```text
OMS
   ↓
Routing Engine
   ↓
NASDAQ
   ↓
ACK Repository
   ↓
Reconciliation Engine
   ↓
Validation Engine
   ↓
CAT File Generator
   ↓
Alerting Service
   ↓
FINRA CAT Submission
```

---

# Business Value (Executive Summary)

Instead of saying:

> "We fixed the RoutedOrderID mapping issue."

Say:

> "We implemented a pre-submission reconciliation and validation framework that prevents CAT linkage failures, improves regulatory compliance, reduces manual investigations, increases reporting accuracy, and ensures FINRA submissions are corrected before regulatory deadlines."

## Final Recommendation

**Root Cause:** Missing validation and reconciliation between OMS RoutedOrderIDs, NASDAQ acknowledgements, and CAT submission records.

**Recommended Solution:** Implement a reconciliation engine, automated validation rules, duplicate detection, exception reporting, dashboarding, and alerting before CAT submission. This provides the highest compliance benefit, lowest operational risk, and long-term prevention of CAT linkage errors.
