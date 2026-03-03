# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
## SAP MM & PS Configuration for Engineering & Construction Projects
### Milestone-Based Payment Terms with Phase-wise Flexible Payment

---

| Document Info      | Details                                       |
|--------------------|-----------------------------------------------|
| Document Title     | SRS - SAP MM & PS Milestone Payment Config    |
| Prepared For       | PurviGandhi0 (SAP MM & PS Consultant)         |
| SAP Version        | ECC 6.0 EHP8 Suite on HANA (SoH)             |
| Implementation     | Greenfield                                    |
| Date               | 2026-03-03                                    |
| Status             | Draft v1.0                                    |
| Currency           | INR                                           |
| Company Code       | Single                                        |
| Controlling Area   | Single                                        |

---

## TABLE OF CONTENTS

1. Introduction
2. Business Context & Scope
3. Requirements Gathering - Full Q&A Chat Transcript
4. Functional Requirements
5. Non-Functional Requirements
6. SAP Configuration Blueprint
7. Integration Requirements
8. Reporting Requirements
9. Implementation Roadmap
10. Glossary

---

## 1. INTRODUCTION

### 1.1 Purpose
This Software Requirements Specification (SRS) document defines the complete functional and non-functional requirements for configuring the SAP ECC 6.0 EHP8 (Suite on HANA) system to support Engineering & Construction (E&C) business processes. The configuration covers:

- Milestone-based payment terms (7 milestones per project)
- Phase-wise flexible payment % management
- Multiple activities within each milestone
- Project cost control via PS (Project System)
- Vendor advance and retention money management
- GST and TDS statutory compliance (India)
- Multi-level approval and release strategies

### 1.2 Scope

| Module | Description                     | Role in Solution       |
|--------|---------------------------------|------------------------|
| PS     | Project System                  | Core Module            |
| MM     | Materials Management            | Procurement & PO       |
| FI     | Financial Accounting            | Payments & Compliance  |
| CO     | Controlling                     | Cost Tracking          |
| SD     | Sales & Distribution            | Integration            |
| PM     | Plant Maintenance               | Integration            |

### 1.3 Intended Audience
- SAP MM & PS Functional Consultants
- SAP FI/CO Functional Consultants
- Project Managers & Business Stakeholders
- SAP Basis & Technical Team
- Testing & Quality Assurance Team

### 1.4 Document Conventions

| Symbol | Meaning                              |
|--------|--------------------------------------|
| YES    | Mandatory / Active                   |
| NO     | Not Required / Inactive              |
| [TBD]  | To Be Determined during Blueprint    |
| Z*     | Customer-specific Z-objects          |

---

## 2. BUSINESS CONTEXT & SCOPE

### 2.1 Business Overview
The business operates in the Engineering & Construction (E&C) sector and requires SAP to support complex project-based procurement and payment management.

### 2.2 Key Business Challenges Addressed

| #  | Business Challenge                              | SAP Solution                               |
|----|------------------------------------------------|--------------------------------------------|
| 1  | Multiple milestones with different payment %   | PS Milestone + Payment Terms Config        |
| 2  | Activities within milestones (% + qty based)   | Network Activity + SES Configuration       |
| 3  | Phase-wise flexible payment terms              | Flexible Payment Term per PO line          |
| 4  | Advance payment & proportional recovery        | Special GL (Down Payment) + MIRO Recovery  |
| 5  | Automatic retention deduction (5-10%)          | Special GL + Payment Term Split            |
| 6  | Multi-vendor management per WBS                | Account Assignment Category P              |
| 7  | Hard stop budget control                       | PS Budget Profile + Availability Control   |
| 8  | GST + TDS compliance                           | TAXINN + Withholding Tax Configuration     |
| 9  | Multi-level PO & SES approval                  | Release Strategy + SES Acceptance          |
| 10 | Plan vs Actual reporting                       | PS Information System Reports              |

---

## 3. REQUIREMENTS GATHERING - FULL Q&A CHAT TRANSCRIPT

