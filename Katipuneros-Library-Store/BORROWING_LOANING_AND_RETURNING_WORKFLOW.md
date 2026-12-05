# Katipuneros Library Store -- End-to-End Borrowing, Loaning & Returning Workflow Guide

> **Verified Against Codebase:** Exact routes, sidebar labels, status transitions, and UI actions across:
> - **Customer Portal:** [App.tsx](Frontend/src/App.tsx), [CustomerHeader.tsx](Frontend/src/LayoutBars/CustomerHeader.tsx), [CatalogPage.tsx](Frontend/src/UserRoles/Features/Pages/CustomersPanel/Pages/CatalogPage.tsx), [ReservationsPage.tsx](Frontend/src/UserRoles/Features/Pages/CustomersPanel/Pages/ReservationsPage.tsx), [BorrowingsPage.tsx](Frontend/src/UserRoles/Features/Pages/CustomersPanel/Pages/BorrowingsPage.tsx)
> - **Cashier Terminal:** [CashierSidebar.tsx](Frontend/src/LayoutBars/CashierSidebar.tsx), [PendingReservations.tsx](Frontend/src/UserRoles/Features/Pages/CashiersPanel/Pages/PendingReservations.tsx), [CheckoutBorrow.tsx](Frontend/src/UserRoles/Features/Pages/CashiersPanel/Pages/CheckoutBorrow.tsx), [ReturnsFines.tsx](Frontend/src/UserRoles/Features/Pages/CashiersPanel/Pages/ReturnsFines.tsx), [OverdueFines.tsx](Frontend/src/UserRoles/Features/Pages/CashiersPanel/Pages/OverdueFines.tsx)
> - **Admin Console:** [AdminSidebar.tsx](Frontend/src/LayoutBars/AdminSidebar.tsx), [Settings.tsx](Frontend/src/UserRoles/Features/Pages/AdminsPanel/Pages/Settings.tsx), [Reservations.tsx](Frontend/src/UserRoles/Features/Pages/AdminsPanel/Pages/Reservations.tsx), [Borrowings.tsx](Frontend/src/UserRoles/Features/Pages/AdminsPanel/Pages/Borrowings.tsx), [Returns.tsx](Frontend/src/UserRoles/Features/Pages/AdminsPanel/Pages/Returns.tsx)

---

## 1. Corrections to Initial Rough Flow

Before following the step-by-step clicks below, note these critical system rules corrected from the rough draft:

1. **Customers do NOT get a Pickup QR Slip immediately upon reserving:**
   - Reserving a book creates a hold in **`Pending`** (*Pending Approval*) status. No QR code is active yet.
   - Only **after** the Cashier (or Admin) clicks **Approve** does the hold move to **`StagedInLocker`** (*Approved — Ready for Pickup*), unlocking the **`SCAN-BAY-XXXXXX`** QR code, **4-digit Handover PIN**, and **Download Handover Slip** button on the Customer's Reservations page.
2. **Checkout requires staging + Loan Policy + Handover verification:**
   - Cashier can **either** jump directly from an approved reservation (**Pending Reservations -> Checkout button**) **or** scan the walk-in Customer's QR/Handover Slip on **Checkout / Borrow** (`/cashier/checkout`).
   - Hold handovers trigger the **Hold Handover & 4-Digit PIN Verification** modal (`Verify & Confirm Handover`) before completing Step 1–3 and clicking **Complete Checkout & Print Pass**.
   - Walk-in borrows **without** a prior online reservation are also supported directly at `/cashier/checkout` by selecting the Patron (Step 1) and scanning/staging an available book barcode/accession (Step 2).
3. **Returns support 3 intake modes + Condition Inspection + Fine Settlement:**
   - Whether returning **ahead of schedule**, **on time**, or **behind schedule (overdue)**, the Customer brings the physical book (and optionally their **Return Pass** `RET-BAY-XXXXXX` or PNG slip) to `/cashier/returns`.
   - Cashier selects **Option 1 (Live Camera Scan)**, **Option 2 (Written Slip Input)**, or **Option 3 (Upload Slip PNG / Roster Pick)**, inspects **Condition** (`Good`, `Minor Wear`, `Damaged`, or `Lost`), assesses any overdue/damage fee, and finalizes check-in. Unpaid fines can be collected (`Cash`) or supervisor-waived on `/cashier/returns` or `/cashier/overdue-fines`.
