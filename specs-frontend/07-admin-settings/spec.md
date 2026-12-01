# Feature: Admin System Settings

## 1. Overview

- **Purpose:** Let administrators turn email verification on or off for registration, login (2FA) and password reset.
- **Target Roles:** `settings:read` (view), `settings:update` (change).
- **Route:** `/admin/settings` (`settings:read`).
- **Backend specs:** [01-registration](../../specs/01-registration/spec.md), [03-authentication](../../specs/03-authentication/spec.md), [20-password-management](../../specs/20-password-management/spec.md).
- **Feature module:** `features/settings`.

## 2. Page

- Card "Email verification" with three rows, each with a label, a description and a shadcn `Switch`:

| Setting | Label | Description |
|---|---|---|
| `registrationVerificationEnabled` | Verify email on sign-up | New users must enter a code sent to their email before they can log in. |
| `loginVerificationEnabled` | Two-step login | Users must enter an emailed code every time they log in. |
| `passwordResetVerificationEnabled` | Password reset | Allows users to reset a forgotten password by email. Takes effect when password reset is available. |

- Each switch saves immediately with `PATCH /admin/settings/verification` containing only that field (optimistic update, rolled back on error, toast on success).
- Turning **Two-step login** on shows a confirmation: "Everyone, including you, will need an emailed code at their next login."
- Without `settings:update`, switches are disabled and a note says "You can view but not change settings."

## 3. API Contract

| Action | Endpoint | Permission |
|---|---|---|
| Get settings | `GET /admin/settings/verification` | `settings:read` |
| Update setting | `PATCH /admin/settings/verification` | `settings:update` |

## 4. Accessibility

- Each switch is labelled by its label and described by its description (`aria-describedby`).

## 5. Tests

- **Component:** optimistic toggle and rollback on error; confirmation for two-step login; read-only mode.
- **E2E:** admin enables sign-up verification and a new sign-up requires a code; admin disables it again.

## 6. Acceptance Criteria

1. Admins see the current state of the three settings and can toggle each one.
2. Failed updates restore the previous value and show an error.
3. Users with read-only access cannot change settings.
