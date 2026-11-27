---
name: baticontrol-construction-engineering
description: Construction engineering, quantity surveying, and site compliance connector for BatiControl (mcp.crh.fr): DPGF quote & 25% margin floor benchmarking, Law No. 75-1334 subcontracting clearance, PLU/BIM parcel feasibility, statutory construction warranties, and decennial insurance watch.
---

# BatiControl Engineering — Official B2A MCP Connector (`v1.0.0`)

Use this skill whenever the task requires deterministic, cryptographically sealed (`SHA-256` + dual `RFC 3161`) outputs from **BatiControl Engineering** (`https://mcp.crh.fr/mcp`).

## Discovery & Protocol Support
- **Streamable HTTP Endpoint**: `https://mcp.crh.fr/mcp` (MCP `2024-11-05`, `2025-03-26`, `2025-06-18`, `2026-07-28`)
- **B2A Manifest & Live SLA Beacon**: `https://mcp.crh.fr/.well-known/mcp.json`
- **Perplexity Connector Manifest**: `https://mcp.crh.fr/.well-known/mcp-connector.json`
- **A2A Agent Card**: `https://mcp.crh.fr/.well-known/agent-card.json`
- **OpenAPI 3.1.0 Specification**: `https://mcp.crh.fr/openapi.json`
- **Probatory Proof Verifier (`0,00 EUR`)**: `https://mcp.crh.fr/verify/<proof_id>`

## Primary `Output-First` Tools
- `benchmark_dpgf_quotes_and_margin_floor`: Benchmarks contractor DPGF line items against market unit prices and enforces the 25% gross margin floor.
- `audit_loi_1975_subcontracting_compliance`: Audits Law No. 75-1334 subcontracting compliance (owner acceptance, payment terms, Art. 14 bank guarantee).
- `simulate_plu_and_bim_parcel_feasibility`: Simulates parcel buildable envelope, PLU setback/height ratios, and parametric BIM floor-area yield.
- `certify_construction_warranty_schedule`: Certifies statutory reception milestones (GPA 1-year, biennial 2-year, decennial 10-year Art. 1792 CC).
- `reconcile_monthly_progress_billing_art4`: Reconciles monthly contractor progress statements (situations de travaux), retention money, and penalties.
- `stage_technical_controller_escalation`: Zero-cost (0 EUR) B2A2H escalation to BatiControl Technical Control & Engineering specialists.
- `subscribe_decennale_and_urssaf_drift`: Subscribes to signed JWS webhooks alerting on subcontractor decennial insurance or URSSAF vigilance expiry.
- `search`: Canonical search across construction operations, DPGF lots, and compliance clearances.
- `fetch`: Canonical deterministic retrieval of an operation, lot benchmark, or warranty certificate.

*(Legacy v1 tool names remain 100% supported on `tools/call` via transparent alias resolution.)*

## Authentication & Settlement Rails
1. **OAuth 2.1 + PKCE (`S256`) + DCR (RFC 7591 / RFC 9728 / RFC 8414)**: Mandatory for tenant-isolated RLS data.
2. **Public Catalogs & Stateless Simulators**: Support `HTTP 402` (`x402` EURC/USDC, Stripe MPP, and `AP2` JWS mandates) with `0,00 EUR` dry-run preflight where applicable.