> This section documents the complete requirements elicitation conversation between the SAP Consultant (Copilot) and the Business Stakeholder (PurviGandhi0).

---

### QUESTION 1: Project Structure & Hierarchy

**Question Asked by Consultant:**
> How is your project typically structured? Specifically:
> - How many levels of WBS do you typically have?
> - Are your milestones tied to WBS elements or to Network Activities?
> - Do you use internal orders or purely PS for cost tracking?

**Response from Business:**
> WBS levels are 3. Milestones are tied with both WBS elements and Network Activities. Internal orders are not being used - PS is used for cost tracking and budget control.

**Configuration Decisions:**
- 3-Level WBS Structure
- Milestones linked to both WBS Elements AND Network Activities
- Pure PS for cost tracking and budget control
- No Internal Orders required

---

### QUESTION 2: Contract & Procurement Structure

**Question Asked by Consultant:**
> How are your contracts structured with vendors/subcontractors? Specifically:
> - Contract Type (Outline Agreement or PO)?
> - Is contract value fixed or evolving?
> - Single or multiple vendors per WBS?
> - Is there an advance/down payment?
> - Do you have retention clauses?

**Response from Business:**
> Contract Type is Purchase Orders. Contract value is fixed. Multiple vendors per WBS. Down Payment is advance. Retention clause 5%-10%.

**Configuration Decisions:**
- PO-based procurement (no Outline Agreements)
- Fixed-price POs per WBS
- Multiple POs and vendors supported per WBS element
- Down Payment via Special GL Indicator A
- Retention 5-10% via Special GL Indicator R

---

### QUESTION 3: Milestone & Payment Terms Structure

**Question Asked by Consultant:**
> How are your milestone payments structured within a PO? Specifically:
> - Number of milestones per PO/Contract?
> - What triggers a milestone payment (GR, SES, PS Milestone confirmation)?
> - Are activity payments % based, quantity based, or lump sum?
> - Does payment % change phase to phase?
> - Single or multi-currency?

**Response from Business:**
> Number of Milestones are 7. Payment triggers are Goods Receipt and Service Entry Sheet. Milestone Activities are % based and quantity based. Phase-wise Flexibility - yes. Currency - INR.

**Configuration Decisions:**
- 7 Milestones per project
- Dual trigger: GR (MIGO) + SES (ML81N)
- Mixed payment basis: % based + quantity based
- Phase-wise flexible payment % (varies per phase)
- Single currency: INR

---

### QUESTION 4: Billing & Invoice Processing

**Question Asked by Consultant:**
> How does your invoice verification and payment processing work? Specifically:
> - Single invoice per milestone or multiple partial invoices?
> - MIRO (3-way match) or manual FI posting (FB60)?
> - Is retention deducted automatically or manually?
> - How is mobilization advance recovered?
> - What is the payment due period after milestone approval?
> - Are invoices subject to GST and TDS?

**Response from Business:**
> Invoice Type - Both single invoice per milestone and multiple partial invoices within a milestone. Invoice Verification - MIRO. Retention Deduction - automatically at invoice level. Advance Recovery - deducted proportionally at each milestone. Payment Terms - Net 30. Tax (GST) - GST & TDS.

**Configuration Decisions:**
- Both single and partial invoices supported (Partial Invoice indicator on PO)
- MIRO (Logistics Invoice Verification) for all invoices
- Automatic retention deduction via payment term split
- Proportional advance recovery at each MIRO posting
- Payment Terms: Net 30 (ZM01-ZM05 series)
- Tax: GST via TAXINN procedure + TDS via Withholding Tax

---

### QUESTION 5: Budget Control & Cost Management

**Question Asked by Consultant:**
> How is your budget planning and control structured? Specifically:
> - Original budget only, or supplements and returns too?
> - Budget assigned at WBS Level 1 or each level independently?
> - Hard stop or warning when PO/GR exceeds budget?
> - Detailed cost planning at activity level or only at WBS level?
> - Budget released in phases or fully at project start?
> - Should GR, SES, and invoice costs flow to WBS in PS?
> - Milestone-wise or overall project reporting?

