# Piyo — Case Study

![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![OpenAI GPT-4o](https://img.shields.io/badge/OpenAI-GPT--4o_vision-412991?style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

**Piyo** is an expense and reimbursement platform for companies in Panama. Teams register the invoices they pay on behalf of their clients or projects, and Piyo tracks what is pending, closes reimbursements per account and exports them to Excel. Its main feature is an **AI invoice scanner**: you upload a photo or a PDF of an invoice and the form fills itself in about 2 seconds.

> **This is a case study.** Piyo's source code is private. This page describes what the platform does, how it is built and the engineering decisions behind it. I designed and built it as a Full Stack Developer. The app's UI is in Spanish, and all data shown here is fictitious demo data.

![AI invoice scanner](media/escaner-ia.gif)

▶️ **[Watch the full 1-minute demo](media/piyo-demo.mp4)**

---

## The problem

Companies that spend money on behalf of their clients (fuel, meals, materials, phone plans…) end up with a pile of paper receipts and PDF e-invoices. Typing each one into a spreadsheet is slow and error-prone. In Panama an invoice also has to be read correctly: the vendor's **RUC** (tax ID) with its check digit, the **ITBMS** (7 % sales tax), tax-exempt items, and suggested tips that are printed below the total but are not part of it.

Piyo turns that pile into structured records: **snap a photo, check the form, save**.

## From a photo to a record

![Invoice photo next to the form completed by the AI](media/00-antes-despues.png)

| Extracted field | Example | Notes |
|---|---|---|
| Invoice number | `A-118934` | |
| Issue date | 2026-12-02 | Normalized to ISO, whatever the printed format |
| Vendor | El Trapiche, S.A. | Matched to a registered vendor by **RUC**, then by legal or trade name |
| Subtotal · ITBMS · Total | `38.00` · `2.66` · `40.66` | The suggested 10 % tip is ignored |

It works with phone photos (JPG, PNG, WEBP and iPhone **HEIC**), including rotated or slightly blurry ones, and with electronic invoices in **PDF**. The amounts are **checked in code** (subtotal + ITBMS = total, and a valid ITBMS rate) before they reach the form. Users always review the data before saving: the AI fills the form, a person confirms it.

---

# The platform

## At a glance

| | |
|---|---|
| **API** | 69 REST endpoints across 11 modules · Node.js + Express |
| **Database** | MySQL · 12 tables, every business table scoped to an organization |
| **AI scanner** | GPT-4o vision · ~2 s per invoice · 6/6 test invoices handled correctly, including a misprinted total |
| **Clients** | Admin web app (React + TypeScript) |
| **Tenancy** | Multi-organization, with owner / admin / member roles and a super-admin |

## Architecture

```mermaid
flowchart LR
    U[Admin web app<br/>React + TypeScript] -->|HTTPS · JWT| API

    subgraph API[Backend API · Node.js + Express]
        R[Routes + auth middleware<br/>user · organization · role]
        SC[Scanner<br/>prompt · validation · vendor matching]
        F[Private file service]
    end

    R --> DB[(MySQL)]
    SC -->|image or PDF| AI[OpenAI GPT-4o<br/>vision · JSON output]
    SC --> DB
    F --> ST[(Invoice & proof files<br/>not publicly served)]
```

## Features

- **Expenses**: invoices per month with subtotal, ITBMS and total, vendor, account, payment method and the original file.
- **AI scanner**: photo or PDF in, form filled out, vendor identified.
- **Reimbursements**: pending amounts grouped by account, mark invoices as reimbursed, close a reimbursement with its proof of payment, export to Excel.
- **Excel import**: bulk upload with flexible column detection (Spanish and English headers, Excel serial dates).
- **Dashboard**: current month vs. previous month, 6-month trend and monthly history.
- **Catalogs**: vendors and client accounts, cost centers and payment methods.
- **Organizations**: invitation links, roles and a super-admin who can switch between organizations.

| | |
|---|---|
| ![Dashboard](media/02-panel.png) **Dashboard**: monthly spend, comparison and 6-month trend. | ![Expenses](media/03-gastos.png) **Expenses**: the month's invoices with totals. |
| ![Scanned photo](media/05-foto-escaneada.png) **Scanned photo**: data and vendor filled in by the AI. | ![Scanned PDF](media/08-pdf-escaneado.png) **Scanned PDF e-invoice**: same result. |
| ![Saved invoice](media/07-factura-guardada.png) **Saved** with its original file, visible only to its organization. | ![Reimbursements](media/09-reembolsos.png) **Reimbursements**: pending per account, close and export. |

## Engineering highlights

### 🤖 An AI scanner built for Panamanian invoices
The scanner sends the image (or the PDF itself, as a native file input) to **GPT-4o vision** with a prompt written for local invoices: how to find the RUC and its check digit, how to tell ITBMS from other taxes, that tax-exempt receipts have an ITBMS of 0, and that tips are not part of the total. The model must answer in **JSON mode at temperature 0**, and the server never trusts that answer as-is: dates must match `YYYY-MM-DD`, amounts are parsed as numbers, and anything that doesn't validate comes back empty instead of wrong.

### ✅ Totals and taxes are validated in code, not by the model
An LLM can misread a digit, and a real invoice can be printed wrong. So every scan goes through a deterministic check:
- **subtotal + ITBMS = total**, with a 2-cent tolerance for rounding;
- **ITBMS between 0 % and 15 % of the subtotal**: Panama's rates are 0 % (exempt), 7 %, 10 % and 15 %, and receipts that mix exempt and taxed items fall in between;
- **no negative amounts**, and if exactly one amount is missing it is **calculated** from the other two and flagged as calculated.

If the totals don't add up, the scanner asks the model to **re-read only the amounts** once, which usually fixes a misread digit. If they still don't add up, the invoice really is printed that way, so the form shows a warning with the expected total and a one-click fix. The same rules run in the browser while the user types amounts by hand. The rules are covered by **12 unit tests** (`node:test`).

![Warning when the printed total doesn't add up](media/10-montos-no-cuadran.png)

### 🔎 Vendor matching that survives real-world names
Receipts print names like *"COCHEZ Y CIA., S.A."* while the vendor is registered as *Novey*. Matching runs in order of reliability:
1. **RUC**: digits only, check digit removed, so `2511-88-102938 DV 45` and `2511-88-102938` match.
2. **Exact name** against the name, legal name or trade name, after removing accents, punctuation and legal suffixes (`S.A.`, `S. de R.L.`, `y Cía.`…).
3. **Partial name**, only for names of 4+ characters, to avoid false positives.

If no vendor matches, the user sees the legal name and RUC that were read, so they can register the vendor in one step.

### 🧪 The scanner is tested, not just demoed
A test suite generates fictitious invoices that cover the hard cases: a clean PNG, a **rotated and blurred phone photo**, a **tax-exempt** supermarket receipt, a **PDF e-invoice**, an **iPhone HEIC** whose receipt only shows the legal name, and an invoice with a **misprinted total**. Each one is scanned through the real API and compared field by field with the expected values, including the result of the amount validation. Result: **6/6 correct**: every field exact, all six vendors matched by RUC, the ITBMS rate detected (0 %, 7 % and 10 %), and the misprinted total flagged even after the second reading. Each scan takes 1.5–3 s. The same suite checks that scanning leaves no files on the server.

### 📎 Stateless scanning and private files
- Scanning works **in memory**: the file is only stored once, when the invoice is saved, so abandoned scans leave nothing behind.
- HEIC photos from iPhones are converted to JPEG on the server, so they work in any browser.
- Uploaded invoices and proofs of payment are **never served as public static files**. They are downloaded through authenticated endpoints that check the organization, with random file names, a path-traversal guard and `nosniff` headers.
- Replacing or deleting an invoice also deletes its old file.

### 🏢 Multi-tenant by default
The JWT carries the user, the active organization and its role. Every query is scoped to that organization, and the server **rejects IDs that belong to another organization** even when the client sends them: a vendor, a client account, or an invoice inside a reimbursement. Fields such as "uploaded by" are always taken from the session, never from the request body.

### 📅 Dates that don't shift a day
MySQL `DATE` columns were being turned into JavaScript `Date` objects at local midnight and serialized in UTC, so depending on the server and browser time zones an invoice from Dec 4 could display as Dec 3 and even be saved back a day earlier. The fix: dates travel as plain `YYYY-MM-DD` strings end to end, and are only formatted for display.

### 🐳 One-command local environment and automated demo
- A **Docker** MySQL instance, a deterministic demo seed (6 months of invoices, vendors and reimbursements) and a single script that starts the database, API and admin panel.
- The demo video and screenshots on this page are **recorded by a script** (Playwright) that drives the real app end to end, so they can be regenerated after any change.

## Tech stack

| Area | Tools |
|---|---|
| Backend | Node.js, Express, mysql2, JWT, bcrypt, Multer, xlsx |
| AI | OpenAI GPT-4o (vision, JSON mode), heic-convert |
| Database | MySQL 8 |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, Axios, ApexCharts |
| Quality & tooling | node:test unit tests, scanner evaluation suite, Docker, Playwright (demo recording) |

## Related

- [GetPack](https://github.com/Clizco/getpack-case-study) — logistics and commerce platform in production in Panama
- [Una Regla Más](https://github.com/Clizco/una-regla-mas-showcase) — multiplayer survival game for Roblox

---

**Abraham Gonzalez** — Full Stack Developer · [GitHub](https://github.com/Clizco) · [LinkedIn](https://www.linkedin.com/in/abraham-gonzalez-dev)
