# Feature: Conversion History

## 1. Overview

- **Purpose:** Show past conversions with filters and downloads of saved results.
- **Usages:**
  1. `/history`: the current user's own history (every authenticated user, including admins).
  2. The **Conversions** tab on the admin user detail page ([05-admin-users](../05-admin-users/spec.md)): one user's history, for admins.
- **Backend specs:** [11-transformation-history](../../specs/11-transformation-history/spec.md), [12-transformation-storage](../../specs/12-transformation-storage/spec.md), [18-api-contract-fixes](../../specs/18-api-contract-fixes/spec.md).
- **Feature module:** `features/history`. Exports `HistoryTable` and two data hooks: `useOwnHistory(filters)` and `useUserHistory(userId, filters)`.
- A global history page across all users is out of scope (needs a new backend endpoint).

## 2. History Table

### 2.1 Columns

| Column | Content |
|---|---|
| Date | `createdAt`, local format, exact time in tooltip |
| Type | Data file / Image (badge) |
| Conversion | `sourceFormat → targetFormat` |
| Size | `fileSize`, human-readable |
| Duration | `durationMs` (for example "120 ms") |
| Status | Success / Error badge; error code in tooltip |
| Action | "Download" button when `downloadable` is true; otherwise a disabled button with tooltip "Not saved" |

On small screens, Duration and Size move into an expandable row detail.

### 2.2 Filters

- Type (all / data / image), Source format, Target format, Status (all / success / error), Date range (from / to, shadcn `Calendar` in a `Popover`).
- Filters are stored in the URL search params and validated with a Zod schema in the route (`validateSearch`), so filtered views can be shared and survive reloads.
- "Reset filters" button when any filter is active.

### 2.3 Pagination

- Cursor-based: "Load more" button at the bottom using `useInfiniteQuery` with `nextCursor`. Page size 20.
- Changing a filter resets to the first page.

### 2.4 States

- Loading: table skeleton.
- Empty without filters: "No conversions yet" with a link to `/convert` (own history only).
- Empty with filters: "No conversions match these filters" with "Reset filters".
- Retention hint under the table: "History is kept for 30 days."

### 2.5 Download

- Own: `GET /transformations/history/{itemId}/download`.
- Admin: `GET /admin/users/{userId}/transformations/history/{itemId}/download`.
- Downloaded as a blob, file name from `Content-Disposition`. `404` → "This file is no longer available."

## 3. API Contract

| Usage | List | Download |
|---|---|---|
| Own | `GET /transformations/history` | `GET /transformations/history/{itemId}/download` |
| Admin | `GET /admin/users/{userId}/transformations/history` (`history:read`) | `GET /admin/users/{userId}/transformations/history/{itemId}/download` |

Query params: `cursor`, `limit`, `type`, `sourceFormat`, `targetFormat`, `status`, `createdAtFrom`, `createdAtTo`.

## 4. Accessibility

- The table uses semantic `<table>` markup with a caption.
- Status is conveyed by text, not only colour.
- "Load more" announces the number of newly loaded rows.

## 5. Tests

- **Component:** filters update the URL and the query; "Load more" appends rows; download button state depends on `downloadable`; empty states.
- **E2E:** a saved conversion appears in `/history` and downloads; filters by type and status work; admin sees another user's history in the user detail tab.

## 6. Acceptance Criteria

1. Users see their own conversions with filters, cursor pagination and downloads.
2. Admins see a selected user's conversions in the user detail tab with the same table.
3. Filters persist in the URL.
4. Items without a saved file cannot be downloaded and explain why.
