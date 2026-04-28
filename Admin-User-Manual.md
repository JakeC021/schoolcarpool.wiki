  # Admin User Manual

  This manual covers the SchoolPool Admin Console — the staff-only portal used to manage the platform, users, and content.

  ---

  ## Contents

  1. [Roles & access levels](#1-roles--access-levels)
  2. [Signing in](#2-signing-in)
  3. [Dashboard](#3-dashboard)
  4. [Users](#4-users)
  5. [System settings](#5-system-settings)
  6. [Email templates](#6-email-templates)
  7. [Agreements](#7-agreements)
  8. [Team management](#8-team-management)
  9. [Audit log](#9-audit-log)

  ---

  ## 1. Roles & access levels

  The admin console has three staff roles. Navigation items are shown or hidden based on the signed-in user's role.

  | Role | Access |
  |---|---|
  | **Admin** | Full access — all sections including system settings and team management |
  | **Manager** | Dashboard, Users, Agreements, Email Templates, System Settings, Audit Log |
  | **Analyst** | Dashboard only (read-only analytics) |

  ---

  ## 2. Signing in

  Navigate to `/admin/login`. Enter your staff email and password.

  ### First login — forced password change
  When a new staff account is created, a temporary 6-digit password is generated. On your first sign-in you are required to
  set a new password before you can access any other page. Choose a strong password of at least 8 characters.

  ### Forgot your password?
  Contact another Admin on your team to reset your password via the Team page.

  ---

  ## 3. Dashboard

  The dashboard gives a live overview of platform activity.

  ### Stat cards
  | Card | Description |
  |---|---|
  | Registered families | Total parent accounts in good standing |
  | Pending requests | Open ride requests waiting for a driver |
  | Trips completed | Total completed trips since launch |
  | Total ride requests | All requests ever posted |

  Click any stat card to jump to the relevant section.

  ### Activity feed
  A chronological log of recent platform events — new registrations, ride postings, bookings, completions, and status
  changes. Click **Load more** to see older entries.

  ---

  ## 4. Users

  The Users section lists all registered parent accounts.

  ### Searching and filtering
  Use the search bar to find a user by name or email. Use the status filter to show only users with a specific standing (Good
   / Warned / Suspended / Banned).

  ### Viewing a family profile
  Click a user's name to open their full profile — personal details, children, addresses, vehicles, ride history, and any
  previous status changes.

  ### Managing account status
  Select one or more users using the checkboxes, then choose an action from the toolbar:

  | Action | Result |
  |---|---|
  | **Warn** | Issues a formal warning. User retains full access. An email is sent automatically. |
  | **Suspend** | Temporarily blocks access. Set the number of days. An email is sent automatically. |
  | **Ban** | Permanently removes access. An email is sent automatically. |
  | **Reinstate** | Returns the account to Good standing. Use to lift a suspension or ban. |

  All status changes are recorded in the Audit Log.

  ---

  ## 5. System settings

  System settings control platform-wide configuration. Only Admins and Managers can access this section.

  ### School identity
  | Field | Description |
  |---|---|
  | School email domain | Used to validate that children's school email addresses are genuine |
  | School name | Displayed throughout the parent app and in emails |
  | Admin contact email | Shown to parents as the point of contact for issues |
  | School website | Linked in the parent app |
  | School logo | Upload a JPG, PNG, GIF, WebP, or SVG (max 4 MB). Shown in the parent app header and login screen. |

  > Changes to this section take effect when you click **Save school settings**.

  ### Request window
  | Field | Description |
  |---|---|
  | School timezone | Used to enforce the nightly ride request cutoff |
  | Cutoff hour | The hour (24h format, 18–23) after which new requests are blocked for the following day. Default is 21 (9
  pm). |

  > Changes to this section take effect when you click **Save cutoff**.

  ---

  ## 6. Email templates

  SchoolPool sends automated emails for six events. Each template is fully editable.

  | Template | When it is sent |
  |---|---|
  | Welcome | When a parent completes registration |
  | Password reset | When a parent requests a password reset |
  | Booking confirmed — driver | When a driver confirms a passenger's request |
  | Booking confirmed — passenger | When the passenger's booking is confirmed by a driver |
  | No-show notice | When a driver marks a passenger as a no-show |
  | Account status | When a parent's account standing changes |

  ### Editing a template
  1. Click the template name to expand it.
  2. Edit the **Subject** and **Body** fields. Use the listed merge tags (e.g. `{{name}}`, `{{reset_url}}`) to insert dynamic
   values.
  3. Click **Save**.

  ### Resetting to default
  Click **Reset to default** on any template to restore the original built-in content.

  ---

  ## 7. Agreements

  The Agreements section lets you edit the legal and community texts that parents must accept during registration.

  | Agreement | Description |
  |---|---|
  | Terms of Service | Platform terms |
  | Privacy Policy | How personal data is handled |
  | Community Pledge | Expected community behaviour |
  | Driver agreement | Obligations for parents who drive |
  | Passenger agreement | Obligations for parents who request rides |

  Edit the text directly in the editor and click **Save agreements**. Updated texts apply to all new registrations. Existing
  accepted agreements are not retroactively changed.

  ---

  ## 8. Team management

  The Team section is available to Admins only.

  ### Adding a staff member
  1. Click **Add staff member**.
  2. Enter their name, email address, and select a role.
  3. Click **Create**. A 6-digit temporary password is generated and displayed once — copy it and share it with the new staff
   member securely. They will be prompted to change it on first login.

  ### Changing a role
  Click the role badge next to a staff member's name and select the new role from the dropdown.

  ### Resetting a password
  Click the **⋯** menu next to a staff member and select **Reset password**. A new 6-digit temporary password is generated
  and displayed. The staff member must change it on next login.

  ### Removing a staff member
  Click the **⋯** menu and select **Remove**. This immediately revokes their access. The action is recorded in the Audit Log.

  ---

  ## 9. Audit log

  The Audit Log is a tamper-evident record of all admin actions taken on the platform.

  Each entry records:
  - Date and time
  - Staff member who performed the action
  - Action type (e.g. status change, template edit, staff added)
  - Details (e.g. which user was affected, previous and new values)

  ### Filtering
  Filter by date range, action type, or staff member using the controls at the top.

  ### Exporting
  Click **Export CSV** to download the full filtered log as a spreadsheet. Useful for compliance or safeguarding reviews.

  ---

  *The Admin Console is for authorised school staff only. All actions are logged and auditable.*