4. **Admin governs rules before, supervises exceptions during, and audits after:**
   - Admin sets loan durations, max concurrent books, renewal rules, and fine tariffs in `/admin/settings`, manages physical copy QR/accession codes in `/admin/inventory`, overrides/force-extends loans in `/admin/borrowings`, runs bulk check-ins in `/admin/returns`, and audits everything in `/admin/audit-logs`.

---

## 2. Full End-to-End Lifecycle Chain

```text
[PHASE 0: ADMIN SETUP]
  Admin (/admin/books, /admin/categories, /admin/inventory, /admin/settings)
    -> Catalog titles, physical copies + accession QR tags, loan & fine tariffs active
          |
          v
[PHASE 1: ONLINE RESERVATION — CUSTOMER]
  Customer (/customer/catalog)
    -> Clicks Book -> Clicks "Reserve Book" (or "Join Waitlist" if 0 copies)
    -> Status: Pending (Waiting for Cashier approval)
          |
          v
[PHASE 2: APPROVAL & BAY STAGING — CASHIER (or ADMIN)]
  Cashier (/cashier/pending-reservations)  [or Admin (/admin/reservations)]
    -> Clicks "Approve" (or selects checkboxes -> "Approve Selected") -> Status: StagedInLocker
       (OR clicks Decline -> enters reason -> Status: Cancelled)
          |
          v
[PHASE 3: PICKUP SLIP / QR GENERATION — CUSTOMER]
  Customer (/customer/reservations)
    -> Sees "APPROVED — READY FOR PICKUP" + QR Code (SCAN-BAY-XXXXXX) + 4-digit PIN
    -> Clicks "Download Handover Slip" (Katipuneros_Pickup_Slip_*.png) or brings live QR
          |
          v
[PHASE 4: PHYSICAL HANDOVER & LOAN ISSUE — CASHIER]
  Cashier (/cashier/checkout)
    -> Clicks "Open Camera Scanner" OR fills Step 1 ("User Identification & Eligibility")
       + Step 2 ("Book Asset QR & Accession Staging")
    -> If Hold QR/Pass scanned: "Hold Handover & 4-Digit PIN Verification" -> "Verify & Confirm Handover"
    -> Step 3 ("Loan Policy & Dynamic Due Date Calculation") -> verifies "Checkout Summary"
    -> Clicks "Complete Checkout & Print Pass"
    -> Reservation: Fulfilled | BorrowTransaction: Active (KP-TXN-...) | Copy: Borrowed
          |
          v
[PHASE 5: ACTIVE CUSTODY / RENEWAL / OVERDUE — CUSTOMER, CASHIER, ADMIN]
  Customer (/customer/borrowings) -> Views countdown, "Request 7-Day Renewal" (max 2),
                                     or clicks "View Return Pass" / "Download Return Slip"
  If past Due Date -> Status: Overdue -> Daily fine accrues -> Cashier (/cashier/overdue-fines)
  If exception needed -> Admin (/admin/borrowings) -> "Extend (+14d)" or "Manual Loan Override"
          |
          v
[PHASE 6: RETURN, INSPECTION & FINE SETTLEMENT — CASHIER & ADMIN]
  Cashier (/cashier/returns)
    -> Chooses Option 1 (Live Camera), Option 2 (Written Slip), or Option 3 (Slip PNG / Roster)
    -> Inspects Condition: Good / Minor Wear / Damaged / Lost -> Confirms Return -> Prints Slip
    -> If balance remains: Cashier settles ("Cash") or waives on /cashier/returns or /cashier/overdue-fines
  Admin (/admin/returns, /admin/reports, /admin/audit-logs)
    -> Audits returns, runs "Batch Mark Returned & Check In", exports CSV/Excel, checks WAL logs
```

