# IAM-UEBA Dataset

Anonymized audit log from a production cloud IAM platform.

This file describes the released file: its columns, the `action` vocabulary and the token scheme.

**Deposit contents:** `events.csv` (the event log) and `README.md` (this file).

Each row is one security-relevant event: an authentication, a session-lifecycle transition, a
password-lifecycle step, a role/group/application assignment, a user-administration operation, a
configuration change, or a system notification.

- **Period:** 2021-09-08 → 2024-10-25.
- **Rows:** 2,184,272, across 17 columns.
- **Format:** single UTF-8 CSV, header row, `,` separated, ~228 MB.

---

## 2. Token scheme

All personal and identifying data is replaced by **typed tokens** of the form `<type:N>` (e.g.
`<user:5>`, `<session:2>`, `<ip:41>`), where `type` is the semantic class and `N` is a stable
per-value integer. The **same underlying value always maps to the same token** throughout the
file.

| token type | one token represents | appears in |
|------------|----------------------|------------|
| `user` | one user account | `actor`, `action_target` |
| `session` | one authenticated session | `session` |
| `ip` | one client network address | `geo_ip`, some `action_data` |
| `role` | one authorization role | `action_data` |
| `group` | one user group / collection | `action_data` |
| `app` | one registered application | `action_data` |
| `country` | one client country (geolocation) | `geo_country` |
| `city` | one client city (geolocation) | `geo_city` |

---

## 3. The event model

Every event is normalized into a **who-did-what-to-whom-on-what** shape across four columns:

| column | question | holds |
|--------|----------|-------|
| `actor` | **who** performed it | a user token, or the literal `system` |
| `action` | **what** happened | a verb from the closed 34-value vocabulary (Section 6) |
| `action_target` | **to whom** | the user token the action affects; **empty** when the action targets no-one or the actor themselves; the literal `unknown` when a subject existed but is not recoverable |
| `action_data` | **on what** | the secondary entity the action operates on — a role, group, application or IP token; empty for events that have none |

Three rules hold throughout the file, and a parser must account for all three:

1. **`action` never restates the other columns.** The verb encodes neither who acted, nor whom it
   affected, nor the type of object touched.
2. **Self-events carry no target.** Where the actor acts on their own account — `log_in`,
   `log_out`, `flag_session_mismatch`, `close_session` by the user, `exceed_session_limit`,
   `exceed_failed_password_limit` — `action_target` is blank, not missing.
3. **Scheduler events have `actor = system`.** The affected user is in `action_target`, never in
   `actor`.

---

## 4. `event_source` — the five channels

The entry point that produced the event. Closed set of five; the suffix encodes access mode
(`_portal` / `_console` = interactive UI, `_api` = programmatic, `_jobs` = scheduled automation).

| `event_source` | what it is |
|----------------|------------|
| `login_portal` | End-user OIDC login web UI. Interactive authentication and session events, and self-service password reset. |
| `provisioning_api` | External user-provisioning integration. Machine-to-machine account onboarding. |
| `service_api` | General REST API, used by both service/admin callers and end users for self-service. |
| `admin_console` | Interactive administrative back-office: user, role, group and configuration management. |
| `system_jobs` | Automated background scheduler. Time-triggered jobs only. |

---

## 5. Columns (in file order)

| # | column | type | description |
|---|--------|------|-------------|
| 1 | `event_id` | integer | Surrogate primary key. Not derived from any source identifier. |
| 2 | `timestamp` | ISO-8601 datetime | Event time, `YYYY-MM-DDTHH:MM:SS`. |
| 3 | `event_source` | categorical(5) | Channel that produced the event — Section 4. |
| 4 | `actor` | token / `system` | User who performed the event (`<user:N>`), or the literal `system`. |
| 5 | `session` | token | Session identifier (`<session:N>`); empty for events with no session context. |
| 6 | `action` | categorical(34) | Event verb — Section 6. |
| 7 | `action_target` | token / `unknown` | The user the action affects (`<user:N>`); **empty** for self-events and events with no subject; the literal `unknown` where a subject existed but is not recoverable. See Section 8. |
| 8 | `action_data` | token | The secondary entity a management action operates on — a role, group, application, or an IP. A single token of the matching type; empty for every other event. |
| 9 | `os_family` | categorical(6) | OS platform: `Windows`, `MacOS`, `iOS`, `Android`, `Linux`, `ChromeOS`. Android is its own family, not Linux. |
| 10 | `os_variant` | categorical | Device or distribution refinement under `os_family`: `iPhone`, `iPad`, `Ubuntu`. Empty where the family has no sub-label. |
| 11 | `os_version` | string | OS or distribution version (`10`, `17.5.1`, `10.15.7`, …). |
| 12 | `browser_family` | categorical | Browser family: `Chrome`, `Firefox`, `Safari`, `ChromeiOS`, `Microsoft Internet Explorer`, `Opera`, `MSEdge`. |
| 13 | `browser_version` | string | Browser version. |
| 14 | `is_mobile` | boolean | `true` / `false` device form-factor flag. |
| 15 | `geo_ip` | token | Client address (`<ip:N>`). |
| 16 | `geo_country` | token | Client country (`<country:N>`). |
| 17 | `geo_city` | token | Client city (`<city:N>`). |

