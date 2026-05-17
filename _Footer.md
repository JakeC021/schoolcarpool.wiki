# SchoolPool — Tester Manual

**App:** SchoolPool  
**School:** Sentinel Secondary School  
**Parent portal:** `https://sentinelsc.schoolpool.ca/`  
**Admin portal:** `https://sentinelsc.schoolpool.ca//admin`  
**Last updated:** 2026-05-17

---

## Table of Contents

1. [Test Environment Setup](#1-test-environment-setup)
2. [Test Accounts](#2-test-accounts)
3. [Parent Portal](#3-parent-portal)
   - 3.1 [Register](#31-register)
   - 3.2 [Login](#32-login)
   - 3.3 [Forgot Password](#33-forgot-password)
   - 3.4 [Dashboard](#34-dashboard)
   - 3.5 [Post a Ride Request (Passenger)](#35-post-a-ride-request-passenger)
   - 3.6 [Ride Board (Driver)](#36-ride-board-driver)
   - 3.7 [Active Trip](#37-active-trip)
   - 3.8 [My Trips](#38-my-trips)
   - 3.9 [Profile](#39-profile)
   - 3.10 [Cancel a Ride](#310-cancel-a-ride)
   - 3.11 [Account Status Screens](#311-account-status-screens)
4. [Admin Portal](#4-admin-portal)
   - 4.1 [Login](#41-login)
   - 4.2 [Dashboard](#42-dashboard)
   - 4.3 [Users](#43-users)
   - 4.4 [Team](#44-team)
   - 4.5 [System Settings](#45-system-settings)
   - 4.6 [Email Templates](#46-email-templates)
   - 4.7 [Agreements](#47-agreements)
   - 4.8 [Audit Log](#48-audit-log)
5. [End-to-End Scenarios](#5-end-to-end-scenarios)
6. [What to Report](#6-what-to-report)

---

## 1. Test Environment Setup

### Prerequisites
- The backend and database must be running before you start.
- Use **two separate browsers** (e.g., Chrome + Firefox) or two separate Chrome profiles to simulate two different parent accounts simultaneously. Do not share the same browser window/tab between accounts — this can cause session conflicts.

### Starting the app
1. Open a terminal in the project folder.
2. Run the backend:
   ```
   cd backend && ./start-dev.sh
   ```
3. Open a second terminal and run the frontend:
   ```
   cd frontend && npm run dev
   ```
4. Open `https://sentinelsc.schoolpool.ca/` in your browser.

> **Note:** The request cutoff window is currently set to **11 pm**. Ride requests can only be posted before 11 pm. If you are testing outside this window, adjust the cutoff hour in Admin → System Settings first.

[SCREENSHOT: Browser showing  https://sentinelsc.schoolpool.ca/ home/landing screen]

---

## 2. Test Accounts

### Parent accounts (pre-seeded)
| Name | Email | Password |
|------|-------|----------|
| testparent | testparent@test.com | *(use the password you registered with)* |
| test1 | test1@test.com | *(use the password you registered with)* |

> If accounts don't exist yet, follow Section 3.1 to register them.

### Admin account
| Email | Password | Role |
|-------|----------|------|
| admin@test.com | admintest | admin |

> Login at `https://sentinelsc.schoolpool.ca//admin`

---

## 3. Parent Portal

---

### 3.1 Register

**Purpose:** Create a new parent account through the 4-step registration flow.

#### Steps

**Step 1 — Agreements**

1. Go to `https://sentinelsc.schoolpool.ca/`.
2. Tap **Get started** or **Create account**.
3. You are shown the passenger agreement. Read it and tap **I agree — continue**.

[SCREENSHOT: Step 1 — Agreements screen with "I agree" button]

**Step 2 — Your details**

4. Fill in:
   - **Full name** — e.g. `Test Parent`
   - **Email** — e.g. `testparent@test.com`
   - **Password** — at least 8 characters
   - **Confirm password**
5. Tap **Continue**.

[SCREENSHOT: Step 2 — Personal details form filled in]

**Step 3 — Your children**

6. Fill in your child's details:
   - **Child's name** — e.g. `Alex`
   - **School email** — must end in `@edu.sd45.bc.ca` (e.g. `alex@edu.sd45.bc.ca`)
7. Tap **Add child**. The child appears in the list.
8. Tap **Continue** (you can add more children if needed).

[SCREENSHOT: Step 3 — Child added, showing in list before continuing]

**Step 4 — Your address**

9. Fill in your home address:
   - **Label** — e.g. `Home`
   - **Street address** — e.g. `123 Main St`
   - **Postal code** — e.g. `V8R 1A1`
10. Check **Set as default pickup** if desired.
11. Tap **Save and finish**.

[SCREENSHOT: Step 4 — Address form filled in]

**Expected result:** You are redirected to the Dashboard. A welcome greeting appears with your name.

[SCREENSHOT: Dashboard after successful registration]

#### Edge cases to test
- [ ] Try submitting Step 2 with mismatched passwords → should show error
- [ ] Try a school email without the correct domain → should show a warning
- [ ] Try to skip adding a child → should not allow proceeding
- [ ] Try registering with an email already in use → should show error

---

### 3.2 Login

**Purpose:** Log in to an existing parent account.

#### Steps

1. Go to `https://sentinelsc.schoolpool.ca//login`.
2. Enter your email and password.
3. Tap **Sign in**.

[SCREENSHOT: Login screen]

**Expected result:** Redirected to the Dashboard.

#### Edge cases to test
- [ ] Wrong password → should show "Incorrect email or password" without redirecting
- [ ] Non-existent email → same error
- [ ] Banned account → should show a specific error message, not redirect to dashboard

---

### 3.3 Forgot Password

**Purpose:** Reset a forgotten password via email.

#### Steps

1. On the login screen, tap **Forgot password?**.
2. Enter your registered email address.
3. Tap **Send reset link**.
4. Check your email inbox for a reset link.
5. Click the link — you are taken to the reset password screen.
6. Enter a new password and confirm it.
7. Tap **Reset password**.

[SCREENSHOT: Forgot password screen with email field]

[SCREENSHOT: Reset password screen with new password fields]

**Expected result:** Password is updated. You are redirected to login.

#### Edge cases to test
- [ ] Enter an email that is not registered → should show a generic success message (don't reveal if email exists)
- [ ] Try to use the reset link a second time → should show "link expired or already used"

---

### 3.4 Dashboard

**Purpose:** Verify the main dashboard loads correctly and shows the right information.

#### Steps

1. Log in as any parent.
2. Observe the dashboard.

[SCREENSHOT: Full dashboard view — school banner, greeting, action buttons, community section]

**Expected result:**
- School name (Sentinel Secondary School) appears in the green banner at the top.
- Greeting shows "Good morning/afternoon/evening, [First name]".
- Two action buttons visible: **I'm driving today** and **I need a ride**.
- No active requests shown (if none exist).
- "From the school community" section visible at the bottom.

#### Edge cases to test
- [ ] Log in as a **warned** account → should show an amber warning banner at the top
- [ ] Log in as a **suspended** account → should redirect to `/account/suspended` immediately
- [ ] Log in as a **banned** account → should redirect to `/account/banned` immediately

---

### 3.5 Post a Ride Request (Passenger)

**Purpose:** Post a ride request as a passenger needing a lift to or from school.

> **Prerequisite:** The request cutoff window must be open (before 11 pm, or adjust in Admin settings).

#### Steps

1. From the Dashboard, tap **I need a ride**.
2. If this is your first time, an agreement modal appears — read it and tap **I agree**.

[SCREENSHOT: Passenger agreement modal]

3. Select the direction:
   - **Morning** (to school) — default time 07:40
   - **Afternoon** (from school) — default time 15:15

[SCREENSHOT: Post ride form — direction selector]

4. Set the **date** (tomorrow's date by default).
5. Adjust the **preferred time** if needed.
6. Select a **child** from your list. If no children appear, tap **+ Add child** to add one inline.
7. Select a **pickup address**. If none appear, tap **+ Add address** to add one inline.
8. Confirm the request window banner shows green (window is open).
9. Tap **Post request**.

[SCREENSHOT: Post ride form — all fields filled in, ready to post]

**Expected result:** You are taken to the "Request posted" confirmation screen.

[SCREENSHOT: Request posted success screen]

10. Go back to Dashboard — the request should appear under **My active requests** with a **Pending** badge.

[SCREENSHOT: Dashboard showing pending ride request card]

#### Edge cases to test
- [ ] Try posting after the cutoff hour → **Post request** button should be disabled and a "window closed" message shown
- [ ] Try posting two requests for the same child → should show "An active request already exists for this child"
- [ ] Post a request, then try to go to the Board as a driver → should be blocked
- [ ] Try posting with no address selected → should show "Please select a pickup address"

---

### 3.6 Ride Board (Driver)

**Purpose:** Browse available ride requests as a driver and confirm a booking.

> **Prerequisite:** Use a **different account** (second browser/profile) than the one that posted the request. The driver account must have at least one vehicle saved in Profile.

#### Steps

1. Log in as the **driver** account (e.g. `testparent@test.com`).
2. From the Dashboard, tap **I'm driving today**.
3. If this is your first time driving, a driver agreement modal appears — tap **I agree**.

[SCREENSHOT: Driver agreement modal]

4. The board shows available pending requests. Select **Morning** or **Afternoon** tab as needed.

[SCREENSHOT: Board showing a pending ride request card]

5. Tap **Offer a ride →** on a request.
6. A confirmation modal appears showing:
   - Pickup postal code
   - Number of seats needed
   - Your vehicle details

[SCREENSHOT: Confirm booking modal]

7. Select your vehicle (or add one via Profile first).
8. Tap **Confirm — I'll pick them up**.

**Expected result:** You are taken to the "Driver confirmed" screen, showing trip details.

[SCREENSHOT: Driver confirmed screen]

#### Edge cases to test
- [ ] Go to the Board while you have an active ride request → should show a "You have an active ride request" block screen
- [ ] Try to confirm a booking without any vehicles saved → should prompt you to add one
- [ ] Confirm a booking, then try to confirm another → should be blocked ("You already have a confirmed trip")

---

### 3.7 Active Trip

**Purpose:** Driver manages the trip lifecycle from confirmed → in progress → completed.

#### Steps (Driver)

1. After confirming a booking, go to the Dashboard.
2. A green **Confirmed trip** banner appears. Tap it or tap **Begin Trip**.

[SCREENSHOT: Dashboard showing confirmed trip banner]

3. You are on the Active Trip screen. Tap **Begin Trip** to mark the trip as started.

[SCREENSHOT: Active trip screen — Begin Trip button]

4. The status updates to **In progress**.
5. Once the passenger has been dropped off, tap **Trip Done**.

[SCREENSHOT: Active trip screen — Trip Done button]

**Expected result:** You are taken to the Trip Done screen. Points are awarded (driver gets +10 pts).

[SCREENSHOT: Trip Done confirmation screen]

#### Steps (Passenger — checking their side)

While the driver is managing the trip, switch to the **passenger** account and check:

1. Dashboard → the request card now shows **Driver found ✓** badge.

[SCREENSHOT: Passenger dashboard — Driver found badge on request card]

2. After the driver completes the trip, the passenger's My Trips shows the trip as **Completed**.

[SCREENSHOT: Passenger My Trips — completed trip]

#### Edge cases to test
- [ ] Only the driver should see the **Begin Trip** / **Trip Done** buttons
- [ ] Passenger cannot begin or complete a trip
- [ ] After completion, check that both driver and passenger appear in the Past section of My Trips
- [ ] After completion, verify the ride request no longer shows as active/confirmed on the passenger's dashboard

---

### 3.8 My Trips

**Purpose:** Verify all trips (active and past) display correctly.

#### Steps

1. Log in as any parent with trip history.
2. Tap **My trips** in the bottom navigation.

[SCREENSHOT: My Trips page — Upcoming and Past sections]

**Expected result:**
- **Upcoming** section shows:
  - Active ride requests (pending or confirmed) — labelled as Passenger
  - Confirmed bookings (where you're the driver) — labelled "Confirmed — you're driving"
- **Past** section shows:
  - Completed trips (passenger and driver)
  - Cancelled and expired requests

3. Tap any past trip → a detail panel slides up showing trip date, time, role, points earned, and other party name.

[SCREENSHOT: Trip detail panel slid up from bottom]

#### Edge cases to test
- [ ] A completed trip should appear only **once** — not both as a confirmed request AND a completed booking
- [ ] Cancelled requests should appear in the Past section with a **Cancelled** badge
- [ ] Expired requests should appear in the Past section with an **Expired** badge

---

### 3.9 Profile

**Purpose:** Manage personal info, children, addresses, and vehicles.

#### Steps

1. Tap the avatar icon (top right of Dashboard) to go to Profile.

[SCREENSHOT: Profile page — overview]

**Personal info**
2. Tap **Edit** next to your name or email.
3. Make a change and save it.

[SCREENSHOT: Edit personal info section]

**Children**
4. Tap **Add child** and fill in a name and school email.
5. Verify the child appears in the list.

[SCREENSHOT: Children section with a child added]

**Addresses**
6. Tap **Add address**, fill in details, and save.
7. Tap the star icon on an address to set it as default.

[SCREENSHOT: Saved addresses section]

**Vehicles**
8. Tap **Add vehicle** and fill in make, colour, plate, and number of seats.
9. Verify it appears in the list.

[SCREENSHOT: Vehicles section with a vehicle added]

**Driver ID code**
10. If you have driven at least once, a 4-digit Driver ID code appears on the profile. Passengers use this to verify their driver.

[SCREENSHOT: Driver ID code section]

#### Edge cases to test
- [ ] Try adding a child with an email from the wrong school domain → should warn but allow saving
- [ ] Try deleting the only child → should be blocked ("You must have at least one child")
- [ ] Setting a new default address should un-default the previous one

---

### 3.10 Cancel a Ride

**Purpose:** Cancel a pending ride request or a confirmed booking.

#### Cancel a pending request

1. From the Dashboard or My Trips, find a **Pending** ride request.
2. Tap **Cancel**.
3. On the cancellation screen, select a reason.
4. Tap **Confirm cancellation**.

[SCREENSHOT: Cancel ride — reason selection screen]

**Expected result:** Request status changes to **Cancelled** and moves to Past in My Trips.

#### Cancel a confirmed booking (passenger cancels)

1. From My Trips, find a **Confirmed** ride request (driver found).
2. Tap **Cancel booking**.
3. Select a reason and confirm.

**Expected result:**
- The booking is cancelled.
- The ride request is returned to **Pending** on the board (another driver can pick it up).
- The original driver receives a notification email.

#### Edge cases to test
- [ ] Cancel reason must be selected — cannot submit with no reason
- [ ] After cancellation, the request should not appear in the active section

---

### 3.11 Account Status Screens

**Purpose:** Verify the correct screen appears for warned, suspended, and banned accounts.

These can be triggered from the Admin portal (see Section 4.3).

| Status | URL | Trigger |
|--------|-----|---------|
| Warned | `/account/warning` | Admin issues a warning |
| Suspended | `/account/suspended` | Admin suspends account |
| Banned | `/account/banned` | Admin bans account |

[SCREENSHOT: Account warning screen]

[SCREENSHOT: Account suspended screen]

[SCREENSHOT: Account banned screen]

**Expected result for each:**
- Warned: amber banner on dashboard and a detail screen at `/account/warning`
- Suspended: immediate redirect to `/account/suspended` — cannot use the app
- Banned: immediate redirect to `/account/banned` — cannot use the app

---

## 4. Admin Portal

---

### 4.1 Login

**Purpose:** Log in to the admin portal with staff credentials.

#### Steps

1. Go to `https://sentinelsc.schoolpool.ca//admin`.
2. Enter `admin@test.com` and `admintest`.
3. Tap **Sign in**.

[SCREENSHOT: Admin login screen]

**Expected result:** Redirected to the Admin Dashboard.

> If a staff account has `must_change_password = true` (new staff accounts created by admin), they will be forced to set a new password before proceeding.

[SCREENSHOT: Forced password change screen]

#### Edge cases to test
- [ ] Wrong credentials → should show error, no redirect
- [ ] A parent account's credentials should NOT work here (separate auth systems)

---

### 4.2 Dashboard

**Purpose:** Verify stat cards and activity feed load correctly.

#### Steps

1. After logging in, the Admin Dashboard loads automatically.

[SCREENSHOT: Admin dashboard — full view with stat cards and activity feed]

**Expected result:**
- Stat cards show: Total users, Active requests, Trips completed, Flagged users
- Recent activity feed lists recent app events (logins, bookings, cancellations, etc.)

---

### 4.3 Users

**Purpose:** View all parent accounts and manage their account status.

#### Steps

1. Click **Users** in the left navigation.
2. The full list of parent accounts appears.

[SCREENSHOT: Users list — all parents]

3. Click on a user to open their detail panel.

[SCREENSHOT: User detail panel — showing status, children, trips]

**Warn a user:**
4. With a user's panel open, click **Warn**.
5. Confirm the action.

**Expected result:** User's status changes to `warned`. They see a warning banner next time they log in.

**Suspend a user:**
6. Click **Suspend**.

**Expected result:** User is immediately redirected to `/account/suspended` and cannot use the app.

**Ban a user:**
7. Click **Ban**.

**Expected result:** User cannot log in at all. Login shows a "permanently closed" error.

**Reinstate a user:**
8. Click **Reinstate** on a warned/suspended/banned user.

**Expected result:** User status returns to `good`. They can use the app normally again.

[SCREENSHOT: Status action buttons — Warn, Suspend, Ban, Reinstate]

#### Edge cases to test
- [ ] Warn → Suspend → Ban in sequence — each step should work
- [ ] Reinstate from banned → user can log in again
- [ ] A suspended user who tries to use the app mid-session should be redirected immediately

---

### 4.4 Team

**Purpose:** Manage staff accounts (create, change role, remove).

#### Steps

1. Click **Team** in the left navigation.
2. Existing staff accounts are listed with their roles.

[SCREENSHOT: Team page — staff list]

**Create a new staff member:**
3. Click **Add staff member**.
4. Fill in name, email, and select a role:
   - **Admin** — full access
   - **Moderator** — can see Dashboard, Users, and Audit Log
   - **Analyst** — can see Dashboard only
5. Click **Create**.

[SCREENSHOT: Add staff member form]

**Expected result:** A new account is created with an auto-generated 6-digit temporary password shown on screen. The staff member must change it on first login.

[SCREENSHOT: New staff account created — showing temporary password]

**Change a staff member's role:**
6. Click the role dropdown next to a staff member and select a new role.

**Remove a staff member:**
7. Click **Remove** next to a staff member and confirm.

#### Edge cases to test
- [ ] A **Moderator** logging in should only see Dashboard, Users, and Audit Log in the navigation
- [ ] An **Analyst** logging in should only see the Dashboard
- [ ] Removing a staff member should prevent their login immediately

---

### 4.5 System Settings

**Purpose:** Configure school-wide settings.

#### Steps

1. Click **System Settings** in the left navigation.

[SCREENSHOT: System Settings page]

2. The following settings are editable:
   - **School name** — displayed in the parent portal header
   - **School email domain** — used to validate children's school emails
   - **Request cutoff hour** — hour of the day (0–23) after which new ride requests are blocked

3. Make a change (e.g. change the cutoff hour to `21` for testing).
4. Click **Save**.

**Expected result:** Changes take effect immediately. Go to the parent portal and verify the school name in the Dashboard header has updated.

#### Edge cases to test
- [ ] Change the cutoff hour to a past hour (e.g. `8` am) → try posting a ride request in the parent portal — should be blocked
- [ ] Change the school name → verify it appears in the parent portal header

---

### 4.6 Email Templates

**Purpose:** View and edit the email templates used for notifications.

#### Steps

1. Click **Email Templates** in the left navigation.
2. Six template types are listed:
   - Booking confirmed (driver)
   - Booking confirmed (passenger)
   - Booking cancelled
   - No-show recorded
   - Password reset
   - Account warning

[SCREENSHOT: Email Templates list]

3. Click a template to edit its subject and body.
4. Use the available placeholder variables shown (e.g. `{driver_name}`, `{trip_date}`).
5. Click **Save**.

[SCREENSHOT: Email template editor]

**Expected result:** The updated template is used the next time that notification is triggered.

#### Edge cases to test
- [ ] Save a template, trigger the matching event (e.g. complete a booking), and verify the email content reflects the changes

---

### 4.7 Agreements

**Purpose:** Edit the driver and passenger agreements shown to parents on first use.

#### Steps

1. Click **Agreements** in the left navigation.
2. Two tabs are available: **Passenger agreement** and **Driver agreement**.

[SCREENSHOT: Agreements page — Passenger tab]

3. Edit the text of either agreement.
4. Click **Save**.

**Expected result:** The updated agreement appears the next time a new user registers or a user opens the agreement modal for the first time.

---

### 4.8 Audit Log

**Purpose:** Review a full log of all actions taken in the app.

#### Steps

1. Click **Audit Log** in the left navigation.

[SCREENSHOT: Audit Log page — list of events]

2. Events are listed in reverse chronological order.
3. Each entry shows: timestamp, event type, actor name, and details.

**Expected result:** All significant app events are recorded — logins, ride requests, bookings, cancellations, status changes, and admin actions.

#### Edge cases to test
- [ ] Perform an action in the parent portal (e.g. post a ride request) then check the audit log — the event should appear within seconds
- [ ] Admin actions (e.g. warn a user) should also appear in the log

---

## 5. End-to-End Scenarios

These scenarios test the full flow across both portals and two parent accounts.

> Use two separate browser profiles (User A and User B) for these tests.

---

### Scenario 1 — Full Ride Cycle

| Step | Who | Action |
|------|-----|--------|
| 1 | User A | Register or log in as a parent |
| 2 | User A | Post a morning ride request for their child |
| 3 | User B | Register or log in as a different parent |
| 4 | User B | Go to the Board, find User A's request, confirm the booking |
| 5 | User A | Dashboard shows "Driver found ✓" on their request |
| 6 | User B | Tap "Begin Trip" on the Active Trip screen |
| 7 | User B | Tap "Trip Done" to complete the trip |
| 8 | User A | My Trips shows the trip as Completed (Past section) |
| 9 | User B | My Trips shows the trip as Completed (Past section, as Driver) |
| 10 | Both | Check points have been awarded (+10 driver, +5 passenger) |

---

### Scenario 2 — Cancellation by Driver

| Step | Who | Action |
|------|-----|--------|
| 1 | User A | Post a ride request |
| 2 | User B | Confirm the booking (become driver) |
| 3 | User B | Cancel the booking from My Trips |
| 4 | User A | Check that User A's request has returned to Pending status |
| 5 | User A | Request is visible on the Board again for a new driver to claim |

---

### Scenario 3 — Admin Moderation

| Step | Who | Action |
|------|-----|--------|
| 1 | Admin | Log in to admin portal |
| 2 | User A | Log in to parent portal and keep the tab open |
| 3 | Admin | Go to Users, find User A, and click Suspend |
| 4 | User A | Try to use the parent portal — should be redirected to `/account/suspended` |
| 5 | Admin | Reinstate User A |
| 6 | User A | Log out and log back in — should access the Dashboard normally |

---

### Scenario 4 — No-show

| Step | Who | Action |
|------|-----|--------|
| 1 | User A | Post a ride request |
| 2 | User B | Confirm booking as driver |
| 3 | User B | On Active Trip, tap **Report no-show** (passenger didn't show up) |
| 4 | User A | Check that a no-show has been recorded on their account |
| 5 | Admin | Go to Users → check User A's no-show count has incremented |

---

## 6. What to Report

When you find an issue, please include the following in your bug report:

1. **Which account** — parent or admin, and the email used
2. **Which page/screen** — e.g. "Post Ride form" or "Admin → Users"
3. **Steps to reproduce** — numbered list of exactly what you did
4. **What you expected** — what should have happened
5. **What actually happened** — what did happen (include error messages exactly as shown)
6. **Screenshot** — if possible, attach a screenshot

### Known limitations (not bugs)
- Ride requests can only be posted before the configured cutoff hour. Adjust in Admin → System Settings during testing.
- Emails are sent via real Gmail SMTP — check spam if you don't see them.
- The "Driver ID code" only appears on a driver's profile after they have confirmed at least one booking.
- The Board only shows requests from **other** users — you cannot drive your own request.

---

*This document was generated for internal QA testing of SchoolPool v0.3.0.*
