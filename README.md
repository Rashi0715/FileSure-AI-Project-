# CIN & LLPIN Batch Validator & Decoder

A fast, zero-backend, client-side web utility built for Chartered Accountants, company secretaries, legal teams, and business owners to validate, decode, deduplicate, and export Indian **Corporate Identity Numbers (CIN)** and **LLP Identification Numbers (LLPIN)**.

## Features
- **Multi-Error Validation Engine**: Flags *all* structural and MCA code issues on a line (length, listing flag, 5-digit NIC code, state/UT code, incorporation year range `1850–current year`, company type code, and 6-digit registration number).
- **LLPIN Format & Hyphen Guidance**: Validates `[A-Z]{3}-[0-9]{4}` and explicitly catches missing hyphens (e.g., `AAB1234`).
- **NIC 2-Digit Sector Hint**: Displays a high-level industry sector hint alongside valid 5-digit NIC codes.
- **Duplicate Detection**: Automatically flags repeated entries (`Dup ×N`) with a dedicated **Duplicates** filter tab and summary metric.
- **Bulk Input Workflow**: Copy-paste directly, upload `.csv` / `.txt`, or drag-and-drop files; search across decoded fields and errors; copy any normalized code in one click.
- **Filtered Export**: Export the active view (`All`, `Valid`, `Invalid`, or `Duplicates`) as **CSV** or **JSON**.
- **Responsive Design**: Clean desktop table and mobile stacked cards with `tabular-nums` alignment and pagination (`Show More` / `Show All`) for large lists.

## Scope & Disclaimer
This application performs **structural and MCA code-rule validation only** in the browser. It does **not** query live MCA registry databases to verify active/struck-off status, directors, or exact registered company names.

## Free Static Deployment
### GitHub Pages
1. Extract this ZIP and upload `index.html` and `README.md` to your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Your live site will be available at `https://<username>.github.io/<repo-name>/`.

### Vercel / Netlify
- Import the GitHub repository or drag-and-drop the extracted folder directly onto Netlify Drop / Vercel for instant HTTPS deployment.