**Response from Business:**
> Budget Type - Original. Budget Distribution - WBS Level 1 + WBS Level 2. Availability Control - hard stop. Cost Planning - not relevant. Budget Release - fully released phase wise. Actual Cost Flow - All costs: GR costs, SES costs, and invoice costs. Reporting - Plan vs Actual.

**Configuration Decisions:**
- Original budget only (no supplements/returns in scope initially)
- Budget distributed at WBS Level 1 and Level 2
- Hard stop (Error) at 100% budget utilization
- Warning at 90% budget utilization
- No detailed cost planning at network activity level
- Phase-wise full budget release per milestone
- All actual costs (GR + SES + Invoice) flow to WBS elements
- Plan vs Actual reporting via PS Information System

---

### QUESTION 6: Organizational Structure & System Landscape

**Question Asked by Consultant:**
> What is your SAP organizational structure? Specifically:
> - Which modules are live/active?
> - Single or multiple company codes?
> - Single or multiple controlling areas?
> - How many plants and how are they structured?
> - Single or multiple purchasing organizations?
> - Existing PS Project Profile or fresh setup?
> - SAP ECC 6.0 or S/4HANA - which version?
> - Greenfield or Brownfield implementation?

**Response from Business:**
> SAP Modules Active - all modules are live: MM, PS, FI, CO, SD, PM. Company Codes - Single. Controlling Area - Single. Plant Structure - Project specific. Purchasing Org - Plant level. Project Profile - Fresh Project. SAP Version - ECC 6.0 EHP8 SoH. Existing Configuration - Greenfield.

**Configuration Decisions:**
- All modules active - full integration possible
- Single company code - no cross-company complexity
- Single controlling area - simplified CO configuration
- Project-specific plants (one plant per project)
- Plant-level purchasing org - POs raised at plant level
- Fresh project profile to be designed: Z_EC_PROFILE
- ECC 6.0 EHP8 SoH - standard transactions (no Fiori mandate)
- Greenfield - clean configuration, no legacy data migration

---

### QUESTION 7: Approval & Release Strategy

**Question Asked by Consultant:**
> How does your approval and release process work? Specifically:
> - Multi-level PO approval based on value slabs?
> - Who approves milestone completion?
> - Single or multi-level SES approval?
> - Is down payment released after separate approval or directly from PO?
> - Who approves budget supplements?
> - SAP standard release strategy or custom workflow?
> - Is there a Delegation of Authority (DOA) matrix?

**Response from Business:**
> PO Release Strategy - multi-level PO approval based on value slabs. Milestone Confirmation Approval - Project Manager. Service Entry Sheet Approval - multi-level approval before MIRO. Down Payment Approval - directly from PO. Budget Supplement Approval - Finance/CFO. Release via - SAP standard release strategy. Delegation of Authority - Yes.

**Configuration Decisions:**
- Multi-level PO release strategy (value slab based)
- PM confirms milestones via CN25/CN27
- Multi-level SES acceptance via ML85
- Down payment released directly from PO (no separate workflow)
- CFO approves budget supplements via CJ36
- SAP standard release strategy (OMGS / ME28 / ME29N)
- DOA matrix mapped to release codes and authorization objects

---

### QUESTION 8: Vendor Master & Payment Configuration

**Question Asked by Consultant:**
> How is your vendor master and payment processing structured? Specifically:
> - How do you classify vendors?
> - What payment methods are used?
> - Are vendor bank accounts in vendor master or invoice-wise?
> - Which TDS sections apply?
> - Are vendors GST registered?
> - Should system auto-block payment until milestone/SES confirmed?
> - Should advance be tracked in separate reconciliation account?
> - Should retention be tracked in separate GL until release?

