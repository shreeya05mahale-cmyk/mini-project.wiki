# KLE Tech University Asset & Procurement System

## 📊 Implementation Progress Tracker

| Engine / Module | Scope | Status | Completion % |
|---|---|---|---|
| **Engine 4** | Foundation, Auth, Sessions & Dashboard | ✅ Completed | 100% |
| **Database & Schema** | 3NF Normalization, Indexes, JSONB Specs | ✅ Completed | 100% |
| **API Documentation** | OpenAPI 3.0 & Swagger UI at `/api-docs` | ✅ Completed | 100% |
| **Real Asset Ingestion** | Lab 1-7 Desktops & Register Provenance (286 PCs) | ✅ Completed | 100% |
| **Engine 2** | Asset Registry & Interactive Lab Overview (`/inventory.html`) | ✅ Completed | 100% |
| **Engine 1** | Purchase Requisition & Multi-Tier Approvals | ⏳ Next Up | 0% |
| **Engine 1 (Procurement)** | Quotations & Purchase Order Generation | ⏳ Pending | 0% |
| **Engine 2 (Store)** | Goods Receipts & Delivery Reconciliation | ⏳ Pending | 0% |
| **Engine 2 & 3** | Internal Stock Transfers & Audit Reports | ⏳ Pending | 0% |

---

## 💻 University Asset Inventory by Lab

* **Lab 1:** 43 PCs *(HP Prodesk 400 G7 — Reg #296)*
* **Lab 2:** 62 PCs *(HP Prodesk 2 AI Towers — Reg #728 + Fingers H110)*
* **Lab 3:** 45 PCs *(HP Prodesk 2 AI Towers — Reg #728 + HP 280 G1/G3)*
* **Lab 4:** 43 PCs *(HP 280 G9 — Reg #419 + HP 280 G1)*
* **Lab 5:** 43 PCs *(Lenovo IdeaCentre 3 — Reg #279 + HP 280 G3)*
* **Lab 7:** 46 PCs *(HP Prodesk 2 AI Towers — Reg #728 + HP 280 G3 + Lenovo ThinkCentre)*
* **C-Lab 1:** 1 PC *(Computing Lab 1)*
* **C-Lab 2:** 3 PCs *(Projector PC, Lab machine, Faculty PC)*
* **Total Tracked:** **286 Physical Desktop Units**

### 🏢 Official University Suppliers Directory (65 Registered Vendors)

The `suppliers` table is populated with 65 registered university vendors imported from the official InfoCell vendor registry:
* **Hardware & Workstations:** Pursuit Technologies, Pursuit IT Solutions, RT Computers, Arpita Office Automation, Microcon Computers
* **Network Infrastructure:** Automation Technologies (Mangalore), Net-Soft Systems, BSNL, Tajus Network
* **Software & Solutions:** DeepRoot Linux, Wipro Infotech, IBM Bangalore, Quick Heal, Satcom Infotech

## Institutional Purchase Requisition & Multi-Tier Approval Workflow

### 1. Overview
Digitalization of the university equipment requisition process for KLE Technological University, modeled on the physical institutional "APPROVAL REQUEST LETTER" format.

### 2. Authority Hierarchy & Threshold Tiers
Initiated strictly by Department Heads (HOD) and scrutinized by the InfoCell Coordinator before administrative clearance:
- **Tier 1 (Up to ₹50,000)**: HOD → InfoCell Coordinator → Registrar
- **Tier 2 (₹50,001 to ₹2,00,000)**: HOD → InfoCell Coordinator → Registrar → Vice Chancellor (VC)
- **Tier 3 (Above ₹2,00,000)**: HOD → InfoCell Coordinator → Registrar → VC → Pro Chancellor (PC)

### 3. Rejection Circuit Breaker
If any authority rejects a requisition:
1. The sequential routing halts immediately.
2. The overall request status transitions to `REJECTED`.
3. Mandatory scrutiny grounds/remarks are recorded.
4. The HOD Dashboard is notified with an alert banner detailing the decision.