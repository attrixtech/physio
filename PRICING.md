# thrumble.physio — India Pricing & Plans (Thrumble)

**Clinical EMR, Domiciliary Home-Visit Logistics & Dual Billing Software for Indian Physiotherapy Clinics**  
*Zero Server Bills (Free Managed Cloud Hosting Included) • Priced in INR (`₹`) • Exclusive of 18% GST (SAC `998314`)*

`thrumble.physio` (under the **Thrumble** banner) is purpose-built for Indian physiotherapy clinics, orthopedic and neurological rehabilitation centers, and mobile home-care physiotherapists. Manage patient EMRs, VAS pain progression, 12-modality treatment logs, 10-session visual package punch cards, home-visit conveyance allowances, and dual pay-per-session/package billing in one lightweight web application—without paying extra for cloud servers or DevOps.

---

## 1. Pricing Plans Overview (Monthly & Annual)

> **Annual Billing Advantage:** Pay annually to get **2 Months Free** (~16.7% savings; Annual = 10 × Monthly) **plus 50% OFF the One-Time Setup Fee**.

| Plan | Ideal For | Monthly Price | Annual Price *(2 Months Free)* | Standard Setup Fee *(Monthly)* | Annual Setup Fee *(50% Off)* | Free Managed Hosting Tier |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Starter** | Solo Physiotherapist / Home-Care *(Up to 2 Therapists)* | **₹299/mo** | **₹2,990/yr** *(~₹249/mo effective, save ₹598/yr)* | ₹749 | **₹374** | Indian cloud region, `yourbusiness.thrumble.in` subdomain, SSL, 5 GB SSD, 7-day backups |
| **Growth** ⭐ **MOST POPULAR** | Physio & Rehab Clinic *(Up to 10 Therapists + Home Visits)* | **₹599/mo** | **₹5,990/yr** *(~₹499/mo effective, save ₹1,198/yr)* | ₹1,499 | **₹750** | Indian cloud region, free custom domain mapping + SSL, 25 GB SSD, 30-day backups |
| **Enterprise** | Multi-Specialist Rehab Center *(Unlimited Therapists)* | **₹1,199/mo** | **₹11,990/yr** *(~₹999/mo effective, save ₹2,398/yr)* | ₹2,999 | **₹1,500** | High-priority Indian node, custom domain + wildcard SSL, 100 GB SSD, 90-day backups + on-demand snapshots |

*All prices above are in Indian Rupees (`₹`) and exclusive of 18% GST (SAC `998314`). Full GST Tax Invoice provided for Input Tax Credit (ITC).*

---

## 2. Free Managed Cloud Hosting Included (₹0 Server Bills)

Most clinic software vendors either lock you into expensive per-user add-ons or require you to rent and maintain your own VPS, SSL certificates, and database backups. Every `thrumble.physio` subscription includes **fully managed Indian cloud hosting at ₹0 extra cost**:

| Hosting & Infrastructure Feature | Starter | Growth ⭐ | Enterprise |
| :--- | :---: | :---: | :---: |
| **Data Residency & Cloud Region** | Indian Cloud Region (Mumbai / Hyderabad) | Indian Cloud Region (Mumbai / Hyderabad) | High-Priority Indian Cloud Node |
| **Domain & URL Mapping** | Free `yourbusiness.thrumble.in` subdomain | Free custom domain mapping (e.g., `clinic.yourdomain.in`) | Custom domain + Wildcard SSL |
| **HTTPS / SSL Encryption** | ✅ Included (Auto-Renewed) | ✅ Included (Auto-Renewed) | ✅ Wildcard SSL Included |
| **SSD Storage Limit** | **5 GB** SSD | **25 GB** SSD | **100 GB** SSD |
| **Automated Daily Encrypted DB Backups** | ✅ **7-Day** Retention | ✅ **30-Day** Retention | ✅ **90-Day** Retention + On-Demand Snapshots |
| **Security Patches & Updates** | ✅ Zero-downtime updates | ✅ Automated uptime monitoring & updates | ✅ Priority SLA & updates |

### What This Saves Your Clinic Every Year
If a physiotherapy practice self-hosted a comparable Laravel/MySQL clinical app in India, typical annual infrastructure costs would be:
- **Cloud VPS / App Hosting (Mumbai region):** ₹7,200 – ₹18,000/yr
- **Managed Database & Automated Off-Site Backups:** ₹4,800 – ₹12,000/yr
- **SSL Management, Uptime Monitoring & Part-Time DevOps Maintenance:** ₹6,000 – ₹30,000/yr

