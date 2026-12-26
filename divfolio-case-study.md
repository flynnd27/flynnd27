# DivFolio: one trusted record for a family law case

**Role:** Chief architect and product owner, in partnership with Matt Bassham, CTO
**Product:** [divfolio.com](https://www.divfolio.com), a workspace for clients and the law firms they authorize
**Status:** Live, with accounts open. Payments are not yet switched on.

## The business problem

People in a divorce or custody matter tell the same history many times. Firms then spend paid hours rebuilding it. The information is financial, personal and sometimes a matter of safety, so a shared folder is not an answer.

The product had to do three things at once: ask a question only once, let a firm rely on the answer, and never show it to the wrong person.

## Four decisions that shaped the product

### 1. Facts belong to the person, not the case
Most systems store answers inside a case file, so a new matter starts from nothing. In DivFolio a fact belongs to the person, and each case points to the version it relied on.

```mermaid
erDiagram
  PERSON ||--o{ FACT : "owns"
  FACT ||--|{ FACT_VERSION : "keeps every value"
  CASE ||--o{ CASE_FACT_LINK : "relies on"
  FACT_VERSION ||--o{ CASE_FACT_LINK : "is pinned by"
  CASE ||--o{ ENGAGEMENT : "is represented through"
  FIRM ||--o{ ENGAGEMENT : "holds"
  CASE ||--o{ ACCESS_GRANT : "is opened by"
```

A correction adds a version and never overwrites the old one. The database itself refuses edits to a recorded value. A case can therefore show what was known when a document was prepared, even after the fact changes.

### 2. A job title never opens a case
For a law firm's team, every check must pass. Anything missing means no.

```mermaid
flowchart LR
  A[Firm user asks<br/>for a record] --> B{Ethical<br/>screen?}
  B -- Yes --> X[Denied and logged]
  B -- No --> C{Active membership<br/>and engagement?}
  C -- No --> X
  C -- Yes --> D{Live grant for this<br/>record type?}
  D -- No --> X
  D -- Yes --> E{This action<br/>permitted?}
  E -- No --> X
  E -- Yes --> F[Allowed]
```

The ethical screen comes before any grant, so a broad permission can never outvote it. Viewing, downloading and exporting are separate permissions. Ending an engagement ends the firm's access.

### 3. Trust has to be provable
Security events go into an append-only log in which each entry is linked to the one before it. When someone other than the client opens a case record, the read is logged first. If the log cannot be written, the record is not shown.

**The trade-off:** a logging failure can block a legitimate reader. For this data, that is the right way to fail.

### 4. Extend the platform, do not rewrite it
Estate planning and settlement was the natural second market. The choice was to rebuild from scratch or separate what was general from what was specific to divorce.

A review showed that the expensive parts were already general: the fact store, intake filtering, form mapping, library and audit log. I chose to restructure in place, before launch, while a change was still cheap. **[ElderFolio](https://www.elderfolio.com) is the result: a second product, for a different market, on the same platform.**

## How it is run

- **More than 500 versioned database changes**, each checked for safety before release
- **More than 1,000 automated test files**
- **All 50 states and the District of Columbia** on one model, with no state treated as a special case
- **Written decision records** for major architecture choices
- **A separate promotion step**, so approved code does not reach customers by accident

AI coding agents do much of the implementation under written engineering standards. Every final change needs an independent review, and product, commercial and release decisions stay with me.

I lead product and architecture. My partner, Matt Bassham, is CTO. He started the original application this platform builds on, and he contributes to it today.

## What I would tell another executive

1. **Settle ownership of the data first.** Deciding that facts belong to people made reuse, history and a second product possible.
2. **Decide how the system fails before deciding how fast it runs.**
3. **Restructure before launch.** Afterward, every correction is a migration of customer records.

---

*Built with SvelteKit, PostgreSQL, Stripe, Resend and Vercel. The source code is private.*
