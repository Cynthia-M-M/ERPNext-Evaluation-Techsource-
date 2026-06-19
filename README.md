# 🚀 ERPNext Evaluation & Implementation: Techsource Pvt. Ltd.

![ERPNext](https://img.shields.io/badge/ERPNext-System_Configuration-blue?logo=frappe) ![Domain](https://img.shields.io/badge/Domain-Manufacturing_%26_Retail-success) ![Role](https://img.shields.io/badge/Role-Functional_Consultant-orange)

> **Executive Summary:** A comprehensive, end-to-end evaluation and functional configuration of ERPNext for **Techsource Pvt. Ltd.**, an enterprise operating in hardware manufacturing and B2B retail. 

This repository serves as a functional portfolio piece demonstrating deep expertise in mapping complex business processes to the Frappe/ERPNext ecosystem without requiring custom code overhead.

---

## 📂 Repository Contents

* 📄 **[Techsource_ERPNext_Evaluation.pdf](./Techsource_ERPNext_Evaluation.pdf)** - *The complete functional specification and visual proof of execution.*

*(Note: Open the PDF above to view the step-by-step transaction ledgers, stock movements, and system screenshots).*

---

## ⚙️ Core Architectures & Modules Configured

### 🏭 1. Manufacturing Cycle (BOM to Finished Goods)
Architected a complete production cycle for physical hardware (Bluetooth Speakers).
* **Master Data:** Setup Item Masters differentiating Finished Goods and Raw Materials.
* **Production Planning:** Created Multi-level **Bills of Materials (BOM)**.
* **Execution:** Generated **Work Orders** and executed discrete Manufacturing entries, capturing exact stock movements from the *Raw Material Store* to *Work in Progress (WIP)*, and finally to the *Central Warehouse*.

### 📦 2. Supply Chain & Serialized Inventory
Implemented rigorous stock control mechanisms to ensure end-to-end traceability.
* **Serial & Batch Management:** Configured distinct tracking bundles (e.g., Batch `B01`, Serials `1122`, `3344`) to optimize database scalability while maintaining compliance.
* **Multi-Warehouse Architecture:** Mapped a global warehouse tree including *Central*, *Raw Material*, *Service Spare*, *India Branches (Mumbai, Delhi)*, and *Middle East (Dubai, Egypt)*.
* **Stock Allocation:** Utilized the **Stock Reservation** engine to ring-fence available stock against confirmed Sales Orders, preventing inventory overselling.

### 🔄 3. Procure-to-Pay (P2P) Cycle
Designed an efficient purchasing pipeline ensuring best-value vendor selection.
* Initiated **Material Requests** bridging service items and stock items.
* Broadcasted **Requests for Quotation (RFQs)** and analyzed comparative **Supplier Quotations**.
* Completed the cycle through **Purchase Orders**, **Purchase Receipts**, and **Purchase Invoices**, verifying exact Stock Ledger and General Ledger impacts.

### 💰 4. Order-to-Cash (O2C) Cycle
Mapped the B2B customer journey from initial inquiry to final revenue realization.
* Generated **Quotations** with variable discounting logic.
* Processed confirmed **Sales Orders**.
* Executed **Delivery Notes** and generated **Sales Invoices**, finalizing the Accounts Receivable (AR) impact and revenue recognition.

---

## 📊 Financial & Accounting Architecture

Configured a structured **Chart of Accounts (CoA)** tailored for a hybrid manufacturing/service enterprise, ensuring pristine General Ledger postings for every stock and sales transaction.

**Key Ledger Nodes:**
* `Assets`: Bank - HDFC, Bank - ICICI
* `Income`: Hardware Sales Income, Service Income, AMC Income
* `Expenses`: Internet & Communication, Travel & Conveyance, Repair & Maintenance, Marketing Expense

---

## 🛠️ Skills Demonstrated
* ERP System Configuration & Master Data Management (MDM)
* Business Process Mapping (BPM)
* Inventory Traceability & Serialized Logistics
* Financial Ledger Impact Analysis
* Frappe Framework Functional Navigation

---
*Built as part of an advanced ERPNext Evaluation and Certification program.*
