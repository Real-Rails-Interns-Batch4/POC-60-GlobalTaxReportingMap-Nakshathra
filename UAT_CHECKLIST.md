# Gate 2 — Functional User Acceptance Test (UAT Checklist)

**Project**: POC-60 — Global Tax Reporting Map  
**Core Rail**: Governance & Trust  
**Audit Outcome**: ✅ **UAT PASS**

---

## 🧪 Functional Test Coverage Checklist

| Test Domain | Case Description | Status | Verification Method |
| :--- | :--- | :---: | :--- |
| **Filters** | Filter by CRS status (All, Active, FATCA, Committed) | ✅ PASS | Verified status chips update map markers & table rows instantly |
| **Search** | Instant jurisdiction search by name or code | ✅ PASS | Tested search input filtering matching countries |
| **Tooltips & Popups** | Leaflet marker popups display metadata | ✅ PASS | Clicking markers opens custom styled popup drawers |
| **Timeline Navigation** | Adoption wave chart & milestone cards | ✅ PASS | Visualized 2017–2026+ waves and Recharts bar chart |
| **Modal Drawers** | Jurisdiction detail modal popup | ✅ PASS | Tested "Inspect" button opening detail drawer modal |
| **Persona Switching** | Toggle between Viewer, Builder, and Allocator | ✅ PASS | Verified top navbar persona buttons update copy dynamically |
| **Responsiveness** | Mobile, tablet, and desktop layout adaptation | ✅ PASS | Verified flex wrap and responsive grid classes |
| **Data Correctness** | OECD CRS & World Bank reference data integrity | ✅ PASS | Validated lat/lng coordinates and status parameters |

---

## 🚀 Final Submission Package Check

- [x] Complete Production Source Code (`src/`)
- [x] `README.md` (Project overview, architecture, setup)
- [x] `VAR_REPORT.md` (Visualization Audit Review - VAR PASS)
- [x] `UAT_CHECKLIST.md` (Functional UAT Checklist - UAT PASS)
- [x] Pre-commit checkpoint command verified