**Response from Business:**
> Vendor Classification - Subcontractor, Supplier, Consultant, Labour Contractor. Payment Method - Mixed: RTGS, NEFT, Cheque. Bank Details - Yes, vendor bank accounts maintained in vendor master. Withholding Tax TDS sections - 194C (Contractors), 194J (Professionals), 194I (Rent). GST Registration - vendors GST registered (GSTIN). Payment Block - yes, system should automatically block payment until milestone is confirmed and SES approved. Vendor Advance Account - Yes, advance paid to vendor to be tracked in separate reconciliation account (Special GL). Retention Account - Yes, retention amount to be tracked in separate GL account until release after defect liability.

**Configuration Decisions:**
- 4 vendor account groups: ZSUB, ZSUP, ZCON, ZLBR
- Mixed payment methods: RTGS, NEFT, Cheque
- Bank details mandatory in vendor master
- TDS: 194C (1%/2%), 194J (10%), 194I (2%/10%)
- GSTIN mandatory field in vendor master
- Auto payment block on milestone/SES status
- Special GL Indicator A for vendor advances (GL: 198000)
- Special GL Indicator R for retention payable (GL: 197000)

---

## 4. FUNCTIONAL REQUIREMENTS

### 4.1 Project System (PS)

| Req ID | Requirement Description                                             | Priority |
|--------|---------------------------------------------------------------------|----------|
| PS-001 | System shall support 3-level WBS hierarchy                         | High     |
| PS-002 | System shall support 7 milestones per project                      | High     |
| PS-003 | Milestones shall be linkable to WBS elements and Network Activ.    | High     |
| PS-004 | Milestone confirmation shall trigger payment block release         | High     |
| PS-005 | Budget shall be assigned at WBS Level 1 and Level 2               | High     |
| PS-006 | System shall enforce hard stop at 100% budget consumption          | High     |
| PS-007 | System shall issue warning at 90% budget consumption               | Medium   |
| PS-008 | Budget shall be released phase-wise aligned with milestones        | High     |
| PS-009 | All actual costs (GR+SES+Invoice) shall post to WBS elements       | High     |
| PS-010 | PS status profile shall control business transactions              | High     |
| PS-011 | Milestone Trend Analysis report shall be available                 | Medium   |
| PS-012 | Plan vs Actual report shall be available at WBS level              | High     |

### 4.2 Materials Management (MM)

| Req ID | Requirement Description                                             | Priority |
|--------|---------------------------------------------------------------------|----------|
| MM-001 | System shall support project-specific PO document types            | High     |
| MM-002 | POs shall support account assignment category P (WBS)              | High     |
| MM-003 | POs shall support both GR-based and SES-based invoice verification | High     |
| MM-004 | POs shall support partial invoice indicator                        | High     |
| MM-005 | Multi-level PO release strategy based on value slabs               | High     |
| MM-006 | Down payment PO document type (ECAD) shall be available            | High     |
| MM-007 | Service POs shall support multi-level SES acceptance               | High     |
| MM-008 | Multiple vendors shall be assignable per WBS element               | High     |
| MM-009 | Vendor account groups shall reflect vendor classification          | Medium   |
| MM-010 | Payment terms shall support retention split (5% and 10%)           | High     |

### 4.3 Finance & Controlling (FI/CO)

| Req ID | Requirement Description                                             | Priority |
|--------|---------------------------------------------------------------------|----------|
| FI-001 | Special GL Indicator A for vendor down payments                    | High     |
| FI-002 | Special GL Indicator R for retention payable                       | High     |
| FI-003 | Advance recovery shall be deducted proportionally at each MIRO     | High     |
| FI-004 | Retention shall be automatically deducted at invoice level         | High     |
| FI-005 | System shall auto-block payment until milestone confirmed          | High     |
| FI-006 | System shall auto-block payment until SES approved                 | High     |
| FI-007 | TDS shall be deducted per applicable section (194C/194J/194I)      | High     |
| FI-008 | GST (CGST/SGST/IGST) shall be calculated via TAXINN                | High     |
| FI-009 | GSTIN shall be validated from vendor master                        | High     |
| FI-010 | Retention release shall be manual post defect liability period     | High     |
| FI-011 | Payment run (F110) shall support RTGS, NEFT, and Cheque            | High     |
| FI-012 | Advance clearing (F-54) shall be available at milestone completion | High     |

