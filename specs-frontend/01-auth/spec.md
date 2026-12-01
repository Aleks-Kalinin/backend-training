# Feature: Authentication Screens

## 1. Overview

- **Purpose:** Sign-up, login, email code verification and logout.
- **Target Roles:** Guests (sign-up, login); authenticated users (logout).
- **Routes:** `/signup`, `/login` (both `requireGuest`, AuthLayout).
- **Backend specs:** [01-registration](../../specs/01-registration/spec.md), [03-authentication](../../specs/03-authentication/spec.md), [04-authorization-session](../../specs/04-authorization-session/spec.md), [14-current-user](../../specs/14-current-user/spec.md).
- **Feature module:** `features/auth`.

## 2. Screens & Behaviour

### 2.1 Sign-up (`/signup`)

- **Fields:** Email, Password, Confirm password. Show/hide password toggle.
- **Validation (Zod):** valid email; password at least 8 characters; passwords match.
- **Submit:** `POST /auth/signup { email, password }`.
  - `201`: cookies are set → invalidate `['auth','me']` → navigate to `/convert`.
  - `202` with `verificationRequired`: switch to the **Verify code** step (2.3) with `attemptId` and the email.
  - `409`: field error on Email: "An account with this email already exists."
- Link: "Already have an account? Log in".

### 2.2 Login (`/login`)

- **Fields:** Email, Password (show/hide).
- **Submit:** `POST /auth/login { email, password }`.
  - `200`: invalidate `['auth','me']` → navigate to `redirect` search param if it is a safe internal path, otherwise `/convert`.
  - `202` with `verificationRequired`: switch to the **Verify code** step (2.3).
  - `401`: form error "Incorrect email or password." (do not say which one).
  - `403`: form error with the backend message (email not verified, or account not active).
- Link: "Don't have an account? Sign up".
- A "Forgot password?" link is added later ([09-password-management](../09-password-management/spec.md)).

### 2.3 Verify Code Step (shared component)

- Used by sign-up and login. Shows "We sent a 6-digit code to **{email}**".
- **Input:** shadcn `InputOTP`, 6 digits, numeric keyboard on mobile (`inputMode="numeric"`, `autoComplete="one-time-code"`), submits automatically when complete.
- **Submit:** `POST /auth/signup/verify` or `POST /auth/login/verify` `{ attemptId, otp }`.
  - `200`: same as successful login.
  - `422`: "The code is invalid or has expired." Clear the input and focus it.
  - `429`: "Too many attempts." Show a "Start over" button that returns to the form.
- **Actions:** "Use a different email" (back to the form, keeps entered email). "Resend code" is added when [specs/20](../../specs/20-password-management/spec.md) 2.5 exists; until then show a hint: "Didn't get a code? Start over to send a new one."
- The attempt state (`attemptId`, email, flow) lives in component state, not in the URL or storage.

### 2.4 Logout

- From the user menu: `POST /auth/logout` → clear session store and query cache → navigate to `/login`. On network error still clear local state and navigate.

## 3. API Contract

| Action | Endpoint | Success | Errors handled |
|---|---|---|---|
| Sign up | `POST /auth/signup` | `201`, `202` | `400`, `409`, `429` |
| Verify sign-up | `POST /auth/signup/verify` | `200` | `400`, `422`, `429` |
| Log in | `POST /auth/login` | `200`, `202` | `400`, `401`, `403`, `429` |
| Verify login | `POST /auth/login/verify` | `200` | `400`, `422`, `429` |
| Log out | `POST /auth/logout` | `200` | — |
| Current user | `GET /auth/me` | `200` | `401` |

## 4. Security

- Never store tokens or passwords in Zustand, `localStorage` or the URL.
- The `redirect` parameter is accepted only if it starts with `/` and not `//`.
- Password fields use `autoComplete="current-password"` / `"new-password"`.

## 5. Accessibility

- Form errors are linked with `aria-describedby`; the form-level error is in an `role="alert"` region.
- Moving to the verify step moves focus to the code input and announces the instruction.

## 6. Tests

- **Component:** validation messages; `201` vs `202` branching; `401`, `403`, `409`, `422`, `429` messages; unsafe `redirect` values are ignored.
- **E2E:** sign-up with verification off → lands on `/convert`; sign-up with verification on → code from Mailpit → lands on `/convert`; login with 2FA on; wrong password; blocked user sees the "not active" message; logout returns to `/login` and protected pages redirect back to `/login`.

## 7. Acceptance Criteria

1. A guest can sign up and log in with and without email verification, depending on the admin settings.
2. Verification errors and rate limits show clear messages and allow starting over.
3. After login the user lands on `/convert` or the safe `redirect` path.
4. Logged-in users visiting `/login` or `/signup` are redirected to `/convert`.
5. Logout clears all user data from the client.
