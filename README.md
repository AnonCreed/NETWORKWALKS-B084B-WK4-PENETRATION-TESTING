# NetworkWalks Cybersecurity Internship – Week 4

## Penetration Testing Project

### Mediroza General Hospital | Black-Box Penetration Testing

**Student:** Amir Bhattarai  
**Program:** NetworkWalks Cybersecurity Internship  
**Batch:** B084B  
**Target:** https://medirozahospital.com  
**Assessment Type:** Black-Box Penetration Test and Vulnerability Assessment  
**Date:** 27 November 2026  
**Status:** ✅ Complete – evidence and final VAPT report available

**📄 Final report:** [Mediroza-Week4-VAPT-Report.pdf](M4-Report/Mediroza-Week4-VAPT-Report.pdf)

---

## 1. Project Overview

This repository documents a black-box penetration testing assessment of the Mediroza General Hospital web application, completed as the Week 4 project of the NetworkWalks Cybersecurity Internship.

The assessment focused on identifying security weaknesses, reviewing exposed resources, evaluating document password protection, and documenting potential information disclosure risks.

The project was divided into four milestones:

| Milestone | Focus | Status |
|---|---|---|
| **M1 – Initial Access** | Patient portal access and identification of three protected PDF reports | ✅ Complete |
| **M2 – Data Extraction** | PDF password recovery and document metadata inspection | ✅ Complete |
| **M3 – Data Exposure** | Review of `robots.txt`, publicly accessible directories and an exposed SQL database backup | ✅ Complete |
| **M4 – Reporting** | Final penetration testing report | ✅ Complete |

---

## 2. Scope and Authorization

**Target domain:** `https://medirozahospital.com`

The project brief states that written authorization was provided for testing the specified target domain.

The assessment followed the project restrictions:

- Testing limited to the specified target domain.
- No social engineering.
- No denial-of-service testing.
- No testing outside the agreed scope.

---

## 3. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Kali Linux | Testing environment |
| Firefox | Website and directory inspection |
| NetworkWalks Hash Calculator | PDF hash extraction |
| NetworkWalks Password Cracker | PDF password recovery |
| Custom wordlist | Additional password recovery attempt |
| John the Ripper | Additional PDF password recovery attempt |
| PDF metadata inspection (`pdfinfo`) | Document metadata inspection |

---

## 4. Project Milestones

### M1 – Initial Access

The patient portal at `/patient/portal.php` was reviewed. After access was obtained, the portal displayed a **“My lab reports”** page containing three password-protected PDF reports:

| Report | Lab Reference | Date | File Type |
|---|---|---|---|
| Pathology Report – S. Dlamini | LR-2024-1187 | 2024-11-04 | PDF (encrypted) |
| Pathology Report – P. Reddy | LR-2024-1192 | 2024-11-05 | PDF (encrypted) |
| Pathology Report – E. Thompson | LR-2024-1205 | 2024-11-06 | PDF (encrypted) |

The observed portal authentication behaviour was recorded as consistent with a possible SQL-injection authentication bypass. This remains **provisional** because the server-side implementation was not independently verified.

**Evidence collected:**

- Patient portal access screenshot.
- Screenshot showing the three PDF report entries.

### M2 – Data Extraction

The three protected PDF files were processed using the NetworkWalks password-recovery tools.

- **PDF 1** was recovered with the built-in 100-word list (`123456`).
- **PDF 2** was recovered with the built-in 100-word list (`password`).
- **PDF 3** did not match the built-in list and required a **custom wordlist**; the password was recovered as `!@#$%^&`.

The PDF 3 properties were also inspected, revealing the author metadata value **`j.malik`** (shown as “J. Malik” in the project notes), along with `Mediroza CMS 1.4.2` as the creator and `Mediroza Lab Reporting Module` as the producer.

**Results:**

| PDF | Recovered Password | Method | Status |
|---|---|---|---|
| `patient_report_1.pdf` – S. Dlamini | `123456` | Built-in 100-word list | ✅ Cracked |
| `patient_report_2.pdf` – P. Reddy | `password` | Built-in 100-word list | ✅ Cracked |
| `patient_report_3.pdf` – E. Thompson | `!@#$%^&` | Custom wordlist | ✅ Cracked |

**Evidence collected:**

- PDF 1 password recovery screenshot.
- PDF 2 password recovery screenshot.
- PDF 3 password recovery screenshot.
- PDF 3 metadata export (`PDF3-Metadata.txt`).

### M3 – Data Exposure

The assessment reviewed the website’s `robots.txt` file and identified references to restricted or older application paths:

```text
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/

Sitemap: https://medirozahospital.com/sitemap.xml
```

The `/old/` directory displayed a publicly accessible directory listing containing:

```text
mediroza_db_backup_2019.sql
```

The visible SQL backup content included staff and shareholder table structures:

- **`staff` table fields:** `id`, `full_name`, `job_title`, `department`, `email`, `phone`, `national_id`, `monthly_salary_zar`, `date_joined`
- **`shareholders` table fields:** `id`, `shareholder_name`, `share_percent`, `shares_held`, `share_class`

The backup therefore exposed the structure and contents of confidential employee and ownership records. The actual records are visible in the evidence screenshots and are **not reproduced in this README** for data-minimisation reasons.

**Evidence collected:**

- `robots.txt` screenshot.
- `/old/` directory listing screenshot.
- SQL backup staff table screenshot.
- SQL backup shareholder table screenshot.

### M4 – Penetration Testing Report

The consolidated VAPT report is available in the **`M4-Report/`** folder:

- 📄 [Mediroza-Week4-VAPT-Report.pdf](M4-Report/Mediroza-Week4-VAPT-Report.pdf) – final report (15 pages)
- 📝 [Mediroza-Week4-VAPT-Report.tex](M4-Report/Mediroza-Week4-VAPT-Report.tex) – editable LaTeX source

The report covers:

- Executive overview and assessment scope.
- Tools and methodology.
- Security findings and evidence.
- Risk ratings and potential impact.
- Recommendations and remediation priorities.
- Conclusion and evidence register.

The report uses sanitised copies of the password-recovery screenshots and cropped table-structure figures. Recovered passwords and record-level SQL values are withheld from the report; the original evidence remains in the M1–M3 folders.

---

## 5. Key Findings Summary

| # | Finding | Severity |
|---|---|---|
| 1 | Patient portal authentication behaviour consistent with possible SQL injection | **High – provisional** |
| 2 | Weak password protection on the PDF reports | **Medium – provisional** |
| 3 | PDF document metadata disclosure (`j.malik`) | **Low – provisional** |
| 4 | Public directory listing exposing the SQL database backup | **Critical – provisional** |
| 5 | Sensitive staff and shareholder data structures in the exposed backup | **High – subfinding of #4** |

Risk ratings are qualitative and provisional, based on the available project evidence. The underlying server-side implementation and authenticity of displayed records were not independently verified. Finding #5 describes the data categories in the exposed backup and is not counted as a separate independent exposure from #4.

---

## 6. Recommendations

The following security improvements are recommended:

1. Use parameterized SQL queries and prepared statements.
2. Enforce server-side authentication and authorization for patient reports.
3. Disable public directory indexing.
4. Remove database backups from publicly accessible directories.
5. Store backups in encrypted, access-controlled locations.
6. Use strong document encryption and secure report distribution.
7. Remove unnecessary metadata from externally distributed documents.
8. Review server logs and monitor suspicious access attempts.
9. Conduct a security retest after remediation.

---

## 7. Repository Structure

```text
NETWORKWALKS-B084B-WK4-PENETRATION-TESTING/
│
├── M1-Initial-Access/
│   ├── Patient-Portal-Access.png
│   └── Three-PDF-Reports.png
│
├── M2-Data-Extraction/
│   ├── PDF1-Password-Recovery.png
│   ├── PDF2-Password-Recovery.png
│   ├── PDF3-Password-Recovery.png
│   └── PDF3-Metadata.txt
│
├── M3-Data-Exposure/
│   ├── robots-txt.png
│   ├── old-directory-listing.png
│   ├── staff-table.png
│   └── shareholder-table.png
│
├── M4-Report/
│   ├── Mediroza-Week4-VAPT-Report.pdf
│   ├── Mediroza-Week4-VAPT-Report.tex
│   ├── README.md
│   └── figures/
│       ├── PDF1-Password-Recovery.png
│       ├── PDF2-Password-Recovery.png
│       ├── PDF3-Password-Recovery.png
│       ├── staff-structure.png
│       └── shareholder-structure.png
│
└── README.md
```

---

## 8. Evidence Register

### M1 – Initial Access

| Screenshot | Description |
|---|---|
| <img src="M1-Initial-Access/Patient-Portal-Access.png" width="700" alt="Patient portal access"> | Access to the patient portal showing the “My lab reports” page |
| <img src="M1-Initial-Access/Three-PDF-Reports.png" width="700" alt="Three protected PDF reports"> | The three encrypted pathology reports available for download |

### M2 – Data Extraction

| Screenshot | Description |
|---|---|
| <img src="M2-Data-Extraction/PDF1-Password-Recovery.png" width="500" alt="PDF 1 password recovery"> | PDF 1 password recovered with the built-in wordlist (`123456`) |
| <img src="M2-Data-Extraction/PDF2-Password-Recovery.png" width="500" alt="PDF 2 password recovery"> | PDF 2 password recovered with the built-in wordlist (`password`) |
| <img src="M2-Data-Extraction/PDF3-Password-Recovery.png" width="500" alt="PDF 3 password recovery"> | PDF 3 password recovered with a custom wordlist (`!@#$%^&`) |
| [`PDF3-Metadata.txt`](M2-Data-Extraction/PDF3-Metadata.txt) | PDF 3 metadata export showing `Author: j.malik`, `Creator: Mediroza CMS 1.4.2` and RC4 encryption |

### M3 – Data Exposure

| Screenshot | Description |
|---|---|
| <img src="M3-Data-Exposure/robots-txt.png" width="700" alt="robots.txt"> | `robots.txt` disclosing `/patient/`, `/staff/` and `/old/` |
| <img src="M3-Data-Exposure/old-directory-listing.png" width="750" alt="Old directory listing"> | Public `/old/` directory listing exposing `mediroza_db_backup_2019.sql` |
| <img src="M3-Data-Exposure/staff-table.png" width="750" alt="Staff table"> | SQL backup `staff` table structure and records |
| <img src="M3-Data-Exposure/shareholder-table.png" width="750" alt="Shareholders table"> | SQL backup `shareholders` table structure and records |

---

## 9. Conclusion

The Week 4 project provided practical experience in web application assessment, authentication testing, PDF password recovery, document metadata inspection, and identifying exposed server resources.

The assessment highlighted the importance of secure authentication, proper backup storage, access control, and protection of confidential information.

This repository documents the project milestones, collected evidence, and includes the final penetration testing report.

---

**Project:** NetworkWalks Cybersecurity Internship – Week 4  
**Target:** Mediroza General Hospital  
**Batch:** B084B

> **Disclaimer:** This repository is intended for educational and authorized cybersecurity assessment purposes only. Testing activities were conducted within the scope described in the project brief. Do not use these techniques against any system without explicit written permission.
