# NETWORKWALKS-MOSES-MAKUNGU-WK4-PM1-CYBERSECURITY-PENETRATION-TESTING & VULNERABILITY ASSESSMENT.

# Mediroza General Hospital

## 1. Report Details

| Field | Detail |
| :--- | :--- |
| **Pentester Name** | Moses Makungu|
| **Program / Batch** | Networkwalks Cybersecurity Program, Batch B084 |
| **Target** | `medirozahospital.com` (practice/lab target) |
| **Test Type** | Black-box penetration test |
| **Test Date** | 27 November 2026 |
| **Milestones Completed** | M1 (Authentication Bypass), M2 (Password Cracking & Data Review), M3 (Critical Data Exposure) |

## 2. Liability Disclaimer

This work is conducted strictly for educational and research purposes against `medirozahospital.com`, a sandboxed practice target provided by Networkwalks Academy for this assessment. No real hospital, patient, or individual is involved, and no systems outside this authorized lab environment were tested.
## 3. Executive Summary
The penetration test identified three critical security weaknesses in the Mediroza General Hospital Patient Portal:
1. SQL Injection: Allowed unauthorized access through the patient login system.
2. Weak PDF Encryption: Patient reports were protected by easily guessable passwords.
3. Backup Exposure: PDF metadata revealed a path to an exposed database backup containing confidential employee salary and shareholder equity records.
## 4. Scope and Methodology

**Scope:** `https://medirozahospital.com`, including the Patient Portal, downloadable reports, and publicly accessible directories.

**Methodology:** The assessment followed four phases:

1. **Reconnaissance:** Examining application pages and authentication source code.
2. **SQL Injection Testing:** Assessing the login form for authentication bypass vulnerabilities.
3. **Password Auditing:** Extracting hashes and testing the strength of PDF passwords.
4. **Metadata Analysis:** Examining document metadata and identifying potentially exposed server resources.

5. 
## 5. Milestone 1 — Authentication Bypass (SQL Injection)

### 5.1 Reconnaissance
Navigating the target revealed four public pages (`Home`, `About`, `Doctors`, `Contact`) alongside a **Patient Portal** login interface.


Inspecting the page source showed the login form submits `username` and `password` fields directly to `login.php` with no client-side validation or CSRF protections.


### 5.2 Testing for SQL Injection

* **Payload 1 (Error-Based Detection):**
  * **Username:** `' OR '1'='1`
  * **Password:** *(blank)*
  * **Result:** The application returned a raw MySQL syntax error directly in the browser:
    ```text
    Warning: mysqli_query(): You have an error in your SQL syntax; check the manual
    that corresponds to your MySQL server version for the right syntax to use near
    ''' OR '1'='1' at line 1
    ```
  
  * **Analysis:** User input is concatenated directly into the backend SQL query without prepared statements or parameterization.

* **Payload 2 (Authentication Bypass):**
  * **Username:** `admin'-- -`
  * **Password:** *(blank)*
  * **Result:** The `-- -` sequence commented out the remainder of the SQL query, bypassing password verification entirely and granting immediate access to the **"My lab reports"** dashboard.


Three encrypted PDF pathology reports were discovered and downloaded:
* `patient_report_1.pdf`
* `patient_report_2.pdf`
* `patient_report_3.pdf`

> **Finding:** Authentication Bypass via SQL Injection — **Critical**

---

## 6. Milestone 2 — Password Cracking and Data Review

### 6.1 Hash Extraction & John the Ripper Attempt
Password hashes were extracted from all three downloaded PDFs using `pdf2john`:

```bash
pdf2john patient_report_1.pdf > hash1.txt
pdf2john patient_report_2.pdf > hash2.txt
pdf2john patient_report_3.pdf > hash3.txt
