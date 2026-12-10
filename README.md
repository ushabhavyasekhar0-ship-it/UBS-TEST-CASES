 UBS-TEST-CASES
 Unified Billing System (UBS) – UI Test Cases: User & Access Management

![Test Cases](https://img.shields.io/badge/Test%20Cases-1000-blue)
![Execution Set](https://img.shields.io/badge/Execution%20Set-500-green)
![Status](https://img.shields.io/badge/Status-Not%20Executed-lightgrey)
![Sprint](https://img.shields.io/badge/Sprint-1-orange)

A manual UI test suite of **1,000 test cases** for the **User and Access Management** module of the **Unified Billing System (UBS)**, prepared for **Sprint 1**.

---

 📌 Table of Contents

- [Overview](#-overview)
- [Repository Structure](#-repository-structure)
- [Scope](#-scope)
- [Workbook Sheets](#-workbook-sheets)
- [Test Case Format](#-test-case-format)
- [Test Case Statistics](#-test-case-statistics)
- [How to Execute](#-how-to-execute)
- [Execution Guidelines](#-execution-guidelines)
- [Contributing](#-contributing)
- [Author](#-author)

---

 📖 Overview

This repository contains the Sprint 1 UI test case document for UBS. It covers creating user accounts and assigning roles and permissions, and includes positive, negative, boundary, security and functional scenarios.

- **Total test cases:** 1,000 (`UI_UAM_001` – `UI_UAM_1000`)
- **Original reference set:** 500 cases (`UI_UAM_001` – `UI_UAM_500`)
- **Selected execution set:** 500 practical cases (`UI_UAM_501` – `UI_UAM_1000`)
- **Current status:** all cases are *Not Executed* (pending execution)

---

 📂 Repository Structure

```
.
├── UBS_SPRINT_1__1000__TEST_CASES.xlsx   # Main test case workbook
└── README.md                             # Project documentation
```

---

 🎯 Scope

| Module | Test Cases |
|---|---|
| User and Access Management – Create User Accounts | 701 |
| User and Access Management – Assign Roles and Permissions | 299 |

Areas covered**

- **Create User Accounts:** navigation, form layout, mandatory/optional fields, field validation and boundaries, dropdowns, save/cancel, user list, search, filter, sort, user details, edit user.
- **Assign Roles & Permissions:** role listing, role assignment, permission configuration, access enforcement, audit trail, concurrency, privilege escalation, session handling.
- **Non-functional UI checks:** keyboard accessibility, responsive layout, internationalization, input security.

---

 📑 Workbook Sheets

| Sheet | Description |
|---|---|
| **UI Positive Test Cases** | Master sheet with all 1,000 test cases |
| **Summary** | Metrics, counts by type and module, execution guidance |
| **Selected 500 to Execute** | The 500 test cases (`UI_UAM_501`–`UI_UAM_1000`) chosen for execution |

---

 🧾 Test Case Format

Each test case has the following columns:

| Column | Description |
|---|---|
| Test Case ID | Unique ID, e.g. `UI_UAM_001` |
| Module | Module under test |
| Functional Area | Feature group the case belongs to |
| Functionalities | Specific functionality being verified |
| Test Scenario | Scenario name |
| Test Case Description | What is being verified |
| Preconditions | Setup required before execution |
| Test Steps | Numbered steps to perform |
| Test Data | Sample data / test account used |
| Expected Result | Expected behavior |
| Actual Result | Observed result (filled during execution) |
| Status | `Not Executed` / `Pass` / `Fail` |
| Priority | Critical / High / Medium / Low |
| Test Type | Positive / Negative / Functional / Security / Boundary |
| Remarks | Notes and execution guidance |

---

📊 Test Case Statistics

**By test type**

| Type | Count |
|---|---|
| Positive | 450 |
| Negative | 207 |
| Functional / other | 170 |
| Security | 142 |
| Boundary | 31 |
| **Total** | **1,000** |

**By priority**

| Priority | Count |
|---|---|
| Critical | 134 |
| High | 385 |
| Medium | 450 |
| Low | 31 |

---

 ▶️ How to Execute

1. Open `UBS_SPRINT_1__1000__TEST_CASES.xlsx`.
2. Go to the **Selected 500 to Execute** sheet.
3. Confirm the relevant menu, field, filter or role exists in your UBS build.
4. Follow the **Test Steps** using the given **Test Data**.
5. Compare the observed behavior with the **Expected Result**.
6. Record the observation in **Actual Result**.
7. Update **Status** to `Pass` or `Fail`.
8. Add defect IDs or notes in **Remarks** for any failure.

---

 ✅ Execution Guidelines

- Execute only the 500 cases in the **Selected 500 to Execute** sheet. The original 500 are kept as reference documentation.
- Keep **Actual Result** blank and **Status** as `Not Executed` until the case is actually run.
- Do not mark Pass/Fail without performing the steps in the UBS UI.
- Cases that depend on optional or conditional features (roles, permissions, audit, lifecycle, export, etc.) must be verified against the actual UBS build before execution.
- Log every failed case as a defect and link it in **Remarks**.

---

🤝 Contributing

1. Fork the repository.
2. Create a branch: `git checkout -b feature/update-test-cases`
3. Commit your changes: `git commit -m "Update test cases"`
4. Push the branch: `git push origin feature/update-test-cases`
5. Open a Pull Request.

Please keep new test case IDs unique and in the same sequence format (`UI_UAM_XXXX`).

---

👩‍💻 Author

**Usha Sri**
BCA (AI) Student, SEICOM Degree College, Tirupati

---

 ⚠️ **Note:** The test data used (names, emails, user IDs) is dummy data for testing purposes only.