---

## 5. NON-FUNCTIONAL REQUIREMENTS

| Req ID | Requirement                   | Details                              |
|--------|-------------------------------|--------------------------------------|
| NF-001 | SAP Version Compatibility     | ECC 6.0 EHP8 SoH                    |
| NF-002 | Currency                      | INR (Indian Rupee)                  |
| NF-003 | Tax Compliance                | GST Act + Income Tax Act (India)    |
| NF-004 | Availability Control          | Real-time budget check at PO/GR     |
| NF-005 | Authorization & Security      | Role-based access per DOA matrix    |
| NF-006 | Audit Trail                   | All changes logged in change docs   |
| NF-007 | Data Archiving                | Per company data retention policy   |
| NF-008 | System Performance            | PS reports < 30 sec response time   |

---

## 6. SAP CONFIGURATION BLUEPRINT

### 6.1 Project Profile - Transaction: OPSA

```
Project Profile  : Z_EC_PROFILE
Project Type     : Investment Project
Controlling Area : [Your CA]
Currency         : INR
Planning Method  : Bottom-Up
Budget Profile   : Z_EC_BUDGET
Status Profile   : Z_EC_STATUS
Network Profile  : Z_EC_NETWORK
Milestone Profile: Z_EC_MILESTONE
```

### 6.2 WBS Structure - Transaction: OPSX + CJ20N

```
Level 1 - Project Definition : EC-2026-001
Level 2 - Phase WBS          : EC-2026-001-01 (Civil Works)
                               EC-2026-001-02 (Electrical Works)
                               EC-2026-001-03 (Mechanical Works)
Level 3 - Sub-Phase WBS      : EC-2026-001-01-01 (Foundation)
                               EC-2026-001-01-02 (Structure)
                               EC-2026-001-01-03 (Finishing)

WBS Settings:
Account Assignment Element : YES - Active (Level 2 & 3)
Billing Element            : YES - Active (Level 2)
Planning Element           : YES - Active (All Levels)
Budget Relevant            : YES - Active (Level 1 & 2)
```

### 6.3 Milestone Schedule - Transaction: OPSG + CN20

| Milestone | Description              | Pay %  | Trigger                   |
|-----------|--------------------------|--------|---------------------------|
| M1        | Mobilization Advance     | 10%    | PO Release                |
| M2        | Design & Engineering     | 15%    | Document Submission       |
| M3        | Foundation Complete      | 20%    | GR + SES Confirmation     |
| M4        | Structural Complete      | 20%    | GR + SES Confirmation     |
| M5        | MEP Works Complete       | 15%    | GR + SES Confirmation     |
| M6        | Testing & Commissioning  | 12%    | GR + SES Confirmation     |
| M7        | Final Handover           | 8%     | Defect Liability Cleared  |

Note: Retention 5-10% deducted at M3-M6 and released at M7. Total = 100%

### 6.4 Budget Profile - Transaction: OPS9

```
Budget Profile      : Z_EC_BUDGET
Time Frame          : Annual + Overall
Budget Type         : Original Budget Only
Distribution        : Level 1 to Level 2 (Top-Down)
Information Alert   : 85% utilized
Warning Alert       : 90% utilized
Hard Stop (Error)   : 100% utilized
Budget Release      : Phase-wise per Milestone
```

### 6.5 Status Profile - Transaction: BS02

| User Status | Description | Business Impact                   |
|-------------|-------------|-----------------------------------|
| CRTD        | Created     | No PO allowed                     |
| REL         | Released    | PO creation allowed               |
| PRUN        | In Progress | GR/SES posting allowed            |
| MILE        | Milestone   | Payment block released            |
| COMP        | Complete    | Final invoice allowed             |
| CLSD        | Closed      | No further postings allowed       |

### 6.6 PO Document Types - Transaction: OMEC

| Doc Type | Description              | Usage                  |
|----------|--------------------------|------------------------|
| ECPO     | EC Project PO            | Main Milestone PO      |
| ECSA     | EC Service Agreement PO  | Service / SES Based    |
| ECAD     | EC Advance / Down Pmt PO | Mobilization Advance   |
| ECRT     | EC Retention Release PO  | Retention Release      |