---

## 3. Step-by-Step Operational Guide (Where to Click, What Happens Next, Who Acts Next)

### Phase 0 — Admin Setup & Policy Governance (Prerequisite)
- **Who:** Admin (`Administrator` Console)
- **Where to navigate:**
  1. Left Sidebar -> **Management -> Categories** (`/admin/categories`) & **Books** (`/admin/books`): Ensure categories (`CAT-####`) and books exist with `TotalCopies > 0`.
  2. Left Sidebar -> **Management -> Inventory** (`/admin/inventory`): Verify or generate physical copy records (`BookCopies`) with accession numbers and scannable QR/barcodes (`BayLocation`).
  3. Left Sidebar -> **System & Security -> Settings** (`/admin/settings`):
     - Tab **Circulation Policy & Loan Rules**: Set `DaysDuration`, `MaxConcurrency`, `RenewalLimit`, `HoldQueueLimit`, `GracePeriodHours`.
     - Tab **Reservation Setups**: Configure `InstantReshelveNotice`, `ThesisScholarPriority`, `PickupNotificationCadence`.
     - Tab **Fine Calculation & Waiver Tariff**: Set `DailyOverdueTariff` (default `P15.00/day`), `MaxPenaltyCap` (`P500.00`), `BindingRepairTariff` (`P280.00`), `LostBookAdministrativeFee` (`P150.00` + replacement cost), and medical/typhoon waiver toggles.
     - Click **`Save Configurations`** to persist to PostgreSQL/SQL Server.
- **Who acts next:** **Customer** (browsing catalog) or **Cashier** (walk-in checkout).

---

### Phase 1 — Customer Reserves a Book Online
- **Who:** Customer (Patron Portal)
- **Where to click:**
  1. Top Nav -> **`Catalog`** (`/customer/catalog`).
  2. Filter/search by title, author, ISBN, or category.
  3. Click a book card to view details, or click the primary CTA button directly:
     - Click **`Reserve Book`** (when `AvailableCopies > 0`) or **`Join Waitlist`** (when `AvailableCopies === 0`), or **`Reserve Book Now`** inside the book detail drawer/modal.
  4. Wait for toast confirmation: *"Hold confirmed for ... Available at Circulation Desk for 48 hours."* (or waitlist confirmation).
- **What happens in the system:**
  - Creates a `Reservation` row with status **`Pending`**.
  - Customer **cannot** view or download the pickup QR slip yet.
- **Where Customer checks next:** Top Nav -> **`Reservations`** (`/customer/reservations`). Under the **Pending Approval** spotlight card and queue list, the book appears with a **`Cancel Reservation`** button (in case they change their mind before pickup).
- **Who acts next:** **Cashier** (or **Admin**).

---

### Phase 2 — Cashier (or Admin) Approves or Declines Pending Reservations
- **Who:** Cashier (`Pending Reservations`) — or Admin (`Reservations`) for supervisory triage/overrides.
- **Where to click (Cashier):**
  1. Left Sidebar -> **`Pending Reservations`** (`/cashier/pending-reservations`) (sidebar displays live amber badge count of pending holds).
  2. Review Patron standing, book title, stack/bay location, requested date, and priority queue position.
  3. Choose one of the triage actions:
     - **Single Approve:** Click **`Approve`** (or green check button) on the reservation row -> status immediately transitions from **`Pending`** to **`StagedInLocker`** (**`APPROVED (READY)`**).
     - **Batch Approve:** Select checkboxes on multiple `Pending` rows -> click top-bar **`Approve Selected (N)`** button -> stages all selected holds.
     - **Decline Hold:** Click **Decline** (red cross button) -> **Rejection Modal** opens -> choose or type reason (e.g., *"Physical copy damaged during pull / unreadable QR code"*) -> confirm rejection -> status becomes **`Cancelled`** (**`DECLINED`**), and stock hold allocation is released.
  4. *(Optional Direct Cashier Pre-Stage to Checkout)* Once a row is **`APPROVED`**, click **`Checkout`** (shopping-cart button on that row) to jump straight to `/cashier/checkout?patronId=...&bookId=...&barcode=...` with the patron and book pre-loaded.
