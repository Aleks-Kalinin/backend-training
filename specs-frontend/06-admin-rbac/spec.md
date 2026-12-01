# Feature: Admin Roles & Permissions

## 1. Overview

- **Purpose:** Manage roles, permissions, and grants (which actions each role has on each permission).
- **Target Roles:** Users with the relevant `roles:*`, `permissions:*` and `grants:*` permissions (the seeded `ADMIN` role has all).
- **Route:** `/admin/rbac` (`roles:read`), with tabs **Access matrix**, **Roles**, **Permissions**. Active tab in the URL (`?tab=matrix|roles|permissions`, default `matrix`).
- **Backend specs:** [02-rbac](../../specs/02-rbac/spec.md), [17-user-role-assignment](../../specs/17-user-role-assignment/spec.md).
- **Feature module:** `features/rbac`.

## 2. Access Matrix Tab (Grants)

### 2.1 Layout

- Rows: roles. Column groups: permissions; each group has one column per action of that permission.
- Each cell is a checkbox: checked when the role has that action through a grant.

```
              users                               files          history  settings
              create read update delete list      create read    read     read update
ADMIN          ☑     ☑    ☑      ☑      ☑         ☑      ☑       ☑        ☑    ☑
USER           ☐     ☐    ☐      ☐      ☐         ☑      ☑       ☐        ☐    ☐
```

- On narrow screens the matrix becomes a role selector plus a list of permissions with action checkboxes for the selected role.

### 2.2 Editing

- Changes are collected locally; a sticky bar shows "N unsaved changes" with **Save** and **Discard**.
- Save turns the changes per role × permission into grant calls:
  - First action checked where no grant exists → `POST /admin/rbac/grants { roleId, permissionId, actions }`.
  - Actions changed on an existing grant → `PUT /admin/rbac/grants/{id} { actions }`.
  - All actions unchecked → `DELETE /admin/rbac/grants/{id}`.
  - Note: the backend treats a grant with an empty `actions` list as **all actions**. The UI must never send an empty list; it deletes the grant instead.
- Calls run sequentially; on failure, stop, show which change failed, refetch grants, and keep the remaining unsaved changes.
- Requires `grants:update` (and `grants:create` / `grants:delete` for those calls); without them the matrix is read-only.

### 2.3 Safety

- Unchecking actions that would remove the current admin's own access to `/admin/rbac` (`roles:read`, `grants:read`, `grants:update` on their own role) shows a warning in the confirmation dialog: "You will lose access to this page."
- Before saving, a confirmation dialog summarises the changes ("ADMIN: +users:list; USER: −files:read").
- Grant changes affect users on their next token refresh (up to 15 minutes); state this under the matrix.

## 3. Roles Tab

- Table: Name, Description, number of users (if available), Actions (Edit, Delete).
- **Create / Edit** dialog: Name (required, unique), Description.
- **Delete:** confirmation; backend returns `409` when the role has grants or users, or is a system role. Show the backend message.
- `ADMIN` and `USER` are marked "System"; Edit of the name and Delete are disabled with tooltip "System roles can't be renamed or deleted."

## 4. Permissions Tab

- Table: Name, Actions (badges), Actions menu (Edit, Delete).
- **Create / Edit** dialog: Name (required, unique, lowercase letters, digits and `-`), Actions (tag input, at least one, lowercase).
- Warning text in the dialog: "Permissions only take effect if the backend checks them. Renaming or deleting a permission used by the application can break access."
- Removing an action that is used in existing grants: show which roles will lose it before saving.
- **Delete:** confirmation; `409` when grants still use it (show backend message).

## 5. API Contract

| Action | Endpoint | Permission |
|---|---|---|
| List roles | `GET /admin/rbac/roles` | `roles:read` |
| Create / update / delete role | `POST` / `PUT /{id}` / `DELETE /{id}` `/admin/rbac/roles` | `roles:create` / `update` / `delete` |
| List permissions | `GET /admin/rbac/permissions` | `permissions:read` |
| Create / update / delete permission | `/admin/rbac/permissions` | `permissions:create` / `update` / `delete` |
| List grants | `GET /admin/rbac/grants` | `grants:read` |
| Create / update / delete grant | `/admin/rbac/grants` | `grants:create` / `update` / `delete` |

After any RBAC change, invalidate the RBAC queries and `['auth','me']` (the current admin's permissions may have changed).

## 6. Accessibility

- Matrix checkboxes have accessible names like "USER: files create".
- Row and column headers use `<th scope>` so screen readers announce context.
- The unsaved-changes bar is announced when it appears.

## 7. Tests

- **Component:** matrix reflects grants including "all actions" grants; diff → correct sequence of create/update/delete calls; never sends empty `actions`; self-lockout warning; system role controls disabled.
- **E2E:** admin grants `users:read` to `USER` and revokes it; admin creates and deletes a custom role and permission; deleting a role in use shows the backend error.

## 8. Acceptance Criteria

1. Admins can create, edit and delete roles and permissions, with backend conflicts shown clearly.
2. Admins can change which actions each role has through the matrix, with a confirmation summary.
3. The UI never creates a grant with an empty action list.
4. System roles can't be renamed or deleted from the UI.
5. Admins are warned before removing their own access to this page.