```
Key PO Settings:
Account Assignment Category : P (Project/WBS)
Item Category               : B (Limit) / D (Service) / Blank
GR Based IV                 : YES - Active
Partial Invoice             : YES - Active
Down Payment Indicator      : YES - Active (ECAD only)
```

### 6.7 Payment Terms - Transaction: OBB8

| Term Key | Description                           |
|----------|---------------------------------------|
| ZM01     | Milestone Net 30 - Standard           |
| ZM02     | Milestone Net 30 - With 5% Retention  |
| ZM03     | Milestone Net 30 - With 10% Retention |
| ZM04     | Advance Payment - Immediate           |
| ZM05     | Retention Release - Net 30 Post DLP   |

```
ZM02 Payment Term Structure (Example):
Baseline Date    : Invoice Date
Payment Days     : Net 30
Retention Split  : 95% Payable / 5% Blocked
Block Indicator  : R (Retention Block)
```

### 6.8 PO Release Strategy - Transaction: OMGS + OMGQ

| Value Slab     | Release Codes   | Approvers           | Levels |
|----------------|-----------------|---------------------|--------|
| Less 5 Lakhs   | R1              | Site Engineer       | 1      |
| 5 - 25 Lakhs   | R1 > R2         | SE > PM             | 2      |
| 25 - 100 Lakhs | R1 > R2 > R3    | SE > PM > GM        | 3      |
| Above 100 Lakhs| R1> R2> R3> R4  | SE > PM > GM > CFO  | 4      |

```
Release Group     : ZEC (Engineering & Construction)
Release Indicator : 0 = Blocked / 1 = Released / 2 = Released + Changeable
```

### 6.9 Vendor Account Groups - Transaction: OBD3

| Acct Grp | Description        | Number Range    |
|----------|--------------------|-----------------|
| ZSUB     | Subcontractor      | 100000 - 199999 |
| ZSUP     | Supplier           | 200000 - 299999 |
| ZCON     | Consultant         | 300000 - 399999 |
| ZLBR     | Labour Contractor  | 400000 - 499999 |

```
Mandatory Fields per Account Group:
GSTIN Field     : Required
TDS Section     : Required
Bank Details    : Required
Payment Method  : Required
```

### 6.10 Special GL Indicators - Transaction: OBYR + OBYS

| S/GL | Description           | Reconciliation Account           |
|------|-----------------------|----------------------------------|
| A    | Vendor Down Payment   | 198000 (Advance - Vendors)       |
| E    | Down Payment Request  | 198000 (Advance - Vendors)       |
| R    | Retention Payable     | 197000 (Retention Hold)          |

```
GL Account Structure:
100000 : Vendor Reconciliation (Main)
197000 : Vendor Retention Payable (Special GL)
198000 : Vendor Advance / Down Payment (Special GL)
199000 : Retention Released / Cleared
```

### 6.11 Withholding Tax (TDS) - Transaction: SPRO > FI > Withholding Tax

| WT Type | WT Code | Section           | Rate | Base Amount |
|---------|---------|-------------------|------|-------------|
| C1      | C1A     | 194C - Company    |  2%  | Gross Amt   |
| C1      | C1B     | 194C - Individual |  1%  | Gross Amt   |
| J1      | J1A     | 194J - Tech Svc   | 10%  | Gross Amt   |
| J1      | J1B     | 194J - Prof Svc   | 10%  | Gross Amt   |
| I1      | I1A     | 194I - Rent       |  2%  | Gross Amt   |
| I1      | I1B     | 194I - Land/Bldg  | 10%  | Gross Amt   |

```
Key Settings:
Accumulation Type  : Per Vendor Per Year
Threshold Limit    : As per Income Tax Act
Certificate        : Form 16A Generation
eTDS Filing        : Quarterly - Form 26Q
Posting Indicator  : 1 (Post at Invoice)
```

