# LoanDoc Interactive Demo

Enterprise-style interactive prototype based on the February 12, 2026 LoanDoc operating model improvement proposal.

## Run locally

```bash
cd demo
npm install
npm run dev
```

Open the local URL printed by Vite.

## Demo capabilities

- Portfolio dashboard and loan account list
- Search and inspect sample loan records
- Create sample loan records
- Link related loan accounts (bidirectional in the current session)
- Generate document draft records from selected loan data
- Annual Review checklist flow
- CEIS review material checklist

## Important limitations

This is a front-end prototype using in-memory sample data. Changes are not persisted after a page reload. It does not connect to a bank system, database, identity provider, or document-management platform. "Generate document" creates a demo draft record; it does not create a production Word/PDF file. All names, balances, dates and activity are fictional sample data.

The proposal specifies the target operating concepts, not a technical schema or production field dictionary. This demo uses illustrative fields to demonstrate the workflows; they are not represented as approved bank data definitions.
