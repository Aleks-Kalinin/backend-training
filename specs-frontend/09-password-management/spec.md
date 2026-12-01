# Feature: Password Management Screens

> **Status: Planned for future implementation.** Requires backend [specs/20-password-management](../../specs/20-password-management/spec.md).

## 1. Overview

- **Purpose:** Forgot / reset password, change password on the profile page, admin-triggered reset emails, and "Resend code" on all code-entry steps.
- **Target Roles:** Guests (reset), every authenticated user (change), admins with `users:update` (send reset).
- **Routes:** `/forgot-password` (`requireGuest`, AuthLayout). Other parts extend existing pages.
- **Feature modules:** `features/auth` (reset, resend), `features/profile` (change), `features/users` (admin reset).

## 2. Screens & Behaviour

### 2.1 Forgot Password (`/forgot-password`)

- Linked from the login page ("Forgot password?").
- **Step 1:** Email field. `POST /auth/password-reset { email }`. Always show "If an account exists for this email, we sent a code." (`202`). `403` → "Password reset is turned off. Contact an administrator."
- **Step 2:** Code (`InputOTP`), New password, Confirm password (min 8, must match). `POST /auth/password-reset/confirm { attemptId, otp, newPassword }`.
- **Success:** navigate to `/login` with a toast "Password changed. Log in with your new password."
- Errors: `422` invalid or expired code; `429` too many attempts ("Start over").

### 2.2 Change Password (Profile)

- New "Password" section on `/profile` ([02-profile](../02-profile/spec.md)) with a "Change password" dialog: Current password, New password, Confirm password.
- `POST /users/{userId}/password`. `403` → field error "Current password is incorrect"; `400` → "The new password must be different."
- Success: toast "Password changed. Other devices have been logged out."

### 2.3 Admin: Send Reset Email

- On the admin user detail page ([05-admin-users](../05-admin-users/spec.md)), Details tab: "Send password reset email" button (`users:update`) with confirmation.
- `POST /admin/users/{userId}/password-reset` → toast "Reset email sent to {email}".
- Disabled on the admin's own detail page with tooltip "Use Profile → Change password for your own account."

### 2.4 Resend Code (all code steps)

- Adds a "Resend code" button to the verify steps in sign-up, login, email change, account deletion and password reset.
- `POST /auth/verification/resend { attemptId }`. After a resend the button is disabled with a 60-second countdown. `429` → "You can't request more codes for this attempt. Start over."
- Replaces the temporary "Start over to send a new one" hint from [01-auth](../01-auth/spec.md).

## 3. API Contract

| Action | Endpoint |
|---|---|
| Request reset | `POST /auth/password-reset` |
| Confirm reset | `POST /auth/password-reset/confirm` |
| Change password | `POST /users/{userId}/password` |
| Admin send reset | `POST /admin/users/{userId}/password-reset` |
| Resend code | `POST /auth/verification/resend` |

## 4. Accessibility

- The resend countdown is announced once when it starts and when the button becomes available again, not every second.

## 5. Tests

- **Component:** neutral message for unknown emails; password match validation; resend countdown; disabled admin button on own page.
- **E2E:** reset a password using the code from Mailpit and log in; change password and confirm an older session is logged out; admin sends a reset email that arrives in Mailpit; resend issues a new working code.

## 6. Acceptance Criteria

1. A guest can reset a forgotten password through the emailed code.
2. A logged-in user can change their password with the current password.
3. An admin can send a reset email to another user but not to themselves.
4. All code-entry steps support resending with a visible cooldown.