- **Admin Parallel Controls (`/admin/reservations`):**
  - Admin Left Sidebar -> **Circulation -> Reservations** (`/admin/reservations`) lets Admin inspect the same queue, **Triage** (`Approve`/`Reject`), **Override Status**, assign pickup locker bay, run **Batch Clearance** (`Stage` / `Cancel` / `Release`), send **Notify Patron** notices, or click **`Export CSV / Excel`**.
- **Who acts next:** **Customer** (brings their newly unlocked QR / Handover Slip to the library desk).

---

### Phase 3 — Customer Gets Pickup QR Pass & Walks In
- **Who:** Customer (Patron Portal)
- **Where to click:**
  1. Top Nav -> **`Reservations`** (`/customer/reservations`).
  2. Locate the green **`Ready for Pickup`** spotlight card (or row labeled **`APPROVED — READY FOR PICKUP`**).
  3. Customer now has two items generated automatically:
     - Scannable QR code embedding **`SCAN-BAY-XXXXXX`** (first 6 hex chars of reservation ID).
     - **4-digit security Handover PIN** printed on the slip/modal.
  4. Click **`Download Handover Slip`** to save **`Katipuneros_Pickup_Slip_*.png`**, or open the Pickup Modal on mobile to show the QR + 4-digit PIN at the Circulation Desk.
- **Who acts next:** **Cashier** at the Circulation Desk (`Checkout / Borrow`).

---

### Phase 4 — Cashier Verifies Customer & Stages Checkout / Loan
- **Who:** Cashier (`Checkout / Borrow` Terminal at `/cashier/checkout`)
- **Path A — Scanning Walk-In Reservation QR / Slip (Recommended for Holds):**
  1. Left Sidebar -> **`Checkout / Borrow`** (`/cashier/checkout`).
  2. Click **`Open Camera Scanner`** (top-right / scanner bar) and point camera at Customer's QR pass (`SCAN-BAY-XXXXXX`), **or** type/paste `SCAN-BAY-XXXXXX`, Book Accession `#`, or Patron Library Card into the quick lookup input.
  3. When a staged reservation (`SCAN-BAY-XXXXXX`) is detected, the **`Hold Handover & 4-Digit PIN Verification`** modal opens:
     - Enter the **4-digit security code** from the Customer's pickup slip.
     - Click **`Verify & Confirm Handover`** (or `Verify & Stage Hold` from the matched patron holds card).
     - System auto-populates **Step 1** (Patron) and **Step 2** (Staged Book Copy).
- **Path B — Manual Walk-In Checkout (No Prior Online Reservation) or Mixed Staging:**
  1. **Step 1: `User Identification & Eligibility`**
     - Scan Customer's Library Card, search by name/email/card number, or click **`Browse Patrons`**.
     - Verify standing shows **`Active • Good Standing`** (if `Suspended • Inactive`, checkout is blocked).
  2. **Step 2: `Book Asset QR & Accession Staging`**
     - Scan book copy QR/barcode/ISBN, enter accession # (e.g., `KLS-0001-C1`), or pick from catalog search to add physical volumes to the staging list.
     - Verify `availableCopies > 0` (books with `0` stack copies show a red alert and block checkout).
- **Step 3 — Loan Policy & Commit (Both Paths):**
  1. Under **Step 3: `Loan Policy & Dynamic Due Date Calculation`**:
     - Choose the loan policy duration (e.g., standard 14-day Student / 28-day / 60-day tier rule or custom supervisor-authorized return date).
     - Review the live **Dynamic Due Date Callout** and right-hand **`Checkout Summary`** card (**User Custodian**, **Library Card**, **Physical Volumes**, **Calculated Due**, **Status: Ready to Issue**).
  2. Click the green **`Complete Checkout & Print Pass`** button.
