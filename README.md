# widdsdocs-platform

An AI-assisted operations app for a mobile notary and loan signing business: it takes a signing offer from first alert to closed-out appointment.

I built it for my own company, [WiddsDocs](https://widdsdocs.com), a commissioned and certified Pennsylvania notary signing agent serving lenders, title companies and signing services. The source code is private; this repo describes what the platform does and how it's built. **Happy to walk through it live.**

---

## The problem

Loan signings sit at the very end of the mortgage process, and the notary's side of it runs on manual work:

- Offers arrive as texts and emails from several signing platforms, and the fastest qualified reply usually wins.
- Every offer needs a quick judgment: is the fee worth the drive, time and printing? Is the company legitimate?
- Loan packages run 100+ pages. Missing a signature, initial or date means a funding delay for the lender.
- The notary journal, mileage, invoices and follow-ups all have to be kept accurately for compliance and taxes.

## What it does

**Built and in use**
- **Offer intake and scoring:** paste or forward an offer; the app pulls out the fields, scores it against my fee schedule, hourly floor, mileage rate and avoid list, and flags risks.
- **Ask about this job:** one-tap questions on any offer (Is this company legit? Should I take it? What should I counter?) answered with that offer's details and cited web sources.
- **Business records in Microsoft 365:** offers, checklists and history stored in SharePoint lists, so records live in the business tenant and not on a phone.

**In progress / roadmap**
- [ ] **Doc Prep:** upload a loan package and get a page-by-page map of every signature, initial, date and notarization, plus blanks and mismatches. Personal information is redacted before any AI step.
- [ ] **Email intake with push alerts** via Power Automate on the business mailbox
- [ ] **Scheduling** to M365 calendar with navigation and mileage tracking
- [ ] **Journal and end-of-day report** that match the paper notary journal
- [ ] **Close-out** with Square payment, receipt, and review/feedback links

## Architecture

```mermaid
flowchart LR
    A[Signing offers<br/>texts, email, platforms] --> B[WiddsDocs app]
    B --> C[AI agent<br/>Claude API]
    C --> D[Web search<br/>company checks]
    B --> E[Microsoft 365<br/>SharePoint lists, calendar]
    F[Power Automate<br/>mailbox intake] --> B
    B --> G[Square<br/>payments]
    B --> H[Reports<br/>journal, mileage]
```

## Design principles

| Principle | How |
| --- | --- |
| Least data | The AI sees only what a task needs; borrower personal information is redacted before document analysis |
| Business data stays in the business tenant | Records live in Microsoft 365, not on the device or in the AI service |
| Safe to demo | A demo mode runs the full flow and saves nothing |
| Built to scale past one person | Roles, shared lists and templates set up as if employees will be added |
| Human makes the call | The app scores and explains; I accept, counter or decline |

## Tech

AI agent (Claude API) · Microsoft 365 (SharePoint, Outlook calendar) · Power Automate · Square · [front-end/back-end stack] · GitHub

## Why I built it

I spent 10+ years in reliability and operations engineering at Comcast. When I started WiddsDocs, I treated it like any production system: find the manual toil, measure it, automate it, and keep humans in control of the decisions. Working the closing table also showed me the mortgage process from the borrower's side, where accuracy and speed directly affect whether a loan funds on time.

---

**Michael Widdoes** · [LinkedIn URL] · [widdsdocs.com](https://widdsdocs.com)
