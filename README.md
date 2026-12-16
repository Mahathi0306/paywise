# PayWise AI

**PayWise AI** is a buyer-side, AI-powered **Accounts Payable (AP) Agent** built for our hackathon. It automates invoice ingestion, validation, purchase-order matching, risk/anomaly checks, and approval workflows while learning from historical vendor and buyer decisions.

## Team Responsibilities

The project is divided across three core tracks:

1. **AI Agent and Memory**
   - Extract and normalize structured data from incoming invoices.
   - Match invoices against purchase orders, policies, and historical patterns.
   - Maintain persistent agent memory (vendor preferences, past discrepancies, approval precedents) and generate clear audit reasoning.

2. **Frontend**
   - Build the buyer-side user interface for uploading, reviewing, and managing invoices.
   - Surface AI agent findings, confidence indicators, discrepancy flags, and approval/rejection controls.
   - Consume the agreed backend APIs defined in `shared/API_CONTRACT.md`.

3. **Backend and Integration**
   - Implement the core API server, request validation, and persistence layer.
   - Orchestrate communication between the Frontend, the AI Agent and Memory layer, and external/mock ERP or payment systems.
   - Enforce the shared data models and endpoints documented in `shared/API_CONTRACT.md`.

## Repository Structure

```text
paywise/
├── frontend/          # Buyer-side UI application
├── backend/           # API server and system integration
├── shared/            # Agreed API contracts and shared data schemas
│   ├── API_CONTRACT.md
│   └── sample_invoice.json
├── sample_invoices/   # Raw sample invoice files for testing
├── README.md
└── .gitignore
```

## Integration Note

All three team members must align on the request/response formats in [`shared/API_CONTRACT.md`](./shared/API_CONTRACT.md) before integrating components.