- **What happens in the system:**
  - Executes checkout (`POST /api/borrowings/checkout`), decrements `AvailableCopies`, marks selected `BookCopy` as `Borrowed`, creates `Active` `BorrowTransaction` (`KP-TXN-...`), marks any matching `StagedInLocker` reservation as `Fulfilled`, and generates an official Checkout / Return Pass (`RET-BAY-XXXXXX`).
- **Who acts next:** **Customer** leaves with the physical book(s).

---

### Phase 5 — Active Loan Custody, Renewals, Overdue Escalation & Admin Overrides
- **Customer Actions (`/customer/borrowings`):**
  - View active loans, elapsed progress bar (`green -> amber -> red`), and exact **Due Date**.
  - **Need more time (before or at due):** Click **`Request 7-Day Renewal`** (extends due date by `+7` days, up to **`2` renewals max** unless Admin overrides).
  - **Preparing to return:** Click **`Track Timeline`**, **`View Return Pass`** (shows scannable `RET-BAY-XXXXXX` QR code), or **`Download Return Slip`** (`Katipuneros_OFFICIAL_RETURN_PASS_*.png`).
- **Behind Schedule (`Overdue`) Escalation — Cashier (`/cashier/overdue-fines`):**
  - Once `UtcNow > DueDate` past grace period, loan turns **`Overdue`** and accrues daily fines (`₱15.00/day` default, capped at `₱500.00`).
  - Left Sidebar -> **`Overdue & Fines`** (`/cashier/overdue-fines`) lets Cashier filter delinquent loans, send **Remind** notices, or collect/waive settled fines.
- **Admin Supervision & Overrides (`/admin/borrowings`):**
  - Left Sidebar -> **Circulation -> Borrowings** (`/admin/borrowings`):
    - View live loans across all patrons and cashiers.
    - Click **`Extend (+14d)`** (`Force Renew`) on any loan row.
    - Use **Card 2: `Manual Loan Override & On-the-Fly Extension`** (`New Circulation Loan Override`) -> enter **Patron Library ID**, **Book Volume Barcode**, select **Extension Interval** (`Standard +7 Days Academic Grace`, `Extended +14 Days Exam Period`, `Faculty Capstone Override (+90 Days)`), enter **Supervisor Justification**, and submit override -> overrides caps and prints override receipt.
    - Click **`Export CSV / Excel`** for authenticated CSV/XLSX roster export.

---

### Phase 6 — Returning Books (Ahead, On Time, or Behind Schedule) & Fine Settlement
- **Who:** Customer walks in with physical book(s) (and optional Return Slip); **Cashier** checks book in (`Returns` terminal).
- **Where Cashier clicks (`/cashier/returns`):**
  1. Left Sidebar -> **`Returns`** (`/cashier/returns`).
  2. Choose one of the **3 Intake Tabs** to locate the active loan:
     - **`Option 1: BY SCAN (Live Camera)`:** Click **`Open Camera Scanner`** and scan the Customer's Return Slip QR (`RET-BAY-XXXXXX`) or book asset code. *(Note: scanning an un-checked-out `SCAN-BAY-XXXXXX` Pickup Slip alerts the Cashier to complete Checkout first.)*
     - **`Option 2: BY INPUT (Written Slip)`:** Type `RET-BAY-XXXXXX` or `KP-TXN-...` transaction code directly.
     - **`Option 3: BY SLIP IMAGE / ROSTER`:** Upload the Customer's **`Katipuneros_OFFICIAL_RETURN_PASS_*.png`** image (decoded via `jsQR`) or pick the loan directly from the active roster table/cards below.
  3. **Inspect Physical Condition:** Select one of the 4 condition buttons:
     - **`Good`** (`₱0.00` condition fee — *"Returned in good condition"*)
     - **`Minor Wear`** (`+₱50.00` minor wear surcharge)
     - **`Damaged`** (`+BindingRepairTariff`, default `₱280.00`)
     - **`Lost`** (`+Replacement + LostBookAdministrativeFee`, default `₱1,300 + ₱150 = ₱1,450.00`)
     - Optionally enter `Condition Notes` and toggle after-hours drop-slot 24h courtesy waiver if applicable (`daysOverdue <= 1`).
  4. Click **Finalize / Process Return** -> Review calculated **Base Overdue Fine + Condition Surcharge**:
     - `BorrowTransaction` transitions to **`Returned`**.
     - `AvailableCopies` increments (for returned physical copies; Lost/Damaged handled per copy condition status).
     - System opens the **Return Receipt Modal** -> click **`Print Slip`** to print/archive the receipt.
