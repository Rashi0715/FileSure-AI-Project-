# Conversation Export: CIN & LLPIN Checker

> **Export note:** This file captures the conversation context available
> in this chat. Earlier implementation turns are represented by a
> concise summary rather than a verbatim transcript, so this is not a
> word-for-word export of messages that are no longer present in the
> conversation context.

## 1. Building the CIN & LLPIN Checker

The project discussed is a batch CIN and LLPIN checker web app for
Indian CA and lawyer workflows.

### Requested app

A complete, responsive, single-file `index.html` using: - HTML -
Tailwind CSS CDN - Vanilla JavaScript

Requested functionality: - Sample data - CIN and LLPIN classification
and validation - Decoding of supported identifier fields - Multi-error
reporting - Duplicate tracking - Search and filters - Copy
functionality - CSV and TXT upload - CSV and JSON export - Pagination -
MCA disclaimer

### Initial implementation

A complete `index.html` was created and provided as a downloadable file.

The implementation included: - Responsive dashboard and summary - File
upload/drop area and pasted input - CIN/LLPIN classification and
validation - Decoding of supported fields - Warnings and duplicate
tracking - Search, status filters, and type filters - Pagination - Copy
individual or visible identifiers - CSV and JSON export - Sample
records - A disclaimer explaining that the app does not perform a live
MCA lookup

The built-in state and company-type dictionaries were described as
illustrative rather than authoritative legal master data.

## 2. Validation Bug Report and Fix

### User-reported issue

When pasting mixed valid and invalid lines, blank spaces or missing
hyphens could cause valid rows to be dropped or only one error to be
shown for a line.

### Changes made

The implementation was updated as follows:

-   `classify(value)` identifies LLPIN candidates with a hyphen and
    length 6--10, or a three-letter prefix followed by four alphanumeric
    characters without a hyphen. CIN candidates are identified when the
    first character is `L` or `U`, or when the length is 21.
-   `validateCIN(value)` checks all six fields independently, regardless
    of total string length, and reports a separate length error.
-   `validateOne` trims and normalizes case, reports applicable
    warnings, and delegates validation.
-   `addRows(values, append)` skips whitespace-only lines while
    preserving original source line numbers. A blank line no longer
    causes later valid rows to be dropped.
-   `validateLLPIN` inserts a missing hyphen for inputs such as
    `AAA1234` for format checking and reports a warning.

JavaScript syntax was checked with `node --check` and passed.

### Known implementation limitations noted

-   The CSV parser is a simple single-line parser, not a full multiline
    CSV parser.
-   Tailwind CSS is loaded through a CDN, so an internet connection is
    needed for styling.
-   Validation itself runs client-side.
-   Blank rows are skipped, but source line numbering is retained.

The updated file was provided as `index.html`.

## 3. README.md Request

### User request

> Write a concise README.md for the single-file CIN & LLPIN Checker web
> app covering overview, validation/decoding scope, features
> (multi-error report, duplicates, filters, upload/export, pagination),
> edge cases, and an MCA format disclaimer.

### README content delivered

# CIN & LLPIN Checker

A lightweight, browser-based tool for validating and decoding Corporate
Identification Numbers (CINs) and Limited Liability Partnership
Identification Numbers (LLPINs) used in India. Built as a single-file
web app using HTML, Tailwind CSS, and vanilla JavaScript.

## Overview

The CIN & LLPIN Checker helps users inspect company and LLP
identification numbers, identify formatting issues, and understand the
information encoded in them. All validation is performed locally in the
browser.

## Validation & Decoding Scope

-   **CIN:** Checks the expected 21-character structure and validates
    individual fields, including listing status, industry code, state
    code, registration year, company type, and registration number.
-   **LLPIN:** Checks the expected structure, including the three-letter
    prefix, hyphen, and four-character suffix.
-   Decodes supported fields and displays their interpreted values.
-   Reports formatting warnings, such as lowercase characters,
    surrounding whitespace, or a missing LLPIN hyphen.

## Features

-   **Multi-error reporting:** Displays multiple validation errors for a
    single input instead of stopping at the first issue.
-   **Duplicate tracking:** Identifies repeated CINs and LLPINs in the
    submitted data.
-   **Search & filters:** Search records and filter results by
    validation status or identifier type.
-   **File upload:** Supports importing CSV and TXT files, along with
    pasted or manually entered identifiers.
-   **Export:** Download results in CSV or JSON format.
-   **Copy:** Copy individual identifiers or visible results.
-   **Pagination:** Displays large result sets across manageable pages.
-   **Sample data:** Includes sample records to demonstrate the checker.

## Edge Cases Handled

-   Empty lines and extra whitespace are ignored.
-   Lowercase identifiers are normalized for validation, with a warning
    where applicable.
-   Missing LLPIN hyphens are flagged and handled for format checking.
-   Malformed identifiers receive field-level validation feedback
    wherever possible.
-   Duplicate identifiers are tracked across submitted records.
-   Valid records are retained even when other input lines contain
    errors.

## MCA Format Disclaimer

This tool performs **format-based validation only**. It does not connect
to the Ministry of Corporate Affairs (MCA) database and does not verify
whether an identifier is officially registered, active, or associated
with a particular company or LLP.

Decoded values and validation rules are based on the application's
built-in reference mappings, which may not cover every official or
historical variation. Always verify legal and registration details
through the official [MCA website](https://www.mca.gov.in/).

## Run Locally

1.  Download or clone this project.
2.  Open `index.html` in a modern web browser.
3.  Start entering identifiers or upload a supported file.

No backend or installation is required. Tailwind CSS is loaded through a
CDN, so an internet connection is needed for styling to load.
