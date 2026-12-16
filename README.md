# 🏥 CliniCare Web Portal — Enterprise Clinical EHR & HIS Client

<div align="center">

[![Angular 22](https://img.shields.io/badge/Angular-22.1-DD0031?style=for-the-badge&logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Angular Signals](https://img.shields.io/badge/State-Angular%20Signals-E03C31?style=for-the-badge)](https://angular.dev/guide/signals)
[![Zoneless](https://img.shields.io/badge/Performance-Zoneless%20CD-43A047?style=for-the-badge)](https://angular.dev/guide/experimental/zoneless)
[![NgRx SignalStore](https://img.shields.io/badge/Store-NgRx%20SignalStore-BA68C8?style=for-the-badge&logo=ngrx&logoColor=white)](https://ngrx.io/guide/signals/signal-store)
[![Angular Material](https://img.shields.io/badge/UI-Angular%20Material%2022-3F51B5?style=for-the-badge&logo=materialdesign&logoColor=white)](https://material.angular.io/)
[![Vitest](https://img.shields.io/badge/Tests-Vitest%20(25%2F25%20Pass)-FCC72B?style=for-the-badge&logo=vitest&logoColor=black)](https://vitest.dev/)
[![Deep Dark Blue](https://img.shields.io/badge/Theme-Deep%20Dark%20Blue-0ea5e9?style=for-the-badge)](src/styles/_tokens.scss)
[![Responsive](https://img.shields.io/badge/Layout-Mobile%20%26%20Tablet%20Ready-0284c7?style=for-the-badge)](src/styles/_responsive.scss)
[![Live Website](https://img.shields.io/badge/Website-Vercel%20Live-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://clinic-management-lake-eight.vercel.app)
[![Live API](https://img.shields.io/badge/Backend%20API-Render%20Live-46E3B7?style=for-the-badge&logo=render&logoColor=black)](https://clinic-management-api-kitk.onrender.com)
[![WCAG 2.1 AA](https://img.shields.io/badge/Accessibility-WCAG%202.1%20AA-0288D1?style=for-the-badge)](https://www.w3.org/WAI/WCAG21/quickref/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

<p align="center">
  <b>Medical-Grade, High-Performance Single Page Application (SPA) for Healthcare Professionals &amp; Patients.</b>
  <br />
  Featuring <b>Zoneless Change Detection</b>, <b>Angular 22 Signals</b>, <b>NgRx SignalStore</b>, and <b>Light + Deep Dark Blue Themes</b>.
</p>

### 🌐 Live Production Links
| Service | Live URL | Description |
|---|---|---|
| **Website URL (Web Portal)** | **[https://clinic-management-lake-eight.vercel.app](https://clinic-management-lake-eight.vercel.app)** | Live Angular 22 clinical portal (Desktop, Tablet & Mobile) |
| **Backend API** | **[https://clinic-management-api-kitk.onrender.com](https://clinic-management-api-kitk.onrender.com)** | Live .NET 10 REST API & SignalR WebSocket Hub |
| **API Explorer (Swagger)** | **[https://clinic-management-api-kitk.onrender.com/swagger](https://clinic-management-api-kitk.onrender.com/swagger)** | Interactive OpenAPI endpoint documentation |
| **Backend & Docs Repo** | **[Merdikai/ClinicManagementSystem](https://github.com/Merdikai/ClinicManagementSystem)** | .NET 10 Web API, PostgreSQL & 9 Role Word Guides |

</div>

---

## 📋 Table of Contents
1. [Executive Overview](#-executive-overview)
2. [9-Role Word User Guides (.docx)](#-9-role-word-user-guides-docx)
3. [Dual Theme System (Light & Deep Dark Blue)](#-dual-theme-system-light--deep-dark-blue)
4. [Visual UI & 9-Role Cockpit Showcase](#-visual-ui--9-role-cockpit-showcase)
5. [The 4 Core Enterprise UI Design Patterns](#-the-4-core-enterprise-ui-design-patterns)
6. [Frontend Architecture & State Management](#-frontend-architecture--state-management)
7. [Component & Directory Structure](#-component--directory-structure)
8. [Getting Started & Local Development](#-getting-started--local-development)
9. [Automated Testing with Vitest](#-automated-testing-with-vitest)
10. [Companion Backend API](#-companion-backend-api)

---

## 🌟 Executive Overview

**CliniCare Web Portal** is the official frontend client for the CliniCare Clinic Management System. Built specifically for hospital staff, specialists, and patients, it delivers a clutter-free, responsive, high-contrast, and fast interface across desktop, tablet, and mobile phone form factors.

### Architecture Highlights
- **100% Standalone Angular 22:** Zero `NgModule` overhead; every component, directive, and pipe is standalone with direct dependency imports.
- **Zoneless Change Detection:** Employs `provideExperimentalZonelessChangeDetection()` for instantaneous UI rendering and minimal memory footprint.
- **Signal-Based Reactivity & NgRx SignalStore:** Declarative state management (`signal()`, `computed()`, `withState`, `withMethods`) across all 9 clinical portals.
- **Real-Time SignalR WebSockets:** Live streaming of triage status transitions, critical lab alerts, STAT radiology orders, and billing settlements.
- **Role-Gated RBAC UI:** Every view and sidebar link enforces strict role-based permissions with zero unauthorized API calls.

---

## 📘 9-Role Word User Guides (`.docx`)

Complete plain-English user manuals with verified screenshots and button-by-button explanations for every role are hosted in the companion documentation folder:

| # | Role | Demo Username | Key Capabilities Covered | Verified Screens | Word User Guide (`.docx`) |
|---|---|---|---|:---:|---|
| **1** | **Admin** | `admin` | Governance, Staff Provisioning, PBAC Matrix, HIPAA Audit, Reports, Dark/Mobile UI | 16 | [Admin_Role_Documentation.docx](https://github.com/Merdikai/ClinicManagementSystem/blob/main/project-documentation/admin/Admin_Role_Documentation.docx) |
| **2** | **Doctor** | `dr.smith` | Consultations Queue, SOAP Encounter Modal, InBasket, EMR, Lab/Rad Orders, Delegations | 12 | [Doctor_Role_Documentation.docx](https://github.com/Merdikai/ClinicManagementSystem/blob/main/project-documentation/doctor/Doctor_Role_Documentation.docx) |
| **3** | **Nurse** | `nurse.joy` | Triage & Vitals Modal, Nursing Procedures, SBAR Shift Handover, Lab/Rad Tracking | 12 | [Nurse_Role_Documentation.docx](https://github.com/Merdikai/ClinicManagementSystem/blob/main/project-documentation/nurse/Nurse_Role_Documentation.docx) |
| **4** | **Receptionist** | `receptionist.clara` | Arrivals & Check-In, Appointment Booking, Patient Intake, Cashier & Shift Reconciliation | 9 | [Receptionist_Role_Documentation.docx](https://github.com/Merdikai/ClinicManagementSystem/blob/main/project-documentation/receptionist/Receptionist_Role_Documentation.docx) |
| **5** | **Pharmacist** | `pharmacist.sam` | Dispense Queue, Counter POS, Drug Formulary, Register Medicine, Requisitions, Controlled Audit | 9 | [Pharmacist_Role_Documentation.docx](https://github.com/Merdikai/ClinicManagementSystem/blob/main/project-documentation/pharmacist/Pharmacist_Role_Documentation.docx) |
| **6** | **Accountant** | `accountant.dave` | Invoices, Claims, Adjustments, Expenses, Petty Cash, Payroll, EOD Reconciliation, Reports | 12 | [Accountant_Role_Documentation.docx](https://github.com/Merdikai/ClinicManagementSystem/blob/main/project-documentation/accountant/Accountant_Role_Documentation.docx) |
| **7** | **Lab Technician** | `lab.tech` | All 7 LIMS Tabs (Worklist, Accession, Execution, Reagents, Requisitions, QC, Catalog) | 12 | [LabTechnician_Role_Documentation.docx](https://github.com/Merdikai/ClinicManagementSystem/blob/main/project-documentation/lab_technician/LabTechnician_Role_Documentation.docx) |
| **8** | **Radiologist** | `radiologist.ray` | All 6 RIS Tabs (Overview, Worklist, Image Viewer, Reports, Safety, Suites) + InBasket | 11 | [Radiologist_Role_Documentation.docx](https://github.com/Merdikai/ClinicManagementSystem/blob/main/project-documentation/radiologist/Radiologist_Role_Documentation.docx) |
| **9** | **Patient** | `patient.alice` | Patient Home, My Appointments, Self-Booking, Medical Record, Prescriptions, Invoices | 6 | [Patient_Role_Documentation.docx](https://github.com/Merdikai/ClinicManagementSystem/blob/main/project-documentation/patient/Patient_Role_Documentation.docx) |

---

## 🎨 Dual Theme System (Light & Deep Dark Blue)

CliniCare features full theme switching between a medical-grade **Clean Light Theme** and a sleek **Deep Dark Blue (Midnight Slate)** theme:

- **Canvas Base:** `#0a0f1d` (Rich Midnight)
- **Layer 1 Surface (Sidebars, Toolbars):** `#0f172a` (Slate Dark Blue)
- **Layer 2 Container (Cards, Tables, Modals):** `#17233f` (Deep Midnight Container)
- **High-Contrast Accents:** `#38bdf8` (Medical Sky Blue)
- **Crisp Borders:** `#1e3a5f` (Subtle Blue-Tinted Borders)

---

## 🖥️ Visual UI & 9-Role Cockpit Showcase

All screenshots below are freshly captured from the live application and verified with **zero console or API errors**:

### 1. Hospital Administration & Governance (`Admin`)
> Multi-role shift rostering, PBAC permission matrix, staff provisioning, HIPAA audit trail, Light & Deep Dark Blue themes, and responsive mobile layout.

<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/admin/screenshots/04_admin_dashboard_light.png" alt="Admin Dashboard Light" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/admin/screenshots/05_admin_dashboard_dark.png" alt="Admin Dashboard Dark Blue" width="49%" />
</div>
<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/admin/screenshots/11_admin_pbac_matrix.png" alt="Admin PBAC Permission Matrix" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/admin/screenshots/12_admin_hipaa_audit.png" alt="Admin HIPAA Audit Trail" width="49%" />
</div>

---

### 2. Medical Doctor & Clinical Cockpit (`Doctor`)
> Real-time consultation queue, structured SOAP Clinical Encounter modal (vitals, ICD-10 diagnosis, e-prescriptions, lab & imaging orders), and Physician InBasket.

<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/doctor/screenshots/01_doctor_dashboard.png" alt="Doctor Dashboard" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/doctor/screenshots/03_doctor_soap_encounter_modal.png" alt="Doctor SOAP Clinical Encounter Modal" width="49%" />
</div>
<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/doctor/screenshots/04_doctor_inbasket.png" alt="Doctor InBasket" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/doctor/screenshots/07_doctor_patient_emr_detail.png" alt="Patient EMR Chart" width="49%" />
</div>

---

### 3. Clinical Nurse Triage Desk (`Nurse`)
> Emergency triage vitals capture (BP, HR, SpO2, Temp), nursing procedure execution, and structured SBAR shift handover.

<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/nurse/screenshots/01_nurse_dashboard.png" alt="Nurse Dashboard" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/nurse/screenshots/02_nurse_triage_vitals_modal.png" alt="Nurse Triage & Vitals Modal" width="49%" />
</div>
<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/nurse/screenshots/07_nurse_procedures.png" alt="Nursing Procedures" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/nurse/screenshots/08_nurse_shift_handover.png" alt="Nurse SBAR Shift Handover" width="49%" />
</div>

---

### 4. Front-Desk Receptionist (`Receptionist`)
> Patient intake registration, appointment booking wizard, check-in queue management, and front-desk billing & shift reconciliation.

<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/receptionist/screenshots/01_receptionist_dashboard.png" alt="Receptionist Dashboard" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/receptionist/screenshots/02_receptionist_appointments.png" alt="Receptionist Appointments & Check-In" width="49%" />
</div>
<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/receptionist/screenshots/03_receptionist_book_appointment.png" alt="Book Appointment Wizard" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/receptionist/screenshots/08_receptionist_billing_reconciliation.png" alt="Receptionist Shift Reconciliation" width="49%" />
</div>

---

### 5. Dispensary Pharmacist (`Pharmacist`)
> Live prescription dispense queue, Counter Point-of-Sale (POS), Drug Formulary management, medicine registration, and Controlled Substances Safe Audit.

<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/pharmacist/screenshots/02_pharmacist_dispense_queue.png" alt="Pharmacist Dispense Queue" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/pharmacist/screenshots/03_pharmacist_counter_pos.png" alt="Pharmacy Counter POS" width="49%" />
</div>
<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/pharmacist/screenshots/04_pharmacist_formulary.png" alt="Drug Formulary" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/pharmacist/screenshots/07_pharmacist_controlled_audit.png" alt="Controlled Substances Safe Audit" width="49%" />
</div>

---

### 6. Financial Accountant (`Accountant`)
> Complete financial control center: Invoices, Insurance Claims, Adjustments, Expenses, Petty Cash, Staff Payroll, End-of-Day Reconciliation, and Financial Reports.

<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/accountant/screenshots/01_accountant_dashboard.png" alt="Accountant Dashboard" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/accountant/screenshots/02_accountant_billing_invoices.png" alt="Accountant Invoices Ledger" width="49%" />
</div>
<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/accountant/screenshots/04_accountant_billing_claims.png" alt="Insurance Claims Clearinghouse" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/accountant/screenshots/10_accountant_reports.png" alt="Financial & Revenue Reports" width="49%" />
</div>

---

### 7. Laboratory Technician (`LabTechnician`)
> Full 7-tab LIMS workflow: Orders Worklist, Sample Accessioning, Result Execution, Reagents Inventory, Stock Requisitions, Equipment QC, and Test Catalog.

<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/lab_technician/screenshots/01_lab_dashboard.png" alt="Lab Dashboard" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/lab_technician/screenshots/02_lab_worklist_tab.png" alt="Lab Worklist Tab" width="49%" />
</div>
<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/lab_technician/screenshots/04_lab_accession_tab.png" alt="Lab Sample Accessioning" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/lab_technician/screenshots/05_lab_execution_tab.png" alt="Lab Result Execution" width="49%" />
</div>

---

### 8. Diagnostic Radiologist (`Radiologist`)
> Full 6-tab RIS & Web-PACS workflow: Overview, Modality Worklist, Diagnostic Image Viewer, Structured Reporting, Radiation Safety, and Imaging Suites.

<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/radiologist/screenshots/01_radiologist_dashboard.png" alt="Radiology Dashboard" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/radiologist/screenshots/06_radiologist_viewer_tab.png" alt="Radiology Image Viewer" width="49%" />
</div>
<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/radiologist/screenshots/07_radiologist_reports_tab.png" alt="Radiology Diagnostic Reports" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/radiologist/screenshots/08_radiologist_safety_tab.png" alt="Radiation Safety & Compliance" width="49%" />
</div>

---

### 9. Patient Health Portal (`Patient`)
> Self-service patient portal for booking appointments, viewing released lab and radiology results, checking active prescriptions, and reviewing clinic invoices.

<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/patient/screenshots/01_patient_portal_home.png" alt="Patient Portal Home" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/patient/screenshots/04_patient_medical_file.png" alt="Patient Medical Record" width="49%" />
</div>
<div align="center">
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/patient/screenshots/05_patient_prescriptions.png" alt="Patient Prescriptions" width="49%" />
  <img src="https://raw.githubusercontent.com/Merdikai/ClinicManagementSystem/main/project-documentation/patient/screenshots/06_patient_invoices.png" alt="Patient Invoices" width="49%" />
</div>

---

## 📐 The 4 Core Enterprise UI Design Patterns

1. **Skeleton Loaders (`<app-skeleton>`):** Content-shaped shimmering placeholders (`text`, `row`, `card`, `avatar`, `table`) instead of jarring spinners.
2. **Semantic Color System:** Color communicates clinical/financial state (`#2e7d32` Success, `#ed6c02` Warning, `#c62828` Critical, `#0288d1` Info), never mere decoration.
3. **Clutter-Free Ergonomic Workflows:** Consistent `<app-page-header>`, clean sidebar with role-gated links, and zero decorative hero clutter.
4. **WCAG 2.1 AA Accessibility & Mobile/Tablet Responsiveness:** Mobile slide-over drawer (`<= 960px`), [`_responsive.scss`](src/styles/_responsive.scss), `44×44px` touch targets, full keyboard navigation, visible focus rings, and `aria-live="polite"` notifications.

---

## 🏛️ Frontend Architecture & State Management

```mermaid
flowchart TD
    subgraph UI["Component Layer (Standalone)"]
        Dashboard["Role-Specific Dashboards"]
        ClinicalComponents["EMR, Triage, PIS, LIMS, RIS Views"]
        SharedPrimitives["app-skeleton, app-status-chip, app-page-header"]
    end

    subgraph State["Reactive State Layer (NgRx SignalStore)"]
        AuthStore["AuthStore (User, Role, Token)"]
        ClinicStore["ClinicStore (Metrics, Queues, Appointments)"]
        LabStore["LabStore (Specimens, Analyzers)"]
        ThemeStore["ThemeService (Light / Deep Dark Blue)"]
    end

    subgraph Services["Core Infrastructure Services"]
        HttpService["ApiClient (JWT Bearer Interceptor)"]
        SignalrService["SignalrService (WSS Real-Time Streams)"]
        NotificationService["NotificationService (MatSnackBar)"]
    end

    subgraph Backend["CliniCare Backend API"]
        API["ASP.NET Core 10 Web API"]
        Hubs["SignalR Hubs (/hubs)"]
    end

    UI --> State
    State --> Services
    Services <-->|REST HTTPS| API
    Services <-->|WebSockets| Hubs
```

---

## 📂 Component & Directory Structure

```
clinic-client/
├── src/
│   ├── app/
│   │   ├── features/                # 9 Clinical & Operational feature modules
│   │   │   ├── appointment-booking/ # Booking wizard & slot picker
│   │   │   ├── appointment-list/    # Check-in & schedule queue
│   │   │   ├── billing/             # Invoices, claims, adjustments, payroll, EOD
│   │   │   ├── dashboard/           # 9 Role-specific dashboards
│   │   │   ├── doctor-portal/       # Consultations, SOAP modal, InBasket, My Patients
│   │   │   ├── laboratory/          # 7-tab LIMS suite
│   │   │   ├── nursing-procedures/  # Nurse triage & procedures
│   │   │   ├── patient-detail/      # Complete patient EMR chart
│   │   │   ├── patient-portal/      # Patient self-service views
│   │   │   ├── pharmacy/            # Dispense queue, POS, formulary, audit
│   │   │   ├── radiology/           # 6-tab RIS & DICOM viewer
│   │   │   └── user-management/     # Staff directory, PBAC, HIPAA audit, roster
│   │   ├── services/                # HTTP API services, Auth, SignalR, LiveSync
│   │   ├── shared/                  # Reusable UI primitives (skeleton, status-chip, page-header)
│   │   └── shell/                   # Application shell (Sidebar, Topbar, Theme Toggle)
│   ├── environments/                # Development & production API URLs
│   └── styles/                      # _tokens.scss, _material-theme.scss, _responsive.scss
├── vercel.json                      # Vercel SPA rewrite configuration
├── vitest.config.ts                 # Vitest runner configuration
└── package.json                     # Dependencies & scripts
```

---

## 🚀 Getting Started & Local Development

### Prerequisites
- [Node.js](https://nodejs.org/) (v22.x LTS or higher)
- [npm](https://www.npmjs.com/) (v10.x or higher)
- Running instance of the [CliniCare Backend API](https://github.com/Merdikai/ClinicManagementSystem) on `http://localhost:5041`

```bash
git clone https://github.com/Merdikai/Clinic-client.git
cd Clinic-client
npm install
npm start
```
The application launches locally at `http://localhost:4200/`.

---

## 🧪 Automated Testing with Vitest

```
Test Files: 17 passed (17)
Tests:      25 passed (25)
```

```bash
# Run unit tests
npm test

# Build production bundle
npm run build
```

---

## 🔗 Live Links & Companion Backend API
- **Website URL (Frontend):** [https://clinic-management-lake-eight.vercel.app](https://clinic-management-lake-eight.vercel.app)
- **Backend API:** [https://clinic-management-api-kitk.onrender.com](https://clinic-management-api-kitk.onrender.com)
- **Backend Repository:** [Merdikai/ClinicManagementSystem](https://github.com/Merdikai/ClinicManagementSystem)

<div align="center">
  <sub>Engineered for clinical precision, performance, and healthcare excellence.</sub>
</div>
