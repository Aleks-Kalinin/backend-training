# Feature: File Conversion

## 1. Overview

- **Purpose:** One page for converting data files and images.
- **Target Roles:** Users with `files:create` (both `USER` and `ADMIN` by default).
- **Route:** `/convert` (`requireAuth` + `requirePermission('files:create')`). This is the landing page after login.
- **Backend specs:** [09-data-file-transformation](../../specs/09-data-file-transformation/spec.md), [10-image-transformation](../../specs/10-image-transformation/spec.md), [12-transformation-storage](../../specs/12-transformation-storage/spec.md), [18-api-contract-fixes](../../specs/18-api-contract-fixes/spec.md).
- **Feature module:** `features/conversion`.

## 2. Page Layout

- Page title "Convert files" and shadcn `Tabs` with two sections: **Data files** and **Images**.
- The active tab is stored in the URL search param (`/convert?type=data|image`, default `data`) so it survives reloads and can be linked.
- Both sections share one `ConverterForm` layout: drop zone → source format detected → target format → options → Convert → result.
- Below the form: a link "View conversion history" to `/history`.

## 3. Sections

### 3.1 Data Files

- **Accepted input:** `.csv`, `.json`, `.xml`, `.yaml`, `.yml`, max 5 MB.
- **Formats:** loaded from `GET /convert/formats` (cached for the session). The target select lists only targets allowed for the detected source format.
- **Options:** "Save to history for download" checkbox (`save`, default on).
- **Request:** `POST /convert` (`multipart/form-data`: `file`, `targetFormat`, `save`).

### 3.2 Images

- **Accepted input:** `.jpg`, `.jpeg`, `.png`, `.svg`, max 5 MB.
- **Formats:** loaded from `GET /images/convert/formats`.
- **Options:**
  - Width (1–1920 px) and Height (1–1080 px), both optional, with a "Keep aspect ratio" toggle that fills the other value from the source image's dimensions (read in the browser).
  - Quality (1–100, slider + number input, default 80). Shown only when the target is `jpeg`.
  - "Save to history for download" (default on).
- **Request:** `POST /images/convert` with `file`, `targetFormat`, `width`, `height`, `quality`, `save` as separate fields ([specs/18](../../specs/18-api-contract-fixes/spec.md), 2.1).
- **Preview:** thumbnail of the source image and, after conversion, of the result (object URLs revoked on unmount or new conversion).

## 4. Shared Behaviour

1. **File selection:** drop zone (drag and drop, or click / Enter / Space to open the picker). One file at a time; selecting a new file resets the result.
2. **Client-side checks:** extension in the accepted list and size ≤ 5 MB, otherwise an inline error. Source format is detected from the extension and shown as a badge.
3. **Same format:** the source format is not offered as a target.
4. **Convert:** button disabled until a file and target are chosen; shows progress while uploading and converting.
5. **Result:** a result card with output file name (`<original-name>.<target>`), size, and a "Download" button (blob download via object URL). Show "Saved to history" when `save` was on. The file is not downloaded automatically.
6. **Errors:**
   - `400` → "This file couldn't be converted" plus backend message.
   - `413` → "The file must be 5 MB or smaller".
   - `415` → "This file format isn't supported".
   - `403` → "You don't have permission to convert files".
7. After a successful conversion with `save`, invalidate the history list query.

## 5. API Contract

| Action | Endpoint | Response |
|---|---|---|
| Data formats | `GET /convert/formats` | `ConversionFormatDto[]` |
| Image formats | `GET /images/convert/formats` | `ConversionFormatDto[]` |
| Convert data file | `POST /convert` | file body (blob) |
| Convert image | `POST /images/convert` | file body (blob) |

The conversion endpoints return the file, not JSON. The API layer for these calls requests the response as a `Blob` and reads the file name from `Content-Disposition`.

## 6. Accessibility

- The drop zone is a labelled button; the selected file name and errors are announced.
- Conversion status ("Converting…", "Done", errors) is announced through an `aria-live` region.
- Tabs follow the Radix keyboard pattern.

## 7. Tests

- **Component:** target options depend on detected source; size and type validation; quality field shown only for JPEG; aspect-ratio calculation; error messages per status; tab state in the URL.
- **E2E:** convert CSV → JSON and download; convert PNG → JPEG with width and quality; oversized file rejected; converted item with `save` appears on `/history`.

## 8. Acceptance Criteria

1. Data files and images are converted from one page with two sections, and the active section is kept in the URL.
2. Target formats come from the backend and exclude the source format.
3. Image size and quality options are validated against backend limits before sending.
4. The converted file can be downloaded with a sensible file name.
5. Invalid files are rejected before upload; backend errors show clear messages.