### 6.12 GST Configuration - Transaction: TAXINN Procedure

| Condition Type | Description            | Application       |
|----------------|------------------------|-------------------|
| CGST           | Central GST Input      | Intra-state PO    |
| SGST           | State GST Input        | Intra-state PO    |
| IGST           | Integrated GST Input   | Inter-state PO    |
| UGST           | Union Territory GST    | UT based PO       |

```
Tax Procedure      : TAXINN
Access Sequence    : Based on HSN / SAC Code
GSTIN Validation   : Vendor Master - Tax Number 1
RCM Applicability  : Labour Contractors (Unregistered)
Input Tax Credit   : Tracked per WBS Element
```

### 6.13 Down Payment (Advance) Process Flow

```
Step 1 : PO Creation - Document Type ECAD
         Down Payment Indicator Activated

Step 2 : Down Payment Request (F-47)
         Special GL Indicator : E
         WBS Element Assignment

Step 3 : Down Payment Posting (F-48)
         Special GL Indicator : A
         Debit > Vendor Advance A/c (198000)

Step 4 : Proportional Recovery at Each Milestone (MIRO)
         Recovery = (Total Advance x Milestone %) / Total Contract Value
         Auto-clearing of Special GL at MIRO

Step 5 : Final Clearing (F-54)
         Complete advance cleared at Milestone M7
```

### 6.14 Retention Process Flow

```
Step 1 : Invoice Posted in MIRO - Gross Invoice 100%

Step 2 : Automatic Retention Deduction
         Payment Term ZM02 / ZM03 Applied
         5% or 10% Blocked via Special GL R
         Credit > Retention Payable A/c (197000)

Step 3 : Retention Tracking
         Per Vendor + Per WBS Element
         Defect Liability Period (DLP) Tracked

Step 4 : Retention Release (Post DLP)
         PM Confirms Defect Clearance
         Finance Releases via F-44
         Debit  > Retention Payable (197000)
         Credit > Vendor Main Reconciliation (100000)
```

---

## 7. INTEGRATION REQUIREMENTS

### 7.1 PS-MM Cost Flow Integration

```
Account Assignment Category : P (WBS Element)

Cost Flow:
GR Posting   > Debit WBS Element (Actual Cost)
SES Posting  > Debit WBS Element (Actual Cost)
Invoice (IV) > Debit WBS Element (Commitment Cleared)

Commitment Management:
PO Created   > Commitment Created on WBS
GR Posted    > Commitment Partially Reduced
IV Posted    > Commitment Fully Cleared
```

### 7.2 Payment Block Logic

```
IF Milestone Status not MILE  > Payment Block = M (Milestone Not Confirmed)
IF SES Status not Accepted    > Payment Block = S (SES Pending Approval)
IF Retention % > 0            > Partial Block = R (Retention Hold)
IF Advance Outstanding > 0    > Recovery Deduction Applied at MIRO
```

### 7.3 End-to-End Milestone Payment Flow

```
 1.  Project Creation (CJ20N)
 2.  WBS + Network + Milestone Setup
 3.  Budget Assignment (CJ30 / CJ32)
 4.  PO Creation with WBS Assignment (ME21N)
 5.  Work Execution at Site
 6.  GR Posting (MIGO) + SES Submission (ML81N)
 7.  SES Multi-level Approval (ML85 / MLMR)
 8.  Milestone Confirmation by PM (CN25 / CN27)
 9.  Payment Block Auto-Released
10.  Vendor Invoice Posted in MIRO
     - GST Calculation (TAXINN)
     - TDS Deduction (Withholding Tax)
     - Advance Recovery (Proportional)
     - Retention Deduction (Auto 5-10%)
11.  Payment Run (F110) - Net 30
     - RTGS / NEFT > Electronic Payment
     - Cheque > Physical Payment
12.  Actual Cost Posted to WBS Element
13.  Plan vs Actual Reports (S_ALR_87013532)
```

---

## 8. REPORTING REQUIREMENTS

