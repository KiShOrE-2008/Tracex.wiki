# 🛡️ POLICE NEXUS

### Single Investigative Analytics Platform

**POLICE NEXUS** is a multi-source digital forensic intelligence platform designed for **PS6 — Multi-Source Telecom, Financial & Digital Footprint Analytics**.

It helps investigators combine fragmented digital evidence such as **CDR, IPDR, banking records, UPI transactions, device data, cell-tower data and social-media exports** into one investigation workspace.

---

## 🎯 Problem

Digital evidence in investigations is often distributed across multiple files and formats.

For example:

- 📞 CDR records
- 🌐 IPDR logs
- 🏦 Bank statements
- 💳 UPI transactions
- 📱 Device information
- 📍 Cell-tower records
- 📲 Social-media data

Manually connecting these sources can make it difficult to identify hidden relationships, repeated co-location, financial flows and digital connections.

### POLICE NEXUS solves this by:

```text
Multiple Evidence Sources
          ↓
Data Normalization
          ↓
Entity Resolution
          ↓
Evidence Correlation
          ↓
Graph + Timeline + Map
          ↓
Anomaly Detection
          ↓
Investigator Insights
          ↓
Forensic PDF Report
```

---

# 🚀 Key Features

## 📂 Multi-Source Evidence Ingestion

Import different evidence formats into a single investigation.

Supported evidence includes:

* CDR
* IPDR
* Bank statements
* UPI records
* Device data
* Cell-tower data
* Social-media exports

---

## 🔗 Cross-Domain Evidence Correlation

POLICE NEXUS connects entities across different evidence sources.

Example:

```text
Phone
  ↓
SIM
  ↓
IMEI
  ↓
IP Address
  ↓
Social Account
  ↓
Bank Account
  ↓
UPI Transaction
```

This helps investigators understand relationships that may not be visible in individual datasets.

---

## 🕸️ Investigation Graph

The platform represents investigative entities and their relationships as a graph.

### Example entities

* Person
* Phone
* SIM
* IMEI
* IMSI
* IP Address
* Bank Account
* UPI ID
* Social Account
* Cell Tower
* Evidence

### Example relationships

```text
Person ──USES──> Phone

Phone ──HAS_IMEI──> IMEI

Phone ──CONNECTS_FROM──> IP

Person ──OWNS──> Bank Account

Bank Account ──TRANSFERRED_TO──> Bank Account

Phone ──SEEN_AT──> Cell Tower
```

---

# 📍 Geospatial & Co-Location Analysis

The platform analyzes cell-tower activity and temporal overlap.

Instead of only asking:

> Where was a device?

POLICE NEXUS can investigate:

> Which devices repeatedly appeared in the same area during overlapping time periods?

The result can be visualized using:

* 🗺️ Interactive map
* 📍 Cell-tower locations
* ⏱️ Time windows
* 🔗 Co-location relationships

**Important:** Cell-tower presence represents an estimated coverage area and should not be interpreted as exact GPS location.

---

# 💰 Financial Intelligence

Analyze financial activity across:

* Bank accounts
* UPI IDs
* Transactions
* Beneficiaries
* High-value transfers
* Structured transactions

The platform can visualize:

```text
Source
  ↓
Collection Account
  ↓
Shell Entity
  ↓
Layering
  ↓
Destination
```

It can also highlight suspicious patterns such as:

* Structured inflows
* Round-trip transfers
* Mule-account chains
* High-value transfers
* Cash withdrawals
* Offshore transfers

---

# 📱 Social Intelligence

Social-media evidence can be correlated with other investigative data.

The system can analyze:

* Social accounts
* Posts
* Messages
* Mentions
* Timestamps
* IP information
* Linked entities

Example:

```text
Social Account
      ↓
Mentioned Person
      ↓
Phone Number
      ↓
IP Address
      ↓
Bank Session
```

---

# 🚨 Anomaly Detection

POLICE NEXUS automatically highlights potentially important events.

Examples:

* Unusual communication activity
* Repeated co-location
* High-value financial transfers
* Burner SIM activity
* Shared IP sessions
* Suspicious transaction patterns
* Unusual behavioral changes
* Cross-channel relationships

Alerts are categorized by severity:

```text
🔴 CRITICAL
🟠 HIGH
🟡 MEDIUM
🔵 LOW
```

---

# 🧬 Entity DNA

Each important entity receives an investigation profile.

Example:

