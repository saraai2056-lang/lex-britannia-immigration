# Lex Britannia — Immigration Case Management Module
### Technical Blueprint

## 1. Overview

An extension of **Lex Britannia** (Next.js + Gemini API + Vercel) that turns the existing UK-law AI assistant into an end-to-end **immigration case management system**. When a client comes in for a study visa (or other route), the system captures their intake, matches them against current UK immigration rules, flags eligible scholarships/benefits, drafts the application, and tracks the case through to resolution — with a mandatory lawyer sign-off gate before anything is finalized or submitted.

**Stack:** Next.js (frontend + API routes) · Gemini API (reasoning/drafting) · Vercel (hosting) · Supabase/Postgres (case data) · structured JSON rules config (versioned separately from AI prompts)

---

## 2. Core Principle: Separate Rules from AI

The single most important design decision: **UK immigration rules live in structured config, not in the AI prompt.**

- Rules change frequently (Home Office updates, financial thresholds, sponsor license changes).
- The AI's job is to *apply* the rules and *explain*/*draft* — never to *originate* them.
- This makes the rules layer independently auditable, versionable, and updatable without touching AI logic.

---

## 3. Data Model

```
Case {
  id: string
  createdAt: datetime
  status: "intake" | "eligibility_check" | "drafting" | "lawyer_review" | "submitted" | "resolved"
  
  client: {
    name: string
    nationality: string
    currentImmigrationStatus: string
    contactInfo: { email, phone }
  }

  route: "student_visa" | "graduate_route" | "skilled_worker" | "dependant_visa" | ...

  intake: {
    rawAnswers: object          // structured form responses
    submittedAt: datetime
  }

  eligibility: {
    matchedRoute: string
    confidence: "high" | "medium" | "low"
    requirementsMet: string[]
    requirementsMissing: string[]
    evaluatedAgainstRulesVersion: string   // ties result to a specific rules config version
  }

  documents: [
    { type: string, status: "pending" | "received" | "verified", fileUrl: string }
  ]

  scholarshipMatches: [
    { name: string, eligible: boolean, deadline: date, notes: string }
  ]

  draftApplication: {
    formData: object
    generatedText: string
    generatedAt: datetime
    lawyerReviewed: boolean
    lawyerNotes: string
  }

  timeline: [
    { date: datetime, event: string, note: string }
  ]
}
```

---

## 4. System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Next.js Frontend                     │
│  ┌───────────────┐  ┌────────────────┐  ┌─────────────┐ │
│  │ Intake Wizard │  │ Lawyer         │  │ Client       │ │
│  │ (multi-step   │  │ Dashboard      │  │ Status       │ │
│  │  form)        │  │ (review/edit)  │  │ Portal       │ │
│  └───────┬───────┘  └────────┬───────┘  └──────┬──────┘ │
└──────────┼───────────────────┼─────────────────┼────────┘
           │                   │                  │
┌──────────▼───────────────────▼─────────────────▼────────┐
│                  Next.js API Routes                       │
│  /api/intake   /api/eligibility   /api/draft   /api/case  │
└──────────┬───────────────────┬─────────────────┬────────┘
           │                   │                  │
   ┌───────▼──────┐   ┌────────▼────────┐  ┌──────▼──────┐
   │ Rules Engine │   │  Gemini API      │  │  Database   │
   │ (JSON config,│   │  (matching       │  │ (Supabase/  │
   │  versioned)  │   │  explanation +   │  │  Postgres)  │
   │              │   │  drafting only)  │  │             │
   └──────────────┘   └──────────────────┘  └─────────────┘
```

---

## 5. Rules Engine Config Example (Student Visa)

```json
{
  "route": "student_visa",
  "rulesVersion": "2026-07-17",
  "requirements": [
    { "id": "cas_letter", "label": "Valid CAS from licensed sponsor", "mandatory": true },
    { "id": "financial_evidence", "label": "28-day maintained funds", "mandatory": true, "threshold": { "london": 1483, "outside_london": 1136 } },
    { "id": "english_proficiency", "label": "SELT or equivalent at required level", "mandatory": true },
    { "id": "atas_certificate", "label": "ATAS clearance (if applicable course)", "mandatory": false }
  ]
}
```

Each requirement maps directly onto `eligibility.requirementsMet` / `requirementsMissing` in the Case object. Update this file when rules change — no code or prompt changes needed.

---

## 6. Build Phases

| Phase | Deliverable |
|---|---|
| 1 | Data model + database schema + intake wizard UI |
| 2 | Rules config for Student visa route only |
| 3 | Gemini-powered eligibility matching against Phase 2 config |
| 4 | Draft application/cover-letter generation |
| 5 | Lawyer review dashboard + sign-off gate |
| 6 | Case timeline/tracker + document checklist |
| 7 | Expand rules config to additional routes (Graduate, Skilled Worker, Dependant) |

---

## 7. Safeguards (non-negotiable)

- **No auto-submission.** Every draft requires `lawyerReviewed: true` before it can be marked ready for submission.
- **Rules versioning.** Every eligibility result stores which `rulesVersion` it was evaluated against, so past decisions remain auditable even after rules update.
- **AI role boundary.** Gemini explains and drafts; it never has write-access to the rules config.
- **Data protection.** Client data (nationality, immigration status, financial details) is sensitive — encrypt at rest, restrict access by role, and follow UK GDPR requirements for data handling.

---

## 8. Suggested Repo Structure

```
lex-britannia-immigration/
├── app/
│   ├── intake/
│   ├── dashboard/
│   └── api/
│       ├── intake/
│       ├── eligibility/
│       ├── draft/
│       └── case/
├── rules/
│   ├── student-visa.json
│   ├── graduate-route.json
│   └── skilled-worker.json
├── lib/
│   ├── gemini.ts
│   ├── rulesEngine.ts
│   └── db.ts
├── components/
└── README.md
```

---

## 9. Open Questions for Future Iterations

- Multi-tenant support if this becomes a product for other firms (not just internal use).
- Client-facing status portal — read-only view vs. two-way communication.
- Integration with UKVI systems or third-party verification (e.g., SELT providers) — currently out of scope, manual document upload only.