| Transaction      | Report Description                   | Frequency  |
|------------------|--------------------------------------|------------|
| S_ALR_87013532   | Plan / Actual / Variance by WBS      | Monthly    |
| S_ALR_87013533   | Plan / Actual / Commitment Report    | Monthly    |
| CNS41            | Structure Overview (WBS + Network)   | Weekly     |
| CN41             | Project Information System           | On-demand  |
| CJ31             | Budget Report by WBS                 | Monthly    |
| CJ74             | Milestone Trend Analysis             | Weekly     |
| ME2J             | PO by Project / WBS                  | On-demand  |
| ML81             | Service Entry Sheet Overview         | Weekly     |
| S_P99_41000099   | TDS Certificates (Form 16A)          | Quarterly  |
| J1INQEFILE       | eTDS Return (Form 26Q)               | Quarterly  |

---

## 9. IMPLEMENTATION ROADMAP

### Phase 1 - Foundation (Weeks 1-3)
- PS: Project Profile, WBS Structure, Network Profile, Milestone Configuration
- MM: Document Types, Account Assignment Categories, Number Ranges
- FI: GL Accounts Setup, Special GL Indicators, Reconciliation Accounts

### Phase 2 - Payment Framework (Weeks 4-6)
- MM: Payment Terms (ZM01-ZM05), Release Strategy (Value Slabs), SES Config
- FI: Withholding Tax TDS (194C / 194J / 194I), GST / TAXINN Setup
- FI: Down Payment Config, Retention Config, Payment Block Setup

### Phase 3 - Integration & Testing (Weeks 7-9)
- PS-MM Integration Testing (WBS Account Assignment)
- Budget Availability Control Testing (Hard Stop Validation)
- End-to-End Milestone Payment Cycle Testing
- GST + TDS Calculation Testing
- Advance Recovery + Retention Deduction Testing

### Phase 4 - Reporting & Go-Live (Weeks 10-12)
- PS Information System Reports Configuration
- Authorization Objects & DOA Matrix Implementation
- User Acceptance Testing (UAT)
- User Training & Documentation
- Go-Live & Hypercare Support

---

## 10. GLOSSARY

| Term     | Full Form / Description                                    |
|----------|-------------------------------------------------------------|
| WBS      | Work Breakdown Structure                                   |
| PS       | Project System (SAP Module)                                |
| MM       | Materials Management (SAP Module)                          |
| FI       | Financial Accounting (SAP Module)                          |
|
CO       | Controlling (SAP Module)                                   |
| SD       | Sales & Distribution (SAP Module)                          |
| PM       | Plant Maintenance (SAP Module)                             |
| SES      | Service Entry Sheet                                        |
| GR       | Goods Receipt                                              |
| IV       | Invoice Verification (MIRO)                                |
| PO       | Purchase Order                                             |
| LIV      | Logistics Invoice Verification                             |
| TDS      | Tax Deducted at Source                                     |
| GST      | Goods and Services Tax                                     |
| CGST     | Central Goods and Services Tax                             |
| SGST     | State Goods and Services Tax                               |
| IGST     | Integrated Goods and Services Tax                          |
| UGST     | Union Territory Goods and Services Tax                     |
| GSTIN    | GST Identification Number                                  |
| DLP      | Defect Liability Period                                    |
| DOA      | Delegation of Authority                                    |
| RTGS     | Real Time Gross Settlement                                 |
| NEFT     | National Electronic Funds Transfer                         |
| EHP      | Enhancement Package                                        |
| SoH      | Suite on HANA                                              |
| TAXINN   | Indian Tax Procedure in SAP                                |
| RCM      | Reverse Charge Mechanism (under GST)                       |
| MIRO     | SAP Transaction - Logistics Invoice Verification           |
| MIGO     | SAP Transaction - Goods Movement                           |
| MEP      | Mechanical, Electrical & Plumbing                          |
| UAT      | User Acceptance Testing                                    |

---

*End of SRS Document*
*Document: Draft v1.0 | Date: 2026-03-03 | Prepared by: GitHub Copilot*
*For: PurviGandhi0 - SAP MM & PS Consultant