```text
ENTITY
Vikram Sharma

Communication       ██████████
Financial Activity  █████████
Geospatial Activity █████████
IP Activity         ████████
Social Activity     █████████

Investigation Score
        91 / 100
```

The score is accompanied by supporting evidence rather than being treated as proof of wrongdoing.

---

# 🔍 Evidence-to-Insight Traceability

Every important finding can be traced back to its supporting evidence.

Example:

```text
HIGH PRIORITY LINK
        ↓
Why?
        ↓
CDR Record
        ↓
Tower Record
        ↓
IPDR Session
        ↓
UPI Transaction
        ↓
Social Evidence
```

Investigators can move from an analytical finding back to the original evidence record.

---

# 🤖 Investigation Copilot

The AI Copilot provides a natural-language interface for investigating the available evidence.

Example queries:

```text
"Why are Vikram and Rajesh connected?"

"Show all activity near Sector 43."

"Find transactions above ₹2 lakh."

"Show entities connected to this phone."

"Trace the financial flow from this account."
```

The Copilot is designed to explain retrieved evidence rather than independently establish guilt.

---

# 🔐 Security & Access Control

POLICE NEXUS includes security controls for sensitive investigative information.

### Authentication

Users must authenticate before accessing the platform.

### Role-Based Access Control

Different roles can have different permissions:

```text
ADMIN
  ↓
Full system access

INVESTIGATOR
  ↓
Investigation and evidence access

ANALYST
  ↓
Analysis and correlation access
```

### Evidence Integrity

Uploaded evidence can be protected using:

```text
Evidence File
     ↓
SHA-256 Hash
     ↓
Integrity Verification
```

### PII Protection

Sensitive information can be masked:

```text
+91 9876543210
        ↓
+91 98765•••10
```

### Audit Logging

Important actions are recorded for investigation accountability.

---

# 📜 Forensic Reporting

POLICE NEXUS can generate an investigation report containing:

* Case information
* Evidence inventory
* Evidence integrity information
* Entity relationships
* Timeline
* Geospatial findings
* Financial analysis
* Social intelligence
* Correlation findings
* Investigation alerts
* Audit information

### Output

```text
Investigation Data
        ↓
Analysis
        ↓
Evidence-backed Findings
        ↓
PDF Report
```

---

# 🏗️ System Architecture

```text
                    POLICE NEXUS
                         │
                    React Frontend
                         │
                    FastAPI Backend
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
   Evidence         Analytics       Investigation
   Ingestion         Engine             Engine
        │                │                │
        ▼                ▼                ▼
 CDR / IPDR /       Graph / Geo /     Correlation /
 Bank / UPI /       Finance / ML       Copilot
 Social / Device
        │                │                │
        └────────────────┼────────────────┘
                         ▼
                  Knowledge Graph
                         │
                         ▼
                 Evidence & Audit
                         │
                         ▼
                  Forensic Report
```

---

# 🛠️ Technology Stack

### Frontend

* React
* TypeScript
* Tailwind CSS
* Cytoscape.js
* Leaflet / MapLibre
* Recharts

### Backend

* Python
* FastAPI
* Pandas
* Pydantic

### Analytics

* NetworkX
* scikit-learn
* H3
* Spatial analysis

### Graph

* Neo4j
* Cypher

### Security

* SHA-256
* Role-Based Access Control
* PII masking
* Audit logging

---

# 🧪 Demo Dataset

The prototype uses **synthetic investigation data** for demonstration.

Example case:

```text
CASE: PN-2026-001
NAME: Operation Shadow

Evidence:
├── CDR
├── IPDR
├── Bank
├── UPI
├── Cell Tower
├── Device
└── Social Media
```

No real police, financial or personal investigation data should be used in the public demonstration repository.

---

# ⚠️ Important Disclaimer

POLICE NEXUS is a **hackathon/prototype platform** intended to demonstrate investigative data fusion and analytics.

Analytical findings are investigative leads and should not automatically be interpreted as proof of criminal activity.

Cell-tower and other derived location information represents estimated presence rather than exact GPS positioning.

---

# 👥 Project

**POLICE NEXUS**

PS6 — Multi-Source Telecom, Financial & Digital Footprint Analytics

### Objective

> Transform fragmented digital evidence into an explainable, evidence-backed investigation view.

---

## ⭐ Core Idea

```text
Fragmented Evidence
        ↓
      NEXUS
        ↓
Connected Intelligence
        ↓
Evidence-backed Investigation
```

**From disconnected records to connected intelligence.**
