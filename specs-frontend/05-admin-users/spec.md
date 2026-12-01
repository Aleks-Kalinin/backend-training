# Feature: Admin User Management

## 1. Overview

- **Purpose:** Let administrators find, create, inspect, edit, block, re-role and delete users, manage their avatars, and see their conversion history.
- **Target Roles:** Users with the permissions listed per action (the seeded `ADMIN` role has all of them).
- **Routes:**
  - `/admin/users`: user list with "Create user" (`users:list`).
  - `/admin/users/$userId`: user detail (`users:read`).
- **Backend specs:** [08-admin-user-list](../../specs/08-admin-user-list/spec.md), [13-avatar-upload](../../specs/13-avatar-upload/spec.md), [15-admin-user-access](../../specs/15-admin-user-access/spec.md), [16-user-write-hardening](../../specs/16-user-write-hardening/spec.md), [17-user-role-assignment](../../specs/17-user-role-assignment/spec.md).
- **Feature modules:** `features/users` (list, detail, dialogs); the detail route also composes `features/history`.

## 2. User List (`/admin/users`)

### 2.1 Table

| Column | Content |
|---|---|
| User | Avatar + email (link to detail) |
| Role | Badge |
| Status | `active` / `pending` / `blocked` badge |
| Verified | Yes / No |
| Created | Date |
| Actions | Row menu: "View details" |

- Clicking a row (or pressing Enter on it) opens the detail page.
- On small screens only User, Status and Actions are shown.

### 2.2 Search, Filters, Sorting, Pagination

- Search input (`q`, debounced 300 ms), Status filter, Sort (Created / Updated / Email) and direction.
- All stored in URL search params (validated with Zod).
- Cursor pagination with "Load more" (`useInfiniteQuery`), page size 20.
- `GET /admin/users` is throttled (5 requests / 10 s); debounce and avoid refetching on window focus for this query. On `429` show "Too many requests, wait a moment" and keep the current data.

### 2.3 Create User

- "Create user" button (shown with `users:create`) opens a dialog:
  - Email (required), Password (required, min 8, "Generate" button creating a random 16-character password with a copy button), Role (dropdown from `GET /admin/rbac/roles`, default `USER`), Status (default `active`), Verified (switch, default on).
- `POST /users { email, password, roleId, status, isVerified }`.
- `201` → toast "User created", close dialog, invalidate the list, offer "View user". `409` → field error on Email.

## 3. User Detail (`/admin/users/$userId`)

### 3.1 Header

- Avatar (with upload / replace / remove, reusing the avatar uploader from [02-profile](../02-profile/spec.md) with the target `userId`; requires `users:update`), email, role badge, status badge, created and updated dates.
- Back link to the list (keeps the list's search params).

### 3.2 Tabs

- **Details** and **Conversions** (tab stored in the URL search param `tab`).

### 3.3 Details Tab

- **Edit form** (`users:update`): Email, Status (select), Verified (switch). "Save" sends only changed fields with `PATCH /users/{userId}`. `409` → field error on Email.
- **Role** (`users:update`): dropdown of roles; changing it opens a confirmation ("Change role of {email} from USER to ADMIN?") and calls `PUT /admin/users/{userId}/role { roleId }`. Note under the field: "The change applies to the user's session within 15 minutes."
- **Block / Unblock** button (`users:update`): sets `status` to `blocked` / `active` with confirmation.
- **Delete user** (`users:delete`): destructive button, confirmation dialog with optional reason; `DELETE /users/{userId} { reason }`. On success navigate to `/admin/users` with a toast. On `202` show "Deletion started" and poll `GET /users/{userId}/deletion-status` like the profile flow.

### 3.4 Self-Protection

When the admin opens **their own** detail page, or the user is the **last active admin**, these controls are visible but disabled, with a tooltip explaining why:

| Control | Own account | Last active admin |
|---|---|---|
| Role dropdown | "You can't change your own role." | "At least one administrator is required." |
| Block | "You can't block your own account." | "At least one administrator is required." |
| Status select (non-active values) | disabled options | disabled options |
| Delete user | "You can't delete your own account." | "At least one administrator is required." |

- "Own account" = `userId` equals the current user's ID.
- "Last active admin" is detected from the list response when possible; the backend `409` is the final authority and its message is shown as a toast.

### 3.5 Conversions Tab

- `HistoryTable` from `features/history` with `useUserHistory(userId, filters)` (`history:read`). Hidden if the admin lacks `history:read`.

## 4. API Contract

| Action | Endpoint | Permission |
|---|---|---|
| List users | `GET /admin/users` | `users:list` |
| Get user | `GET /users/{userId}` | `users:read` |
| Create user | `POST /users` | `users:create` |
| Update user | `PATCH /users/{userId}` | `users:update` |
| Change role | `PUT /admin/users/{userId}/role` | `users:update` |
| Upload / remove avatar | `PUT` / `DELETE /users/{userId}/photo` | `users:update` |
| Delete user | `DELETE /users/{userId}` | `users:delete` |
| Deletion status | `GET /users/{userId}/deletion-status` | `users:read` |
| Roles for dropdowns | `GET /admin/rbac/roles` | `roles:read` |
| User history | `GET /admin/users/{userId}/transformations/history` | `history:read` |

Each control is hidden (not only disabled) when the admin lacks its permission; disabled-with-tooltip is reserved for the self-protection rules.

## 5. Tests

- **Component:** list filters in the URL; create dialog validation and role default; edit form sends only changed fields; self-protection disables controls with tooltips; permission-based hiding.
- **E2E:** admin creates a user with role `USER` who can then log in; admin searches and filters the list; admin blocks a user who can then not log in; admin changes a user's role to `ADMIN` and that user sees the Admin navigation after refresh; admin deletes a user; admin's own detail page shows disabled role, block and delete controls; regular user gets the 403 page on `/admin/users`.

## 6. Acceptance Criteria

1. Admins can search, filter, sort and paginate users, with state kept in the URL.
2. Admins can create a user with a chosen role from the list page.
3. From the detail page admins can edit email, status and verified flag, change the role, block or unblock, manage the avatar, delete the user, and see the user's conversions.
4. Self-protection and last-admin rules are shown as disabled controls with keyboard-accessible tooltips and are also enforced by the backend.
5. Controls are hidden when the admin lacks the required permission.
