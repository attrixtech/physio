# thrumble.physio — Complete Feature Guide

**Product:** `thrumble.physio` (Physiotherapy & Rehabilitation Center Management Software)  
**Vendor / Brand:** **Thrumble** (Developed by Attrix Technologies &bull; Marketing by Infusionn Pvt. Ltd.)  
**Category:** Healthcare Clinic Management, Electronic Medical Records (EMR), Domiciliary Home Care & Billing

---

## 1. Executive Overview

`thrumble.physio` is a clinical and financial management web application purpose-built for physiotherapy clinics, orthopedic and neurological rehabilitation centers, and mobile domiciliary (home-visit) physiotherapy practices in India.

### Target Business Profile (India)
- **Standalone & Multi-Therapist Physiotherapy Clinics** managing daily OPD queues, token numbers, and modality-based sessions.
- **Orthopedic, Sports & Neuro Rehabilitation Centers** tracking session-by-session recovery velocity via VAS pain scores and multi-session prepaid packages.
- **Domiciliary / Home-Care Physiotherapy Providers** dispatching therapists to patient residences with distance-based conveyance allowances, travel time buffers, and landmark-based addresses.

### Core Value Proposition
- **Dual Billing Engine:** Seamlessly handles both **Pay-Per-Session (Pay-As-You-Go)** itemized billing (Consultation/Therapy + Home Travel + Consumables) and **Prepaid Multi-Session Packages** with a visual attendance punch card and atomic session quota deduction.
- **Domiciliary Home Visit Logistics:** Captures patient residential addresses, nearby landmarks, one-way distance (`km`), auto-calculated conveyance charges (`₹`), and schedule travel buffers (`minutes`).
- **Role-Isolated Staff Workspaces:** Dedicated dashboards, sidebars, and route guards ensure physiotherapists focus strictly on clinical EMR and outcomes—without seeing clinic revenue registers—while front-desk staff and clinic directors manage scheduling, package sales, and collections.

### Codebase Metrics Summary

| Metric | Count / Details |
| :--- | :--- |
| **Active Functional Modules** | 7 implemented controller/UI modules (plus 1 clinical & equipment schema layer) |
| **Eloquent Models** | 15 domain models (`User`, `TherapistProfile`, `Patient`, `Appointment`, `Assessment`, `TreatmentPlan`, `TreatmentSession`, `Service`, `Package`, `PatientPackage`, `Invoice`, `Payment`, `Exercise`, `PrescribedExercise`, `Equipment`) |
| **Database Migrations** | 18 migration files (15 domain tables + `users` extension + cache/jobs/sessions) |
| **Web Routes** | 25 routes defined in `routes/web.php` (24 active endpoints + 1 unimplemented `patients.destroy` resource route) + `/up` health check |
| **User Roles** | 3 active UI roles (`admin`, `therapist`, `receptionist`); 2 additional schema-level roles (`accountant`, `patient`) |
| **Application Stack** | Laravel `^13.17`, PHP `^8.3`, Blade, Tailwind CSS (CDN + Vite `@tailwindcss/vite`), SQLite / MySQL |
| **UI Aesthetic** | Sage Green (`#4D6D4A` / `#3C5539`) & Warm Ivory (`#FAF7F2` / `#FDFCF9`) healthcare theme with `Plus Jakarta Sans` |

---

## 2. Technology Stack & Architecture

