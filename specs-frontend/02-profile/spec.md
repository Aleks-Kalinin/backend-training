# Feature: User Profile

## 1. Overview

- **Purpose:** One page with everything about the current user: account information, avatar, email change and account deletion.
- **Target Roles:** Every authenticated user, including admins.
- **Route:** `/profile` (`requireAuth`).
- **Backend specs:** [05-user-profile-view](../../specs/05-user-profile-view/spec.md), [06-user-profile-update](../../specs/06-user-profile-update/spec.md), [07-user-deletion](../../specs/07-user-deletion/spec.md), [13-avatar-upload](../../specs/13-avatar-upload/spec.md), [14-current-user](../../specs/14-current-user/spec.md), [17-user-role-assignment](../../specs/17-user-role-assignment/spec.md).
- **Feature module:** `features/profile`. The presentational avatar uploader lives in `shared/ui` so the admin user detail page can reuse it; see 2.2.

## 2. Page Sections

### 2.1 Account

- Read-only: email, role name (badge), account status (badge).
- Data comes from `GET /auth/me`.

### 2.2 Avatar

- Shows the current avatar (`photo`) or initials fallback (shadcn `Avatar`).
- **Upload / Replace:** button opens the file picker; drag-and-drop onto the avatar area is also supported.
  - Client-side checks before upload: one file; type `image/jpeg`, `image/png` or `image/webp`; size ≤ 5 MiB. Show an inline error otherwise.
  - Show a local preview and a progress indicator while uploading.
  - `PUT /users/{userId}/photo` as `multipart/form-data` with field `file`.
- **Remove:** shown only when an avatar exists; confirmation dialog; `DELETE /users/{userId}/photo`.
- After success: invalidate `['auth','me']` and the user's detail query; toast.
- Errors: `400` "This file is not a valid image", `413` "The image must be 5 MB or smaller", `415` "Use a JPEG, PNG or WebP image", `500` "The avatar couldn't be saved. Try again."
- **Reuse:** the uploader is a presentational component taking `userId`, `photo` and callbacks. To keep features independent, place the presentational part in `shared/ui/avatar-uploader` and keep the mutations in each feature (`profile` and `users`).

### 2.3 Email

- Shows the current email and a "Change email" button opening a two-step dialog:
  1. **New email:** input, must differ from the current email. `POST /users/{userId}/email-change { newEmail }`. `409` → field error "This email is already in use."
  2. **Code:** "Enter the code sent to **{newEmail}**". `InputOTP`. `POST /users/{userId}/email-change/confirm { challengeId, code }`. `422` invalid or expired code; `429` too many attempts (offer "Start over").
- On success: close the dialog, toast "Email updated", invalidate `['auth','me']`.

### 2.4 Danger Zone: Delete Account

- Card with a destructive "Delete account" button and a short explanation that deletion is permanent.
- **Admins:** the button is visible but **disabled**, with a tooltip: "Administrators can't delete their own account." (Backend rule: [specs/17](../../specs/17-user-role-assignment/spec.md), 2.2.) Admin = current user's role is `ADMIN`.
- **Flow for regular users** (dialog):
  1. Optional "Reason" textarea and a checkbox "I understand this can't be undone". "Send code" calls `DELETE /users/{userId}` with `{ reason }`. The response has `requiresConfirmation` and `challengeId`.
  2. Code step: `InputOTP`; "Delete account" calls `DELETE /users/{userId}` with `{ reason, challengeId, code }`.
  3. On `200` (status `done`): clear session store and query cache, navigate to `/login`, show a toast "Your account was deleted".
  4. On `202` (status `pending`/`in_progress`): poll `GET /users/{userId}/deletion-status` every 2 s (max 30 s), then behave as step 3; on `failed` show an error.
- Errors: `409` "A deletion request is already in progress", `422` invalid code, `429` rate limit.

## 3. API Contract

| Action | Endpoint |
|---|---|
| Current user | `GET /auth/me` |
| Upload avatar | `PUT /users/{userId}/photo` |
| Remove avatar | `DELETE /users/{userId}/photo` |
| Start email change | `POST /users/{userId}/email-change` |
| Confirm email change | `POST /users/{userId}/email-change/confirm` |
| Delete account | `DELETE /users/{userId}` (twice: request code, then confirm) |
| Deletion status | `GET /users/{userId}/deletion-status` |

## 4. Accessibility

- The avatar drop zone is also a keyboard-accessible button.
- Upload progress and results are announced through an `aria-live="polite"` region.
- Dialogs trap focus and return it to the trigger when closed.

## 5. Tests

- **Component:** file type and size rejection before upload; upload success updates the avatar; remove confirmation; email change happy path and `409`/`422`; delete flow steps; disabled delete button with tooltip for admins.
- **E2E:** upload, replace and remove an avatar (local storage driver); change email using the code from Mailpit and log in with the new email; regular user deletes their account and can no longer log in; admin sees the disabled delete button.

## 6. Acceptance Criteria

1. A user can upload, replace and remove their avatar; invalid files are rejected before upload with a clear message.
2. A user can change their email through the two-step code flow.
3. A regular user can delete their account through the code flow and is logged out afterwards.
4. Admins see the delete button disabled with an explanatory tooltip reachable by keyboard.
5. The page works at 360 px width.
