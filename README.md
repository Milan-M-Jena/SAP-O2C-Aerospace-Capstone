# 🛫 SAP O2C Process Simulation — Aerospace Industry

![SAP](https://img.shields.io/badge/SAP-S%2F4HANA-0FAAFF?style=for-the-badge&logo=sap&logoColor=white)
![Module](https://img.shields.io/badge/Module-Sales_%26_Distribution-1B3A6B?style=for-the-badge)
![HTML5](https://img.shields.io/badge/Simulator-HTML5%2FCSS3%2FJS-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Industry](https://img.shields.io/badge/Industry-Aerospace_%26_Defense-2E6DA4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-27AE60?style=for-the-badge)

> **Capstone Project | SAP SD Module | KIIT School of Computer Engineering | Batch 2023–2027**

This repository contains the complete Capstone Project for the SAP SD (Sales & Distribution) module, simulating a full **Order-to-Cash (O2C) cycle** for **Zenith AeroSystems Ltd.** — a fictional Tier-1 aerospace & defense manufacturer supplying Titanium Turbine Blades to global airlines.

The project demonstrates an end-to-end O2C implementation on **SAP S/4HANA**, handling the distribution of high-precision aerospace components with advanced features including **Batch Management**, **Quality Inspection Integration**, and **Automatic Credit Management**.

---

## 👤 Student Details

| Field               | Value                         |
| ------------------- | ----------------------------- |
| **Name**            | MILAN MIPSITA JENA            |
| **Roll Number**     | 23052813                      |
| **Batch / Program** | 2023–2027 · B.Tech CSE        |
| **Module**          | SAP SD — Sales & Distribution |
| **Platform**        | SAP S/4HANA                   |
| **Submission Date** | 21 April, 2026                |

---

## 🏢 Project Scenario

|                 |                                                         |
| --------------- | ------------------------------------------------------- |
| **Company**     | Zenith AeroSystems Ltd.                                 |
| **Industry**    | Aerospace & Defense Manufacturing                       |
| **Customer**    | Global Airlines Inc. (Account #500129)                  |
| **Product**     | TURB-X90 — Titanium Turbine Blade (Heat No: HN-2024-09) |
| **Order Value** | $2,399,040 (50 units × $48,000 with bulk discount)      |
| **Batch**       | BT-TURB-004 · Storage Location: SL01 (Bonded Warehouse) |

---

## ⚡ Key Features

- 🔄 **Full O2C Cycle**: Inquiry (VA11) → Quotation (VA21) → Sales Order (VA01) → Delivery (VL01N) → PGI (VL02N) → Billing (VF01) → Payment Clearing (F-28)
- 🔬 **Batch Management**: Each turbine blade order tracks a unique Heat Number for full FAA/DGCA material traceability
- 💳 **Credit Management**: Automatic credit check (FD32) executed at sales order creation — orders blocked if limit exceeded
- 🛡️ **QM Integration**: Quality Inspection lot auto-created upon outbound delivery; shipment hard-blocked until inspection clearance
- 💰 **Automated Pricing**: Condition Records (PR00) with tiered bulk discount logic (4% on orders > 40 units)
- 🔗 **Cross-Module Integration**: SD → MM → FI → QM with automatic accounting postings at every logistics event

---

## 🗂️ Repository Structure

```
SAP-O2C-Aerospace-Capstone/
│
├── index.html               ← Interactive O2C Process Tracker (open in browser)
├── README.md                ← This file
│
├── Documentation/
│   └── Project_Report.pdf   ← Full 8-page project documentation
│
├── Flowchart/
│   └── O2C_Swimlane_Map.png ← Swimlane process flowchart (SD/MM/FI)
│
└── Screenshots/
    ├── VA01_Sales_Order.png
    ├── VL01N_Delivery.png
    ├── VF01_Billing.png
    └── F28_Payment.png
```

---

## 📋 Transaction Codes (T-Codes) Used

| T-Code  | Transaction              | Module | Description                             |
| ------- | ------------------------ | ------ | --------------------------------------- |
| `VA11`  | Create Inquiry           | SD     | Customer inquiry for 50 turbine blades  |
| `VA21`  | Create Quotation         | SD     | 30-day quotation with bulk pricing      |
| `VA01`  | Create Sales Order       | SD     | Order with ATP + credit check           |
| `CO09`  | Availability Overview    | MM     | Stock availability check at batch level |
| `VL01N` | Create Outbound Delivery | SD/MM  | Delivery with QM inspection lot         |
| `VL02N` | Change Delivery (PGI)    | SD/MM  | Post Goods Issue — inventory reduced    |
| `VF01`  | Create Billing Document  | SD/FI  | Invoice + auto FI document              |
| `FBL5N` | Customer Line Items      | FI     | AR open item report                     |
| `F-28`  | Post Incoming Payment    | FI     | Payment clearing — cycle closed         |

---

## 🖥️ O2C Process Flow

```
Customer Inquiry        →   Quotation (VA21)     →   Sales Order (VA01)
      [VA11]                                              ↓
                                                ATP Check + Credit Check (FD32)
                                                          ↓
                                                 Outbound Delivery (VL01N)
                                                          ↓
                                                  QM Inspection Gate ⚠️
                                                          ↓
                                                 Post Goods Issue (VL02N)
                                               COGS Dr $1.2M / Inventory Cr
                                                          ↓
                                                Billing / Invoice (VF01)
                                                AR Dr $2.4M / Revenue Cr
                                                          ↓
                                                Incoming Payment (F-28) ✅
                                                   AR Balance = $0.00
```

---

## 🚀 How to Run the Dashboard

1. **Clone or download** this repository
2. **Open `index.html`** in any modern web browser (Chrome, Firefox, Edge)
3. **Click through** each process step to view SAP screen simulations and master data
4. No server or SAP system required — runs entirely in the browser

---

## 🖼️ Process Screenshots (SAP S/4HANA)

### 1. Inquiry (VA11)

![Inquiry](Screenshots/VA11_Sales_Order.png)

### 2. Sales Order Creation (VA01)

![Sales Order](Screenshots/VA01_Sales_Order.png)

### 3. Outbound Delivery (VL01N)

![Delivery](Screenshots/VL01N_Delivery.png)

### 4. Issue related to Goods (VL02N)

![GoodsIssue](Screenshots/VL02N_GoodsIssue.png)

### 5. Billing & Invoicing (VF01)

![Billing](Screenshots/VF01_Billing.png)

### 6. Incoming Payment & Clearing (F-28)

![Payment](Screenshots/F28_Payment.png)

---

```bash
git clone https://github.com/Milan-M-Jana/SAP-O2C-Aerospace-Capstone.git
cd SAP-O2C-Aerospace-Capstone
open index.html
```

---

## 🛠️ Tech Stack

| Component          | Technology                      |
| ------------------ | ------------------------------- |
| **ERP Platform**   | SAP S/4HANA                     |
| **Primary Module** | SD — Sales & Distribution       |
| **Integration**    | MM, FI, QM                      |
| **Dashboard**      | HTML5, CSS3, Vanilla JavaScript |
| **Documentation**  | PDF (A4, Arial)                 |

---

## 🏆 Unique Project Highlights

1. 🛩️ **Industry-specific Aerospace scenario** with FAA/DGCA compliance requirements
2. 🔬 **Batch + Heat Number tracking** for full material traceability at component level
3. 💲 **Advanced pricing via PR00** condition records with bulk discount logic
4. 🚧 **QM gate** — shipment blocked until quality inspection clearance (hard system block)
5. 📊 **Cross-module FI auto-postings** at every logistics event — zero manual journals
6. 🌐 **Interactive browser-based O2C tracker** dashboard with live document flow

---

## 📊 Accounting Entries Generated

| Event                    | Debit             | Credit                 | Amount     |
| ------------------------ | ----------------- | ---------------------- | ---------- |
| Post Goods Issue (VL02N) | COGS A/c (400000) | Inventory A/c (300000) | $1,200,000 |
| Billing (VF01)           | AR A/c (130000)   | Sales Revenue (800100) | $2,399,040 |
| Payment (F-28)           | Bank A/c (113100) | AR A/c (130000)        | $2,399,040 |

---

## Future Improvements

- SAP Fiori integration for mobile-first order tracking
- SAP BTP for real-time analytics dashboards
- AI-driven demand forecasting using SAP IBP
- EDI integration for automated customer order intake

---

## 📄 License

This project is submitted as an academic capstone and is intended for educational purposes only.

---

<p align="center">
  Made with ❤️ for KIIT School of Computer Engineering · Capstone 2026<br/>
  <strong>Zenith AeroSystems Ltd. — SAP S/4HANA O2C Simulation</strong>
</p>

_Capstone Project — SAP SD Module | Zenith AeroSystems Ltd. | 2026_