---

## 6. `action` — the 34-value vocabulary

The complete closed vocabulary, grouped by function. **T** and **D** give the expected
`action_target` and `action_data` for that verb; `–` means the column is empty.

### Authentication & session

| action | meaning | T / D |
|--------|---------|-------|
| `log_in` | User authenticated successfully. | – / – |
| `log_out` | User explicitly ended their session. | – / – |
| `close_session` | A session was closed — by the user (target empty) **or** by an admin closing another user's session (target = that user). | – or user / – |
| `flag_session_mismatch` | A live session's client context diverged from what was established at login: a session-relocation or possible-hijack signal. May terminate the session. | – / – |
| `exceed_session_limit` | User hit the maximum concurrent-open-sessions limit. | – / – |
| `exceed_failed_password_limit` | User exceeded the allowed failed-password attempts. **There is no distinct login-failure verb** — this is the only way failed authentication surfaces in the log. | – / – |

### Password lifecycle

| action | meaning | T / D |
|--------|---------|-------|
| `notify_password_expiring` | Scheduler notified a user that their password will soon expire. `actor` is `system`. | user / – |
| `complete_password_reset` | A password reset was completed for the target user. | user / – |
| `request_password_reset` | A user requested a password reset. The subject is not recoverable, so `action_target` is `unknown`. | `unknown` / – |

### Authorization — role, group and application grants

| action | meaning | T / D |
|--------|---------|-------|
| `assign_role` | Grant a role to a user. | user / role |
| `unassign_role` | Revoke a role from a user. | user / role |
| `assign_group` | Add a user to a group. | user / group |
| `unassign_group` | Remove a user from a group. | user / group |
| `assign_app` | Grant an application to a user. | user / app |
| `unassign_app` | Revoke an application from a user. | user / app |

### User administration

| action | meaning | T / D |
|--------|---------|-------|
| `create_user` | New user account created. | user / – |
| `delete_user` | User account deleted. | user / – |
| `update_user` | User profile modified. May be the actor's own account. | user / – |
| `enable_user` | Disabled account re-enabled. Often by the scheduler. | user / – |
| `lock_user` | Account locked out, by an admin or by the system. | user / – |

### Object & configuration administration

| action | meaning | T / D |
|--------|---------|-------|
| `update_settings` | Global configuration changed. | – / – |
| `update_app` | Application registration updated. | – / app |
| `delete_app` | Application deleted. The affected target is not recoverable, so `action_target` is `unknown`. | `unknown` / – |
| `disable_app` | Application disabled. | – / app |
| `update_site` | Site or branding configuration changed. | – / – |
| `update_policy` | Security policy changed. | – / – |
| `create_role` | New role definition created. | – / – |
| `delete_role` | Role definition deleted. | – / – |
| `create_access_key` | API access key created. | – / – |
| `configure_otp` | User configured their second factor (2FA). | user / – |
| `force_otp_reconfigure` | Admin forced a user to reconfigure 2FA at next login. | user / – |

### Access governance & network

| action | meaning | T / D |
|--------|---------|-------|
| `request_country_access` | User requested access from a geographic location. | – / – |
| `resolve_country_access` | Admin approved or denied a country-access request. | user / – |
| `remove_ip_from_blacklist` | An IP was removed from the blacklist on expiry, by the scheduler. | – / ip |

---

## 7. Analysis code

A self-contained Python module that reads this CSV and renders the dataset's characterization
figures is published as a separate repository:

> <https://gitlab.com/neus_cslab/iam-ueba-dataset-supplemental-material>

---

## 8. Notes for parsing

- `action_target` has three states: a user token, **empty** (no subject — a self-event or an
  action targeting no-one), and the literal **`unknown`** (a subject existed but is not
  recoverable). Every `request_password_reset` and every `delete_app` carries `unknown`.
- Role and group membership has no snapshot; it must be replayed from the `assign_*` /
  `unassign_*` event stream.

---

## 9. License

Released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license —
<https://creativecommons.org/licenses/by/4.0/>. The license of record is the one in this Zenodo
deposit's metadata.

You are free to share and adapt the data, including commercially, provided you give appropriate
credit and state any changes you made. The Zenodo record page generates a formatted citation and
BibTeX/CSL exports from the deposit metadata — use those to attribute.

The token scheme (Section 2) is part of the terms of release: do not attempt to re-identify the
individuals, accounts, addresses or organizations behind the tokens, and do not link this data
against other sources for that purpose.
