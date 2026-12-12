# Finance & Accounts MIS Automation (Excel Portfolio Project)

## 📌 Project Overview
This end-to-end Microsoft Excel workbook automates core accounting, financial reconciliation, tax compliance, and payroll workflows for a UAE-based entity (**HABOTCONNECT FZCO**). All four operational modules dynamically feed into an **Executive Summary Dashboard** to provide real-time financial visibility and audit-ready metrics in **AED**.

---

## 📊 Key Project Findings & Verified Metrics

| Module / Task | Core Accounting Logic Applied | Verified Output (AED) |
| :--- | :--- | :--- |
| **1. Bank Reconciliation** | Identified and adjusted 4 ledger discrepancies: Transposition error (+90), Duplicate entry (+2,000), Omitted bank fee (-150), and Slide error (-450). | **101,200.00** *(Reconciled Balance)* |
| **2. UAE VAT Return (Form VAT201)** | Computed 5% Output VAT (3,250) on domestic sales (excluding Zero-Rated Export `INV-1004`) less 5% Input VAT (645) (excluding Exempt FreeZone Fee `BILL-503`). | **2,605.00** *(Net VAT Payable)* |
| **3. Monthly Payroll & Gratuity** | Calculated June 2026 payroll on a 30-day basis: Gross (47,000) minus LOP deductions (2,800) plus End-of-Service Gratuity & Leave Encashment (11,883.33) for resigning staff. | **56,083.33** *(Net Payroll Payable)* |
| **4. Accounts Payable Tracker** | Extracted 7 vendor bills from raw email/scan data, separating Operating Expenses (8,920) from Capital Expenditure / IT Fixed Assets (10,400 for 2 MacBooks). | **19,320.00** *(Total Vendor Payables)* |

---

## 🛠️ Key Excel Formulas & Accounting Skills Used
* **Audit & Reconciliation:** Variance formulas (`Bank - Ledger`), Adjustment Journal Vouchers, and Duplicate/Omission tracking.
* **Conditional Logic & Tax Rules:** `IF`, `IFS`, and `SUMIFS` to separate Standard Rated (5%), Zero-Rated (0%), and Exempt supplies, as well as Paid (Sick) vs. Unpaid (Casual/Unapproved) leaves.
* **Payroll & Gratuity Automation:** Dynamic pro-rata calculations for Loss of Pay (`Gross/30 × LOP Days`), Leave Encashment (`Basic/30 × Accumulated Days`), and UAE End-of-Service Gratuity (`Basic/30 × 21 × Completed Years`).
* **Data Extraction & Categorization:** Structured multi-invoice tracking separating **OpEx** vs. **CapEx** with automated due-date monitoring.

---

### Project Previews

### 1. Executive Summary Dashboard
![Executive Summary](Tab1_Executive_Summary.png)

### 2. Bank Reconciliation & Journal Entries
![Bank Reconciliation](Tab2_Bank_Reconciliation.png)

#### 3. UAE VAT Calculation (Form VAT201 Draft)
![UAE VAT Calculation](Tab%203%20(Task%202%20%E2%80%93%20UAE%20VAT%20Draft%20Calculation).png)

#### 4. Monthly Payroll & End-of-Service Settlement
![Payroll Calculation](Tab%204%20(Task%203%20%E2%80%93%20Payroll%20Calculation).png)

#### 5. Accounts Payable Extraction
![Accounts Payable](Tab%205%20(Task%204%20%E2%80%93%20Accounts%20Payable%20Extraction).png)