**Total Hosting & DevOps Savings with Thrumble:** **₹18,000 – ₹60,000/year saved** right out of the box.

---

## 3. Detailed Feature Comparison Across Plans

Every feature listed below reflects the **verified modules implemented in `thrumble.physio`** (`FEATURES.md`). Capabilities requiring external third-party APIs or custom development (such as live WhatsApp gateways or GST/Tally customizations) are transparently listed in **Section 5 (Optional Add-Ons)**.

### A. Capacity, Access Control & Role Workspaces

| Feature | Starter | Growth ⭐ | Enterprise |
| :--- | :---: | :---: | :---: |
| **Therapist Accounts Limit** | Up to **2 Therapists** | Up to **10 Therapists** | **Unlimited Therapists** |
| **Patient EMR Records** | Unlimited *(within 5 GB)* | Unlimited *(within 25 GB)* | **Unlimited Patients** *(100 GB)* |
| **Clinic Director (`admin`) Superuser Dashboard** *(Visits, Total Patients, Revenue Split, Dues)* | ✅ | ✅ | ✅ |
| **Role-Isolated Therapist Workspace** *(Shows only therapist's own visits/plans; hides clinic financials & billing routes via HTTP 403)* | ❌ *(Single/Admin-led view)* | ✅ | ✅ |
| **Front-Desk Receptionist Workspace** *(OPD queue, scheduling, billing register, package sales; hides clinical prescribing)* | ❌ | ✅ | ✅ |
| **Session-Based Auth & Remember-Me Login** | ✅ | ✅ | ✅ |

### B. Patient Directory & Electronic Medical Records (EMR)

| Feature | Starter | Growth ⭐ | Enterprise |
| :--- | :---: | :---: | :---: |
| **Auto-Generated Patient UID (`PHY-YYYY-XXXX`)** | ✅ | ✅ | ✅ |
| **Searchable Patient Directory** *(Name, UID, `+91` Phone & Active/Discharged/Inactive filters)* | ✅ | ✅ | ✅ |
| **Demographics, `+91` WhatsApp Number & Emergency Contacts** | ✅ | ✅ | ✅ |
| **Home-Service Address & Nearby Landmark Fields** | ✅ | ✅ | ✅ |
| **Surgical History Red-Flag Alerts** *(Rose alert box for implants, pacemakers & post-op precautions)* | ✅ | ✅ | ✅ |
| **Unified Patient EMR Timeline** *(Session logs + Invoice history)* | ✅ | ✅ | ✅ |

### C. Treatment Sessions, Modality Logs & VAS Pain Tracking

| Feature | Starter | Growth ⭐ | Enterprise |
| :--- | :---: | :---: | :---: |
| **VAS Pain Scale Tracker (0–10)** *(Interactive slider with live No/Mild/Moderate/Severe/Extreme classification)* | ✅ | ✅ | ✅ |
| **12-Modality Multi-Select Clinical Checklist** *(IFT, Ultrasound, TENS, Dry Needling, Manual Therapy, Traction, Cryotherapy, Thermotherapy, K-Taping, Cupping, Therapeutic Exercise, Gait Training)* | ✅ | ✅ | ✅ |
| **Session Progress Notes & Exercises Executed Logs** | ✅ | ✅ | ✅ |
| **Auto-Detected Package vs. Per-Session Context on Session Entry** | ❌ | ✅ | ✅ |

### D. Appointments, OPD Queue & Domiciliary Home Visits

| Feature | Starter | Growth ⭐ | Enterprise |
| :--- | :---: | :---: | :---: |
| **Auto-Generated Appointment Numbers (`APT-YYYYMMDD-NNN`)** | ✅ | ✅ | ✅ |
| **In-Clinic OPD Queue & Auto Waiting-Room Token (`Waiting Token #N`)** | ✅ | ✅ | ✅ |
| **1-Click "Mark Checked-In" & Auto-Completion on Session Save** | ✅ | ✅ | ✅ |
| **Domiciliary Home-Visit Dispatch** *(Auto-fills EMR address & nearby landmark)* | ❌ | ✅ | ✅ |
| **Home-Visit Distance Conveyance Calculator (`₹150 + max(0, km - 2) × ₹25`) & Travel Buffers** | ❌ | ✅ | ✅ |
| **Multi-Filter Schedule View** *(Filter by Date, Clinic/Home Visit, Therapist & Status)* | ✅ *(Basic)* | ✅ *(Full Therapist & Location)* | ✅ *(Full)* |

### E. Dual Billing Engine, Prepaid Packages & Receipts

| Feature | Starter | Growth ⭐ | Enterprise |
| :--- | :---: | :---: | :---: |
| **Pay-Per-Session Auto-Invoicing (`INV-YYYYMMDD-NNN`)** *(Session fee + travel + consumables)* | ✅ | ✅ | ✅ |
| **Indian Payment Modes & Reference Tracking** *(UPI / GPay / PhonePe, Cash, Card POS, Bank NEFT / RTGS)* | ✅ | ✅ | ✅ |
| **Instant Settlement or Credit Due + Partial/Full Balance Settlement (`PAY-YYYYMMDD-NNN`)** | ✅ | ✅ | ✅ |
| **Prepaid Multi-Session Package Sales** *(10/20-session Ortho & Home-Care packages with discounts & expiry)* | ❌ | ✅ | ✅ |
| **10-Session Visual Attendance Punch Card** *(`✓ Done`, `★ Next`, `○ Left` grid + 1-click atomic deduction)* | ❌ | ✅ | ✅ |
| **Billing Register Filters** *(All / Per-Session / Package / Unpaid Dues)* | ✅ *(Per-Session & Unpaid)* | ✅ *(All Filters)* | ✅ *(All Filters)* |
| **Printable Tax Invoice & Cash Receipt (`window.print()` PDF)** | ✅ | ✅ | ✅ *(Custom Clinic Branding)* |

### F. Exercise Prescription Library & Branding

| Feature | Starter | Growth ⭐ | Enterprise |
| :--- | :---: | :---: | :---: |
| **Searchable Exercise Bank** *(Filter by Cervical, Lumbar, Knee, Shoulder & category with step-by-step instructions & Amber precautions)* | ✅ | ✅ | ✅ |
| **Inline Home-Care Exercise Prescription Builder** *(Sets, reps, hold seconds, daily frequency & notes)* | ✅ | ✅ | ✅ |
| **Custom Invoice & Exercise Branding** *(Clinic logo, custom receipt header/footer & tailored exercise library seeding)* | ❌ | ❌ | ✅ |
| **Support SLA** | Standard Email & Ticket Support | Priority Business-Hours Support | **Dedicated Priority Support & SLA** |

---

## 4. One-Time Setup & Onboarding Fee Breakdown

Your one-time setup fee gets your clinic live cleanly without pulling your therapists away from patients. **Choose Annual Billing to get an instant 50% discount on the Setup Fee.**

| Onboarding Deliverable | Starter (₹749 \| **₹374 Annual**) | Growth (₹1,499 \| **₹750 Annual**) | Enterprise (₹2,999 \| **₹1,500 Annual**) |
| :--- | :---: | :---: | :---: |
| **Cloud Provisioning & Domain Setup** | `yourbusiness.thrumble.in` + SSL provisioning | Custom domain DNS mapping + SSL setup | High-priority Indian node + Wildcard SSL |
| **Master Data Seeding** | Standard 4-service & exercise bank seeding | Custom clinic services, 10/20-session packages & therapist profiles (`DCPT` license, fees) | Full multi-specialist service/package catalog & custom exercise bank seeding |
| **Patient & Package Opening Balance Import** | Up to 100 existing patients (CSV/Excel template) | Up to 1,000 patients + active prepaid package remaining-session balances | Full historical patient roster & active package balance migration |
| **Invoice & Receipt Template Configuration** | Standard `thrumble.physio` receipt setup | Clinic address, contact & receipt header configuration | Custom clinic logo, branded receipt layout & custom print styling |
| **Live Staff Training (Hindi / English)** | 1 × 45-min remote walkthrough for solo practitioner | 2 × 60-min role-based sessions (Front Desk + Therapists) | Unlimited role-based training + Clinic Director analytics orientation |
| **Go-Live Handholding** | 7 days WhatsApp & email go-live support | 14 days priority WhatsApp go-live support | 30 days dedicated onboarding manager via WhatsApp & phone |

---

## 5. Optional Add-Ons & Customizations

`thrumble.physio` keeps core plans lean and affordable so you never pay for bloated features you don't use. Add the following integrations or extensions only when your clinic needs them:

| Add-On / Customization | Why Clinics Choose It | Indicative Pricing *(Excl. 18% GST)* |
| :--- | :--- | :---: |
| **Additional Clinic Branch Instance** *(Note: current architecture is single-clinic)* | Independent cloud instance for a 2nd/3rd city branch with separate OPD queue & billing register | ₹299 – ₹599/mo per branch *(based on branch tier)* |
| **Extra SSD Storage Pack** | For high-volume clinics storing extensive patient records & attachments | ₹149/mo *(or ₹1,490/yr)* per additional **25 GB** SSD |
| **Automated WhatsApp / DLT SMS Gateway Setup** | Send appointment reminders, home-visit ETAs, and receipt links via Meta WhatsApp API or Indian DLT SMS *(third-party messaging credits billed at actuals)* | ₹1,499 one-time setup + actual Meta/DLT credits |
| **Live Razorpay / UPI Dynamic QR Gateway** | Collect instant online payments for prepaid packages & home visits with automated callback reconciliation | ₹1,199 one-time integration *(gateway MDR at actuals)* |
| **Custom GST Tax Engine & Tally Export Pack** | Automated CGST/SGST/IGST rate splitting, Clinic GSTIN/SAC print block, and Tally-ready CSV/Excel export *(beyond the built-in `window.print()` receipt)* | ₹2,099 one-time customization |
| **Custom Clinical Modules** *(Dedicated Assessment / Equipment CRUD / Interactive Calendar / Server-Side DomPDF)* | Tailor UI workflows for specialized neuro/sports assessment forms, portable equipment tracking UI, or automated PDF attachments | Scoped per milestone *(starts at ₹1,499)* |
| **Legacy Clinic Data Migration** | Cleaning and importing messy multi-year Excel sheets or legacy software exports | ₹1,499 – ₹5,999 one-time *(depending on volume)* |
| **On-Site Clinic Training (Metro Cities)** | In-person half-day setup and staff training at your Bengaluru, Mumbai, Delhi NCR, Hyderabad, Pune, or Chennai clinic | ₹2,999/day + travel & stay at actuals |

---

## 6. Indian Market Positioning & ROI Justification

### How `thrumble.physio` Compares in India

Typical clinic software alternatives in India (**Practo Ray**, **Physiotec**, **ClinicMaster**) generally cost **₹1,000–₹3,000/month** (and international physio tools often charge per practitioner in USD, plus extra fees for exercise libraries or hosting):

- **vs. Practo Ray / Generic OPD Tools:** Generic clinic software handles basic OPD tokens well, but lacks physiotherapy-specific **12-modality logs**, **0–10 VAS pain tracking**, **10-session visual package punch cards**, and **domiciliary home-visit distance conveyance calculators**.
- **vs. Physiotec / ClinicMaster:** Often focus heavily on exercise libraries or North American insurance workflows without native **Indian INR (`₹`) dual billing**, **UPI/GPay/PhonePe reference tracking**, **nearby landmark home-visit routing**, or **free Indian cloud hosting**.
- **With `thrumble.physio` Growth (₹599/mo | ₹499/mo billed annually):** You get physiotherapy-first EMR, package punch cards, home-visit conveyance math, role-isolated therapist portals, and managed Indian cloud hosting in one predictable rupee bill.

### Realistic Clinic ROI Calculation (Growth Annual Plan)

Consider a typical Indian physiotherapy clinic with **3–5 therapists** running both OPD and home visits:
- **Cost of Growth Annual Plan:** ₹5,990/yr = **₹499/month** (just **~₹16/day**; Year-1 total with ₹750 discounted annual setup = **₹6,740** excl. GST, or **₹7,953** incl. 18% GST).
- **Where Clinics Lose Revenue Without Dedicated Software:**
  1. **Unbilled / Forgotten Package Sessions & Leakage:** When clinics track 10-session packages on paper registers, giving away just **1 extra unrecorded session per month** (avg. ₹600–₹800) or missing **1 renewal follow-up** costs ₹600–₹5,200/month.
  2. **Under-Recovered Home-Visit Conveyance & Consumables:** Forgetting to add `₹150–₹300` travel conveyance or K-Tape/dry-needling consumables across just **5 home visits a month** loses **₹1,000–₹1,500/month**.
  3. **Unpaid Per-Session Dues:** Missing follow-up on just **2 unpaid ₹600 sessions/month** equals **₹1,200/month** in uncollected cash.

**Bottom Line:** Preventing just **1 missed session per month** (₹600–₹800/mo) **more than pays for the entire Growth Annual subscription (₹499/mo)**, and recovering 3 missed entries (~₹1,800–₹2,400/mo) delivers a **3.6×–4.8× monthly return**—before even counting the ₹18,000–₹60,000/year saved on cloud hosting.

---

## 7. Billing Terms, GST & Frequently Asked Questions

### Billing, Taxation & Payment Terms
- **GST & Input Tax Credit (ITC):** All listed prices are exclusive of **18% GST** (SAC `998314`). Thrumble issues a compliant GST Tax Invoice carrying our GSTIN and your clinic's GSTIN (if registered) so you can claim full 18% Input Tax Credit.
- **Accepted Payment Modes (Subscription & Setup):** UPI (`GPay`, `PhonePe`, `BHIM`), NEFT / RTGS / IMPS bank transfer, Debit / Credit Cards, and **Cheque** *(accepted for Annual plans only, subject to realization before go-live)*.
- **Upgrades & Downgrades:** Upgrade anytime (e.g., Starter → Growth as you hire a 3rd therapist); billing is prorated for the remainder of your cycle with zero data loss. Downgrades take effect at the next renewal cycle.
- **100% Data Ownership & Export Guarantee:** Your clinic owns 100% of its patient EMRs, treatment logs, and billing records. Upon request or cancellation, we provide a complete database/SQL dump or structured export of your clinic's records at zero lock-in penalty.
- **Cancellation Policy:** Monthly plans can be cancelled anytime before the next billing date (no future charges). Annual plans can be cancelled before renewal; setup fees and consumed subscription periods are non-refundable once onboarding is completed.

### Frequently Asked Questions (FAQ)

**1. Can my physiotherapists see total clinic revenue or other doctors' collections?**  
No. On **Growth** and **Enterprise**, `thrumble.physio` enforces strict **Role Isolation**: `therapist` accounts only see their own today's clinic/home visits, active treatment plans, and clinical EMR/exercise tools. All billing routes (`/billing/*`) return an HTTP `403` block for therapists, and revenue KPIs are completely hidden from their dashboard.

**2. How does the 10-Session Visual Punch Card prevent session disputes with patients?**  
When a patient buys a 10-session package, their EMR displays an interactive punch grid (`#1` to `#10`) showing completed sessions (`✓ Done`), the next scheduled session (`★ Next`), and remaining slots (`○ Left`). Logging a session deducts 1 session atomically via database row locking and automatically marks the package `exhausted` once all 10 sessions are completed—eliminating paper-card arguments.

**3. How does the Home-Visit Conveyance Calculator work for Indian cities?**  
When scheduling a `home_visit`, selecting a patient auto-fills their residential address and **nearby landmark** from the EMR. Entering one-way distance in kilometers automatically calculates the conveyance allowance using `₹150 + max(0, km - 2) × ₹25` (₹150 base up to 2 km + ₹25/km beyond that), adds a default 30-minute travel buffer, and lets you override the fee if needed before generating the invoice.

**4. Are GST calculations on patient invoices or automated WhatsApp reminders included out of the box?**  
`thrumble.physio` prints clean *"Tax Invoice & Cash Receipt"* documents via your browser (`Print Invoice (PDF)`) with `₹` formatting and UPI/Cash/Card/NEFT tracking, and stores `+91` WhatsApp numbers on patient profiles. However, automated CGST/SGST tax-rate splitting, Tally exports, and live WhatsApp/SMS message sending are **not** active in the base core—they are available cleanly as optional add-ons in **Section 5**.

**5. What happens if I start on Starter (Monthly) and switch to Growth (Annual) later?**  
You can upgrade seamlessly whenever your clinic adds a 3rd therapist, starts selling prepaid packages, or launches home visits. All existing patient UIDs (`PHY-YYYY-XXXX`), session logs, and invoices stay intact, and your new plan activates immediately with prorated billing.
