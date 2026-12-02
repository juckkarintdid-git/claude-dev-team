# Tickets

Ticket register. Used to issue the next ID and to find existing tickets.

- Next ID = highest number in this table plus one. Never reuse a number, even for a cancelled ticket.
- `{PROJECT_KEY}-000` is reserved for `/kickoff` or `/adopt`.
- Keywords: Thai and English terms, class names, and endpoints, comma separated.
- Status: `planned`, `approved`, `in-dev`, `qa`, `sit`, `uat`, `done`, `cancelled`
- Type: `kickoff`, `feature`, `bug`, `epic`, `chore`

| ID | Title | Type | Status | Related | Keywords |
|---|---|---|---|---|---|
