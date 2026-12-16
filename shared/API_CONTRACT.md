# PayWise AI — Shared API Contract

## Alignment Before Integration

Before any integration work begins, all **three team members** must review and agree on the API formats, endpoints, request/response schemas, and error structures documented in this file:

1. **AI Agent and Memory**
2. **Frontend**
3. **Backend and Integration**

Agreeing on a single source of truth up front prevents breaking changes, mismatched field names, and integration bottlenecks during the hackathon.

## Guidelines

- **Shared Schemas First:** Lock down JSON field names, data types, date formats (ISO 8601 `YYYY-MM-DD`), and currency codes (ISO 4217, e.g., `USD`) before writing integration code.
- **Reference Sample:** Use [`sample_invoice.json`](./sample_invoice.json) as the baseline invoice payload structure.
- **Change Control:** Any modification to an endpoint path, request body, response payload, or status code must be communicated to and approved by all three team members and reflected here immediately.

## Agreed Endpoints (To Be Finalized)

> Define the exact routes, HTTP methods, request payloads, response payloads, and error formats here once aligned by the team.

| Area | Endpoint | Method | Owner(s) | Status |
| :--- | :--- | :--- | :--- | :--- |
| Invoice Ingestion | `/api/invoices` | `POST` | Frontend ↔ Backend ↔ AI Agent | Pending agreement |
| Invoice Review / Decision | `/api/invoices/{id}` | `GET` | Frontend ↔ Backend | Pending agreement |
| Approval / Rejection Action | `/api/invoices/{id}/decision` | `POST` | Frontend ↔ Backend ↔ AI Agent | Pending agreement |