Verified directly from [composer.json](file:///home/hexpit/thrumble/physio/composer.json), [package.json](file:///home/hexpit/thrumble/physio/package.json), [bootstrap/app.php](file:///home/hexpit/thrumble/physio/bootstrap/app.php), and [resources/views/layouts/app.blade.php](file:///home/hexpit/thrumble/physio/resources/views/layouts/app.blade.php):

- **Backend Framework:** Laravel `^13.17` on PHP `^8.3` (uses Laravel's streamlined `Application::configure()` bootstrap in `bootstrap/app.php`).
- **Frontend & Styling:**
  - Server-rendered **Blade Templates** (`resources/views/`) with vanilla JavaScript for interactive calculators, demo quick-fill, and conditional form toggling.
  - **Tailwind CSS** loaded via CDN (`https://cdn.tailwindcss.com`) with custom `brand` (Sage Green) and `ivory` color palettes in `layouts/app.blade.php` and `auth/login.blade.php`, plus Google Fonts (`Plus Jakarta Sans`).
  - **Asset Bundler (configured):** Vite `^8.0.0`, `laravel-vite-plugin` `^3.1`, `@tailwindcss/vite` `^4.0.0`, and `tailwindcss` `^4.0.0` in `package.json` and `vite.config.js` (used by `welcome.blade.php`; main app views use the Tailwind CDN).
- **Authentication & RBAC:**
  - Native Laravel session-based authentication (`Auth::attempt`, `session()->regenerate()`, remember-me support, `Hash::make` with `BCRYPT_ROUNDS=12`).
  - Custom [RoleMiddleware](file:///home/hexpit/thrumble/physio/app/Http/Middleware/RoleMiddleware.php) registered under the `'role'` alias in `bootstrap/app.php` (no external Spatie package is installed).
- **Database, Cache & Queues:**
  - `.env.example` defaults to `DB_CONNECTION=sqlite` with `SESSION_DRIVER=database`, `QUEUE_CONNECTION=database`, `CACHE_STORE=database`, while `config/database.php` supports `sqlite`, `mysql`, `mariadb`, `pgsql`, and `sqlsrv` (UI header and `README.md` reference a `physio` MySQL database for XAMPP/production use).
- **PDF / Print / Exports:**
  - No server-side PDF library (e.g., DomPDF) or Excel/CSV export library is installed in `composer.json`. Invoices use a print-optimized Blade layout (`print:hidden`, `print:border-none`) triggered via browser `window.print()` ("Print Invoice (PDF)").
- **Development & Testing Tooling:**
  - PHPUnit `^12.5.12` (configured with SQLite `:memory:` in `phpunit.xml`), `laravel/pint` `^1.27`, `laravel/pail` `^1.2.5`, `laravel/tinker` `^3.0`, `laravel/boost` `^2.10`, `fakerphp/faker` `^1.23`, `mockery/mockery` `^1.6`.

---

## 3. User Roles & Access Control

### Authentication & Guard Configuration
- All application routes (except `/login` and `/up`) require the `auth` middleware (`web` session guard). Unauthenticated requests redirect to `route('login')`.
- The login page (`resources/views/auth/login.blade.php`) includes **1-Click Demo Account Quick Fill** buttons for `Admin`, `Doctor`, and `Front Desk` to simplify demos and evaluations.

### Roles Defined in Codebase
The `users` table (`2026_11_10_154226_add_role_and_phone_to_users_table.php`) defines `role` as an enum (`admin`, `therapist`, `receptionist`, `accountant`, `patient`, defaulting to `receptionist`) and `status` (`active`, `inactive`).

| Role | Seeded Persona | Route Middleware & Permissions | Dashboard & UI Visibility |
| :--- | :--- | :--- | :--- |
| **`admin`** (Clinic Director) | Dr. Sanjeev Roy (`admin@thrumble.physio`) | **Superuser bypass** in `RoleMiddleware`: automatically passes all `role:...` checks and accesses every route. | Full clinic overview: Visits, Total Patients, Revenue Collected (Per-Session vs. Packages), Pay-Per-Session Dues, All Appointments, Recent Sessions, Recent Invoices, Billing & Exercise menus. |
| **`therapist`** (Physiotherapist / Doctor) | Dr. Rajesh Sharma (`rajesh@thrumble.physio`), Dr. Ananya Sen (`ananya@thrumble.physio`) | Allowed on Dashboard, Patients EMR, Appointments, Treatment Sessions, Exercise Library, and `exercises.prescribe` (`role:admin,therapist`). **Blocked (HTTP 403)** on all `billing.*` routes (`role:admin,receptionist`). | Clinical Workspace: only *their own* today's visits (clinic vs. home), active treatment plans, completed sessions, and unique patients treated. Financial KPIs, recent invoices, and Billing sidebar links are completely hidden. |
| **`receptionist`** (Front Desk) | Kavita Das (`reception@thrumble.physio`) | Allowed on Dashboard, Patients EMR, Appointments, and all `billing.*` routes (`role:admin,receptionist`). **Blocked (HTTP 403)** on `exercises.prescribe` (`role:admin,therapist`). | Front Desk Dashboard: Today's Schedule (clinic vs. home), Total Patients & Duty Therapists, Today's Collections, Invoices Awaiting Payment & Total Due, Billing Desk Shortcuts, and Recent Invoices. Sidebar hides Treatment Sessions & Exercise Library links. |
| **`accountant`** / **`patient`** | *(Not seeded)* | Enum values exist in `users.role` migration; no dedicated middleware groups, controllers, or portals implemented. | Falls through to default/admin dashboard branch if logged in as `accountant`/`patient` (see Implementation Notes). |

### Model Authorization Helpers (`App\Models\User`)
The `User` model exposes semantic capability methods (`isAdmin()`, `isTherapist()`, `isReceptionist()`, `canAccessBilling()`, `canAccessClinicalSessions()`, `canPrescribeExercises()`), complementing the route-level `RoleMiddleware`.

---

## 4. Detailed Module-by-Module Feature Breakdown

### 4.1 Authentication & Staff Session Management
**Files:** [AuthController.php](file:///home/hexpit/thrumble/physio/app/Http/Controllers/AuthController.php), [login.blade.php](file:///home/hexpit/thrumble/physio/resources/views/auth/login.blade.php)
- **Login (`GET /login`, `POST /login`):** Validates `email` (`required|email`) and `password` (`required`), supports `remember` ("Remember this device"), regenerates session ID on success, and redirects to intended URL or `dashboard`.
- **Guest Redirect Guard:** Authenticated users visiting `/login` are automatically redirected to `dashboard`.
- **Logout (`POST /logout`):** Logs out user, invalidates session, regenerates CSRF token, and redirects to `/login` with confirmation flash message.
- **Demo Quick-Fill UI:** JavaScript `fillDemo(email, pass)` populates credentials for Admin, Doctor, and Front Desk demo users in one click.

---

### 4.2 Role-Tailored Clinical & Operational Dashboard
**Files:** [DashboardController.php](file:///home/hexpit/thrumble/physio/app/Http/Controllers/DashboardController.php), [dashboard.blade.php](file:///home/hexpit/thrumble/physio/resources/views/dashboard.blade.php)
- **Dynamic Role Switching:** Computes distinct KPI sets and recent activity feeds based on `$user->role` (`admin`, `therapist`, `receptionist`).
- **Smart Appointment Fallback:** Fetches today's appointments ordered by `start_time`; if today has no appointments, automatically falls back to the 5 most recent appointments (`orderByDesc('appointment_date')->take(5)`) so the schedule card remains informative.
- **Role-Specific Action Banners & Quick Widgets:**
  - `admin` / `receptionist`: Quick buttons for **Register Patient**, **Schedule Visit**, **Billing Register & Receipts**, and **Sell Treatment Package (10/20 Sessions)**.
  - `therapist`: Quick buttons for **Record Session**, **Browse Exercise Library**, and **Log Session & VAS Outcome**.
- **Treatment Session Feed:** Displays recent 6 sessions with color-coded VAS pain badges (`<=3` Sage Green, `<=6` Amber, `>=7` Rose), applied modalities list, and billing mode pill (`Bill Per Session` vs. `Package Deduction`).
- **Home Visit Portable Kits Widget:** Displays clinic vs. ready status of portable devices (`Portable IFT/TENS Unit`, `Ultrasound 1MHz Mobile`) on the dashboard sidebar (currently static status display; see Section 9).

---

### 4.3 Patient Directory & Electronic Medical Records (EMR)
**Files:** [PatientController.php](file:///home/hexpit/thrumble/physio/app/Http/Controllers/PatientController.php), [Patient.php](file:///home/hexpit/thrumble/physio/app/Models/Patient.php), `resources/views/patients/*`
- **Auto-Generated Unique Patient ID (`patient_uid`):** Automatically generates `PHY-YYYY-XXXX` (e.g., `PHY-2026-0001`) using the current year and sequential annual patient count + 1.
- **Patient Directory & Search (`GET /patients`):**
  - Searchable across `first_name`, `last_name`, `patient_uid`, and `phone` using `LIKE` matching.
  - Filterable by `status` (`active`, `discharged`, `inactive`).
  - Displays active package progress bar (`used_sessions / total_sessions` and remaining count) or `Pay Per Session` badge directly in the directory table. Paginated at 15 records per page with query-string preservation.
- **Comprehensive Onboarding & Profile Editing (`GET/POST /patients/create`, `GET/PUT /patients/{id}/edit`):**
  - **Demographics:** `first_name` (required), `last_name`, `gender` (`male`, `female`, `other`), `age` (0–120), `dob`, `blood_group`, `occupation`.
  - **Contact & Domiciliary Location:** `phone` (WhatsApp, required), `alternate_phone`, `email`, `address` (home service address), `landmark`, `city`, `emergency_contact_name`, `emergency_contact_phone` (plus `latitude` & `longitude` columns in DB schema).
  - **Clinical Background & Red Flags:** `medical_history`, `surgical_history` (highlighted in a Rose alert box on EMR view for implants/pacemakers/post-op warnings), `allergies`, `referral_source`.
  - **Lifecycle Status:** Defaults to `active` on creation; editable to `active`, `discharged`, or `inactive`.
- **Unified Patient EMR Profile (`GET /patients/{id}`):**
  - Displays full demographic & home-service location card with emergency contacts and surgical red-flag alerts.
  - **Current Therapy Package & Visual Attendance Punch Card:**
    - If an `active` `PatientPackage` exists, displays validity date, price paid, remaining sessions counter, completion percentage progress bar, and an interactive **Attendance Punch Grid** (`#1` through `#N`, e.g., 10 sessions) marking attended slots (`✓ Done` in green), the immediate next session (`★ Next` in pulsing amber), and remaining slots (`○ Left`).
    - Provides a **1-Click "Punch Attendance (Session #N)"** button linking straight to `sessions.create` pre-filled with `patient_id` and `billing_type=package_deduction`.
  - **Treatment Session Logs:** Chronological reverse-sorted timeline of sessions showing therapist, location badge, billing status, VAS score badge, modalities applied, exercises done, and clinical notes.
  - **Billing History Table:** Lists all patient invoices (`invoice_no`, date, billing model, total amount, payment status) with direct links to printable receipts.

---

### 4.4 Appointments, Walk-In Queue & Domiciliary Home Visits
**Files:** [AppointmentController.php](file:///home/hexpit/thrumble/physio/app/Http/Controllers/AppointmentController.php), [Appointment.php](file:///home/hexpit/thrumble/physio/app/Models/Appointment.php), [Service.php](file:///home/hexpit/thrumble/physio/app/Models/Service.php), `resources/views/appointments/*`
- **Auto-Generated Appointment Numbers:** Generates `APT-YYYYMMDD-NNN` based on the total appointment count for the selected `appointment_date` + 1.
- **Dual Service Location Booking (`GET/POST /appointments/create`):**
  - **In-Clinic (`clinic`):** Automatically assigns a sequential daily waiting-room **`token_number`** (`Waiting Token #N`).
  - **Domiciliary Home Visit (`home_visit`):**
    - Selecting a patient automatically populates `home_address` and `home_landmark` from the patient's EMR via JavaScript `data-*` attributes.
    - Captures `travel_distance_km` (one-way km), `travel_charge` (`₹`), and `travel_buffer_minutes` (default 30 mins).
    - **Built-in Conveyance Fee Calculator (JS):** Automatically computes `travel_charge` from `travel_distance_km` using the formula:
      $$\text{Travel Fee (₹)} = 150 + \max(0,\, \text{km} - 2) \times 25$$
      (₹150 base allowance up to 2 km, plus ₹25 per additional km; manually overridable before submission).
- **Schedule Filtering (`GET /appointments`):** Filter by `date`, `location` (`clinic` | `home_visit`), `therapist_id`, and `status` (controller supports `?status=` query parameter). Paginated 15 per page.
- **Appointment Status Lifecycle:**
  - Validated statuses: `scheduled` → `checked_in` → `in_progress` → `completed`, plus `cancelled` (with optional `cancellation_reason`) and `no_show`.
  - UI provides a 1-click **"Mark Checked-In"** (`PATCH /appointments/{id}/status`) button for `scheduled` appointments and a **"Record Session →"** action that passes `patient_id` and `appointment_id` to `sessions.create`.
  - Completing and saving a linked `TreatmentSession` automatically updates the linked `Appointment` status to `completed`.

---

### 4.5 Treatment Sessions, Modalities & VAS Pain Tracking
**Files:** [TreatmentSessionController.php](file:///home/hexpit/thrumble/physio/app/Http/Controllers/TreatmentSessionController.php), [TreatmentSession.php](file:///home/hexpit/thrumble/physio/app/Models/TreatmentSession.php), `resources/views/sessions/*`
- **Session Logging (`GET/POST /sessions/create`):**
  - Pre-fills context when launched from an appointment (`appointment_id`) or patient EMR (`patient_id`), automatically detecting whether the patient has an active prepaid package with remaining quota (`used_sessions < total_sessions`) and defaulting the billing mode accordingly.
  - Changing the patient dropdown reloads `sessions.create?patient_id=...` to dynamically load that patient's active packages.
  - Auto-increments `session_number` sequentially per patient.
- **VAS Pain Scale Tracker (0–10):**
  - Interactive range slider (`0` to `10`) with live JavaScript classification: `0` (*No Pain*), `1–3` (*Mild Pain*), `4–6` (*Moderate Pain*), `7–8` (*Severe Pain*), `9–10` (*Extreme Pain*).
- **Standardized Modality Multi-Select Checklist (12 Modalities):**
  - Stored as a JSON array (`modalities_used`): `IFT (Interferential Therapy)`, `Ultrasound Therapy`, `TENS Therapy`, `Dry Needling`, `Manual Therapy / Mobilization`, `Cervical / Lumbar Traction`, `Cryotherapy / Ice Pack`, `Thermotherapy (Hot Pack)`, `Kinesiology Taping`, `Cupping Therapy`, `Therapeutic Exercise`, `Gait Training`.
- **Clinical Documentation:** Records `exercises_done`, `therapist_notes` (progression), `service_location` (`clinic` | `home_visit`), `session_date`, and `patient_feedback` (supported in validation & DB).
- **Atomic Dual-Mode Billing Execution (`DB::transaction`):**
  - **Option 1 — `package_deduction`:** Locks the selected `PatientPackage` row (`lockForUpdate()`), increments `used_sessions` by 1, marks the package `exhausted` automatically if `used_sessions >= total_sessions`, and sets session `payment_status = 'package_covered'`.
  - **Option 2 — `per_session`:**
    - Calculates total: `session_fee` (default `₹600.00`) + `travel_charge` (auto-defaults to `₹250.00` for `home_visit` or `₹0.00` for `clinic`, pre-filled from appointment if linked) + `consumables_amount` (e.g., K-Tape, dry needles, default `₹0.00`).
    - Auto-generates an itemized `Invoice` (`INV-YYYYMMDD-NNN`, `billing_model = 'bill_per_session'`).
    - If **"Collect & Settle Payment Now"** (`collect_payment_now`) is checked, sets invoice & session to `paid` and creates a `Payment` receipt (`PAY-YYYYMMDD-NNN`) for the chosen `payment_method` (`upi`, `cash`, `card`, `bank_transfer`); otherwise sets both to `unpaid` with `balance_amount = total`.
- **Session Detail View (`GET /sessions/{id}`):** Displays full session metadata, VAS badge, applied modality chips, exercises executed, clinical notes, billing mode, and direct link to the generated invoice.

---

### 4.6 Dual Billing, Prepaid Packages & Payment Collection
**Files:** [BillingController.php](file:///home/hexpit/thrumble/physio/app/Http/Controllers/BillingController.php), [Invoice.php](file:///home/hexpit/thrumble/physio/app/Models/Invoice.php), [Payment.php](file:///home/hexpit/thrumble/physio/app/Models/Payment.php), [Package.php](file:///home/hexpit/thrumble/physio/app/Models/Package.php), [PatientPackage.php](file:///home/hexpit/thrumble/physio/app/Models/PatientPackage.php), `resources/views/billing/*`
- **Billing Register (`GET /billing`):**
  - Restricted via `role:admin,receptionist` middleware.
  - Filter tabs: `All Invoices`, `Per-Session Invoices` (`model=bill_per_session`), `Package Invoices` (`model=package_upfront`), and `Show Unpaid Invoices Only` (`status=unpaid`).
  - Displays itemized breakdown (`service_amount`, `travel_charge`, `consumables_amount`), total billed, outstanding due (`balance_amount`), and status badges (`paid`, `partial`, `unpaid`). Paginated 15 per page.
- **Sell Multi-Session Therapy Package (`GET /billing/packages/create`, `POST /billing/packages`):**
  - Allows selecting an active patient and active `Package` (e.g., *10-Session Orthopedic Rehabilitation Package* @ ₹5,200 / 45 days validity, or *10-Session Geriatric Home Care Package* @ ₹10,000 / 60 days validity).
  - Supports `discount_amount` with live JS calculation (`net = max(0, package_price - discount)`).
  - Inside `DB::transaction`, creates:
    1. Active `PatientPackage` (`used_sessions = 0`, `expiry_date = today + validity_days`, `price_paid = net`).
    2. Paid `Invoice` (`INV-YYYYMMDD-NNN`, `billing_model = 'package_upfront'`).
    3. Upfront `Payment` receipt (`PAY-YYYYMMDD-NNN`) with `payment_method` (`upi`, `cash`, `card`, `bank_transfer`) and optional `transaction_reference`.
- **Invoice & Official Receipt + Balance Settlement (`GET /billing/invoices/{id}`, `POST /billing/invoices/{id}/pay`):**
  - Displays printable official receipt with `thrumble.physio` header, patient UID/contact/address, itemized service/travel/consumables lines, subtotal, discount, total, paid to date, outstanding balance, and full settlement transaction log.
  - When `balance_amount > 0`, displays an inline **Settle Outstanding Due** form accepting full or partial payments (`min:1|max:balance_amount`), recording a `Payment` receipt, recalculating `paid_amount` and `balance_amount`, transitioning invoice status to `partial` or `paid`, and automatically syncing the linked `TreatmentSession`'s `payment_status` to `paid` once fully settled.

---

### 4.7 Exercise Prescription Library & Digital Home Care
**Files:** [ExerciseController.php](file:///home/hexpit/thrumble/physio/app/Http/Controllers/ExerciseController.php), [Exercise.php](file:///home/hexpit/thrumble/physio/app/Models/Exercise.php), [PrescribedExercise.php](file:///home/hexpit/thrumble/physio/app/Models/PrescribedExercise.php), `resources/views/exercises/index.blade.php`
- **Searchable Exercise Bank (`GET /exercises`):**
  - Filters active exercises by `target` body region (`Cervical`, `Lumbar`, `Knee`, `Shoulder` via `LIKE`) and `category` (`strengthening`, `mobility`, `postural`, `stretching`; schema also supports `balance` and `aerobic`). Paginated 12 per page.
  - Displays `difficulty_level` (`beginner`, `intermediate`, `advanced`), step-by-step `instructions`, and highlighted Amber `precautions` box.
- **Inline Home-Care Prescription Builder (`POST /exercises/prescribe`):**
  - Restricted via `role:admin,therapist` middleware.
  - Assigns any exercise directly to an active patient under a selected therapist with configurable `sets` (1–10), `repetitions` (1–50), `hold_seconds` (0–120), `frequency_times_daily` (1–6), and optional `notes`, creating a `PrescribedExercise` record and redirecting to the patient's EMR.

---

### 4.8 Clinical Assessments, Treatment Plans, Service Catalog & Equipment (Schema & Seed Layer)
The database schema, Eloquent models, and `DatabaseSeeder` also define foundational structures for extended clinic operations:
- **Initial Clinical Assessments (`Assessment` / `assessments`):** Stores `chief_complaint`, `pain_scale_vas` (0–10), `pain_body_areas` (JSON), `onset_date`, `history_of_present_illness`, `posture_gait_assessment`, `range_of_motion_notes`, `muscle_power_mmt_notes`, `special_tests_results`, `provisional_diagnosis`, `treatment_goals_short`, `treatment_goals_long`, and `recommended_sessions_count`.
- **Treatment Plans (`TreatmentPlan` / `treatment_plans`):** Tracks `diagnosis`, `prescribed_sessions`, `completed_sessions`, `frequency_per_week`, `start_date`, `expected_end_date`, and `status` (`active`, `completed`, `paused`, `cancelled`). Queried on the Therapist Dashboard (`my_active_plans`).
- **Services & Packages Masters (`Service`, `Package`):** Stores service codes, types (`clinic_session`, `home_visit_session`, `consultation`, `modality`), `duration_minutes`, `base_rate`, `home_visit_additional_fee`, `tax_percentage`, and package definitions (`clinic`, `home_visit`, `hybrid`).
- **Equipment & Portable Kit Register (`Equipment` / `equipment`):** Tracks `equipment_code`, `is_portable` flag, `current_location` (`clinic` | `assigned_to_home_visit`), `serial_number`, `purchase_date`, `last_serviced_date`, `next_service_due`, and `status` (`operational`, `under_maintenance`, `out_of_order`).

---

## 5. Dashboards, Analytics, Reports & Exports

### Real-Time Role KPIs
- **Admin Dashboard (`DashboardController@index`):**
  - `today_appointments` (split into `today_clinic_appointments` and `today_home_visits`)
  - `total_patients` & `active_therapists`
  - `completed_sessions_today` (computed in controller)
  - `total_revenue` (sum of `payments.amount`), broken down into `per_session_revenue` and `package_revenue`
  - `unpaid_sessions_count` (Pay-Per-Session dues alert linking to unpaid billing filter)
- **Receptionist Dashboard (`DashboardController@index`):**
  - `today_appointments` (clinic vs. home), `total_patients`, `active_therapists`
  - `today_collections` (sum of today's `payments.amount`)
  - `pending_invoices_count` & `unpaid_balance_total` (`₹` alert linking to unpaid invoices)
- **Therapist Dashboard (`DashboardController@index`):**
  - `my_today_appointments` (split into `my_clinic_visits` and `my_home_visits`)
  - `my_active_plans`, `my_completed_sessions`, `my_assigned_patients` (distinct patients treated)
- **Billing Desk KPIs (`BillingController@index`):**
  - `total_invoiced` (gross billed), `total_collected` (settled cash/UPI/card), `per_session_collected`, `packages_collected` (plus `outstanding_dues` and `unpaid_per_sessions_count` computed in controller).

### Printable Documents & Exports
- **Printable Tax Invoice & Cash Receipt (`billing/show.blade.php`):** Uses CSS print media classes (`print:hidden`, `print:border-none`, `print:shadow-none`, `print:p-0`) and browser `window.print()` to print or save as PDF.
- **CSV / Excel / Server-Side PDF Exports:** **Not implemented** in the current codebase (no `maatwebsite/excel`, `barryvdh/laravel-dompdf`, or export endpoints exist).

---

## 6. Indian Business & Compliance Features

Verified directly in controllers, migrations, seeders, and Blade views:
- **Indian Rupee (`₹`) Formatting:** All fees, travel allowances, consumables, package prices, invoice totals, and dashboard KPIs render with `₹` (`number_format(..., 2)`).
- **Indian Payment Methods & References:** Supports `UPI / GPay / PhonePe` (`upi`), `Cash` (`cash`), `Card POS` / `Debit / Credit Card` (`card`), and `Bank NEFT/RTGS` (`bank_transfer`) with `transaction_reference` tracking (e.g., `UPI/GPay/839401294`).
- **Indian Address & Contact Conventions:** Patient and home-visit forms capture `+91` phone numbers (labelled `Primary Phone (WhatsApp)`), residential flat/villa addresses, and **Nearby Landmarks** (essential for domiciliary therapist navigation in Indian cities). Demo data reflects Indian localities (Bellandur, Whitefield, Indiranagar in Bengaluru) and Indian therapist licensing (`DCPT-...`).
- **Tax Invoice Header & Tax Schema Placeholders:** Printable invoices carry the header *"Tax Invoice & Cash Receipt"*, and `services.tax_percentage` / `invoices.tax_amount` columns exist in the database (seeded at `0.00`).
- **What is NOT implemented:** Automated GST/CGST/SGST/IGST rate calculation, HSN/SAC codes, clinic GSTIN/PAN fields, Aadhaar/ABHA IDs, dynamic UPI QR code image generation, and automated WhatsApp/SMS messaging hooks.

---

## 7. Data Model & Core Entities

All 15 domain models (`app/Models/`) and their core relationships:

| Model | Table | Key Columns & Relationships |
| :--- | :--- | :--- |
| **`User`** | `users` | `name`, `email`, `phone`, `role`, `status`; `hasOne(TherapistProfile)`, `hasMany(Appointment)`, `hasMany(TreatmentSession)` |
| **`TherapistProfile`** | `therapist_profiles` | `qualification`, `specialization`, `license_number`, `experience_years`, `slot_duration_minutes`, `consultation_fee`, `home_visit_fee`, `is_available_for_home_visits`; `belongsTo(User)` |
| **`Patient`** | `patients` | `patient_uid` (`PHY-YYYY-XXXX`), demographics, `phone`, `address`, `landmark`, `latitude`/`longitude`, `medical_history`, `surgical_history`, `allergies`, `status`; `hasMany` appointments, assessments, treatmentPlans, treatmentSessions, prescribedExercises, patientPackages, invoices, payments |
| **`Service`** | `services` | `code`, `name`, `service_type`, `duration_minutes`, `base_rate`, `home_visit_additional_fee`, `tax_percentage`, `is_active`; `hasMany(Appointment)`, `hasMany(Package)` |
| **`Package`** | `packages` | `name`, `package_type` (`clinic`\|`home_visit`\|`hybrid`), `total_sessions`, `price`, `validity_days`, `is_active`; `belongsTo(Service)`, `hasMany(PatientPackage)` |
| **`PatientPackage`** | `patient_packages` | `total_sessions`, `used_sessions`, `purchase_date`, `expiry_date`, `price_paid`, `status` (`active`\|`exhausted`\|`expired`), accessor `remaining_sessions`; `belongsTo(Patient)`, `belongsTo(Package)`, `hasMany(TreatmentSession)` |
| **`Appointment`** | `appointments` | `appointment_no` (`APT-YYYYMMDD-NNN`), `service_location` (`clinic`\|`home_visit`), `home_address`, `home_landmark`, `travel_distance_km`, `travel_charge`, `travel_buffer_minutes`, `token_number`, `status`, `cancellation_reason`; `belongsTo(Patient, Therapist, Service)`, `hasOne(Assessment, TreatmentSession, Invoice)` |
| **`Assessment`** | `assessments` | `assessment_date`, `chief_complaint`, `pain_scale_vas`, `pain_body_areas` (JSON), `provisional_diagnosis`, `treatment_goals_short/long`, `recommended_sessions_count`; `belongsTo(Patient, Therapist, Appointment)`, `hasOne(TreatmentPlan)` |
| **`TreatmentPlan`** | `treatment_plans` | `diagnosis`, `prescribed_sessions`, `completed_sessions`, `frequency_per_week`, `start_date`, `expected_end_date`, `status`; `belongsTo(Patient, Therapist, Assessment)`, `hasMany(TreatmentSession)` |
| **`TreatmentSession`** | `treatment_sessions` | `session_number`, `session_date`, `service_location`, `modalities_used` (JSON), `exercises_done`, `therapist_notes`, `current_pain_vas` (0–10), `billing_type`, `payment_status`; `belongsTo(TreatmentPlan, Patient, Therapist, Appointment, PatientPackage, Invoice)` |
| **`Invoice`** | `invoices` | `invoice_no` (`INV-YYYYMMDD-NNN`), `billing_model` (`bill_per_session`\|`package_upfront`\|`consultation_only`\|`consumables`), `service_amount`, `travel_charge`, `consumables_amount`, `subtotal`, `discount_amount`, `tax_amount`, `total_amount`, `paid_amount`, `balance_amount`, `payment_status`, `invoice_date`, `due_date`; `belongsTo(Patient, Appointment, TreatmentSession, PatientPackage, Creator)`, `hasMany(Payment)` |
| **`Payment`** | `payments` | `payment_no` (`PAY-YYYYMMDD-NNN`), `amount`, `payment_method`, `transaction_reference`, `payment_date`, `received_by`; `belongsTo(Invoice, Patient, Receiver)` |
| **`Exercise`** | `exercises` | `name`, `target_body_part`, `category`, `difficulty_level`, `instructions`, `precautions`, `image_url`, `video_url`, `is_active`; `hasMany(PrescribedExercise)` |
| **`PrescribedExercise`** | `prescribed_exercises` | `sets`, `repetitions`, `hold_seconds`, `frequency_times_daily`, `notes`, `is_active`; `belongsTo(Patient, Therapist, Exercise)` |
| **`Equipment`** | `equipment` | `name`, `equipment_code`, `is_portable`, `current_location` (`clinic`\|`assigned_to_home_visit`), `serial_number`, `purchase_date`, `last_serviced_date`, `next_service_due`, `status` (`operational`\|`under_maintenance`\|`out_of_order`) |

---

## 8. APIs, Automation & Integrations

- **REST API:** No `routes/api.php` file or API endpoints exist (`bootstrap/app.php` only includes `shouldRenderJsonWhen` for `api/*` exception rendering and the standard `/up` health check endpoint).
- **Console Commands & Scheduled Tasks:** `routes/console.php` contains only the default Laravel `inspire` command; no scheduled cron tasks or background jobs (`app/Jobs/`) are defined.
- **Notifications & Webhooks:** No custom Mailables, Laravel Notifications, SMS/WhatsApp APIs, or external webhooks are implemented.
- **Multi-Branch / Multi-Tenant:** Single-clinic architecture; no `branches` or `tenants` scoping exists.

---

## 9. Deployment & Hosting Readiness

### Compatibility & Setup
- **Managed / Free-Tier & Standard Hosting Ready:** Lightweight Laravel 13 monolith with zero heavy binary/extension dependencies (uses standard PHP 8.3 extensions + Tailwind CSS CDN at runtime), making it compatible with Thrumble's managed hosting, standard Apache/Nginx VPS, or local XAMPP environments.
- **Database Portability:** Configured out of the box in `.env.example` for zero-config **SQLite** (`DB_CONNECTION=sqlite`, `SESSION_DRIVER=database`, `QUEUE_CONNECTION=database`, `CACHE_STORE=database`) and fully compatible with **MySQL 8 / MariaDB** via `.env` overrides.
- **Rich Demo Seeder (`DatabaseSeeder.php`):** Idempotent (`firstOrCreate`) seeding provides:
  - 4 staff accounts (`admin`, 2 `therapist`s with `TherapistProfile`, `receptionist`)
  - 4 clinical/home services (`SRV-CONS-01`, `SRV-CLIN-PHY`, `SRV-HOME-PHY`, `SRV-MOD-NEEDLE`)
  - 2 multi-session packages (`10-Session Orthopedic Rehabilitation Package` @ ₹5,200, `10-Session Geriatric Home Care Package` @ ₹10,000)
  - 3 sample patients (`PHY-2026-0001` to `0003`), 1 active `PatientPackage` (3/10 used), 1 `TreatmentPlan`, 3 appointments, 2 treatment sessions (1 package deduction, 1 pay-per-session), 1 paid invoice + UPI payment receipt
  - 4 exercises across Cervical, Lumbar, Knee, and Shoulder regions
  - 3 equipment records (1 portable IFT/TENS, 1 Ultrasound, 1 Traction Table)
- **Automated Test Suite (`tests/Feature/`):** Includes 5 feature test suites (`AuthTest`, `RoleAccessTest`, `PatientTest`, `AppointmentTest`, `BillingTest`) covering authentication, role-based access isolation, patient registration, home-visit scheduling with travel charges, and pay-per-session billing transactions.

### Implementation Notes & Honest Gaps
1. **Planned vs. Implemented Modules:** `plan.txt` and `README.md` describe several planned items that are **not yet implemented in code**:
   - **Assessments, Treatment Plans, Services, Packages, Therapist Profiles & Equipment CRUD:** Tables, models, and seeders exist, but there are no controllers, routes, or Blade CRUD views for managing them via UI.
   - **Dashboard Equipment Widget:** The "Home Visit Portable Kits" widget in `dashboard.blade.php` renders 2 hardcoded items rather than querying the `equipment` table.
   - **Prescribed Exercises Display on Patient EMR:** `PatientController@show` eager-loads `prescribedExercises.exercise`, but `patients/show.blade.php` does not yet render a section listing prescribed home exercises. Exercise `image_url` / `video_url` fields are also not rendered in `exercises/index.blade.php`.
   - **Calendar & Overlap Checks:** `appointments/index.blade.php` is a filtered table/list rather than an interactive FullCalendar view, and `AppointmentController@store` does not check for therapist time-slot or travel-buffer overlaps.
   - **Server-Side PDF / Excel / QR / WhatsApp:** Invoice printing uses browser `window.print()`, and there are no DomPDF, Excel/CSV export, dynamic UPI QR image, or WhatsApp/SMS integrations.
2. **Route Protection & Validation Nuances:**
   - `Route::resource('patients', PatientController::class)` registers `patients.destroy`, but `PatientController` does not define a `destroy()` method.
   - `sessions.*` and `patients.*` routes only enforce `auth` middleware (not `role:...`), though the UI sidebar hides `Treatment Sessions` and `Exercise Library` from `receptionist`.
   - `AppointmentController@store` accepts `therapist_id` as any existing user ID (`exists:users,id`) without filtering `role = 'therapist'` server-side, and `PatientController@store` / `AppointmentController@store` / `TreatmentSessionController@store` generate sequential numbers using `count() + 1` rather than max-sequence locking.
   - `TreatmentSessionController@store` computes `session_number` across all sessions for a patient rather than incrementing `TreatmentPlan.completed_sessions`, and `BillingController@storePackageInvoice` / `TreatmentSessionController@store` do not populate `invoices.created_by` or `payments.received_by` from `Auth::id()`.
   - `users.role` includes `accountant` and `patient` enum values, but `DashboardController` treats any role other than `therapist` or `receptionist` as the `admin` branch, and no patient portal exists.