- **Settling or Waiving Fines (`/cashier/returns` or `/cashier/overdue-fines`):**
  - **Collect Payment:** Select the unpaid fine / overdue loan -> click **Collect / Settle Fine** (`Cash` method triggers receipt + `Collected Today` register KPI update).
  - **Waive Fine:** Select loan -> open Waive modal -> enter supervisor justification (e.g., academic/medical/typhoon waiver) -> confirm waiver (`Status = Waived`).
- **Admin Post-Return Audit & Bulk Check-In (`/admin/returns`, `/admin/reports`, `/admin/audit-logs`):**
  - Left Sidebar -> **Circulation -> Returns** (`/admin/returns`): Filter by `All`, `On-Time`, `Late`, `Damaged`, or **`Courtesy Waived`**, inspect unsettled delinquency counts, run **`Batch Mark Returned & Check In`** for bulk desk batches, or click **`Export CSV / Excel`** (`returns_export.csv` / `.xlsx`).
  - Left Sidebar -> **Intelligence -> Analytics** (`/admin/analytics`) & **Reports** (`/admin/reports`): Inspect turnaround, fee recovery, and collection utilization dossiers.
  - Left Sidebar -> **System & Security -> Audit Logs** (`/admin/audit-logs`): Verify every checkout, renewal, return, fine settlement, and admin override recorded in the SHA-256 hash-chained ledger.

---

## 4. Quick Role Responsibility Cheat Sheet

| Stage | Status | Customer Action | Cashier Action | Admin Action |
|---|---|---|---|---|
| **0. Setup** | Ready in Catalog | Browse `/customer/catalog` | Check `/cashier/book-availability` | Add Books/Copies (`/admin/books`, `/admin/inventory`), set rules (`/admin/settings`) |
| **1. Reserve** | `Pending` | Click **`Reserve Book`** | See badge on **`Pending Reservations`** | Monitor queue on `/admin/reservations` |
| **2. Triage** | `StagedInLocker` or `Cancelled` | Wait for notification / check `/customer/reservations` | Click **`Approve`** (`Approve Selected`) or **Decline** | Override status, assign bay, batch-stage, notify patron |
| **3. Slip Ready** | `StagedInLocker` | Open QR (`SCAN-BAY-XXXXXX`) + 4-digit PIN, click **`Download Handover Slip`** | Click row **`Checkout`** shortcut or wait at `/cashier/checkout` | Audit hold queue SLA |
| **4. Loan Issue** | `Active` | Walk out with physical volume | Scan QR/Patron/Book -> Verify 4-digit PIN -> Stage Policy -> **`Complete Checkout & Print Pass`** | Perform **`Manual Loan Override`** (`/admin/borrowings`) if custom exception needed |
| **5. Custody / Late** | `Active` / `Overdue` | **`Request 7-Day Renewal`** (max 2) or **`View Return Pass`** / **`Download Return Slip`** | Track delinquencies & send reminders on `/cashier/overdue-fines` | Click **`Extend (+14d)`** / `Force Renew` on `/admin/borrowings` |
| **6. Return & Pay** | `Returned` (`Settled` / `Waived`) | Present book + Return Slip (`RET-BAY-XXXXXX`) & pay/clear fine | `/cashier/returns` (**Option 1 Scan / 2 Input / 3 Image/Roster**) -> Condition check -> **`Print Slip`** -> Settle/Waive fine | Review **`Returns`** (`/admin/returns`), run **`Bulk Check-In`**, export CSV/XLSX, inspect **`Audit Logs`** |
