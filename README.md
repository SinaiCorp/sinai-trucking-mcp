# Sinai Trucking Solutions — public MCP integration documentation

Operated by Sinai Group LLC. North Carolina dump truck hauling for highway, NCDOT, airport and commercial construction.

**Dedicated Fleet. Scalable Capacity. Long-Term Infrastructure Partnerships.**

- Website: https://sinaicorp.com/trucking/
- MCP endpoint: https://sinaicorp.com/mcp
- Transport: Streamable HTTP (JSON responses; protocol versions 2025-11-25, 2025-06-18 and 2025-03-26)
- Registry name: `com.sinaicorp/trucking`
- Version: 1.4.3
- Privacy: https://sinaicorp.com/privacy.html

## Tools

Every tool declares a `title`, an `inputSchema` in which every parameter is described, and an `outputSchema`. Results are returned twice:

- as `structuredContent` that conforms to the tool's `outputSchema`;
- as the same JSON in a `text` content block, which keeps older clients working.

Usage examples are published with the JSON Schema `examples` keyword: whole-call examples on each `inputSchema`, and value examples on each parameter.

| Tool | Type | Example arguments |
|---|---|---|
| `get_company_profile` | read-only | `{}` |
| `get_services` | read-only | `{}` |
| `get_service_areas` | read-only | `{"city": "Raleigh", "state": "NC"}` |
| `get_fleet_capabilities` | read-only | `{}` |
| `check_fleet_availability` | read-only | `{}` |
| `request_quote` | read-only | `{"city": "Raleigh", "state": "NC", "projectType": "highway", "material": "fresh_pcc", "scope": "hauling_only", "schedule": "daily", "trucksRequired": 8, "durationDays": 45}` |
| `request_subcontracting` | read-only | `{}` |
| `check_project_eligibility` | read-only | `{"county": "Wake County", "state": "NC", "projectType": "airport", "material": "aggregate", "scope": "hauling_only", "schedule": "intermittent", "trucksRequired": 3, "durationDays": 20}` |
| `submit_project_inquiry` | write, consent-gated | two-step, see below |

Location and project arguments return a preliminary `geographicReview` and `projectReview`. These are never an address verification, an acceptance, a booking or a capacity commitment.

### `submit_project_inquiry` — explicit consent, two steps

1. **Preview.** Call with the inquiry data and `"consent": "confirmed"`. Nothing is sent. The result has `status: "confirmation_required"`, an exact `preview` of what would be sent, and a `confirmationToken` that is valid for 15 minutes.
2. **Confirm.** Show the preview to the user. Only if they explicitly approve, call again with exactly the same arguments plus `confirmationToken`. The result is `status: "submitted"`, meaning it was accepted by the form provider (Formspree), or `status: "rejected"` with a `reason`.

Never infer consent or confirm on the user's behalf. A successful response confirms acceptance by the form provider, not email receipt, availability, pricing or booking. Contact identity is not verified.

The token is tied to the exact inquiry data, so it does not work if any argument changes. Do not retry automatically after an uncertain delivery. Duplicate, per-sender, per-email and global rate limits apply. If needed, use the official project bid form: https://sinaicorp.com/trucking/project-bid/.

## Credentials

`get_company_profile` returns the company's verifiable credentials, each with its issuing authority, status, verification link and limitations:

- **Certifications:** NCDOT Small Business Enterprise (SBE); Raleigh-Durham Airport Authority Small Business Enterprise (SBE).
- **Registrations:** USDOT 4410994 (FMCSA, intrastate); North Carolina Secretary of State business registration.

The same records are published at https://sinaicorp.com/agent-content/credentials.json and explained at https://sinaicorp.com/trucking/certifications/. SBE certification is not NCDOT prequalification, a project approval or a contract award. Status is subject to continued eligibility and verification through the issuing authorities.

## Fleet & Operational Capacity

Sinai Trucking Solutions operates a dedicated, company-owned fleet of five Mack Granite GU713 dump trucks, supported by an independent carrier network that enables scalable hauling capacity for large-scale infrastructure projects.

Fleet configurations and truck allocations are coordinated according to project requirements, hauling volumes, and operational schedules. Additional capacity can be arranged to support long-term contracts and high-demand operations.

Project-specific capacity and scheduling are confirmed directly with our dispatch team.

In tool responses, `fleet.ownedDumpTrucks` counts only the company-owned fleet. Partner capacity is reported separately, with `ownership: "Independently owned and operated"` and `countedInOwnedFleet: false`.

## Changelog

- **1.4.3**
  - **Fleet messaging:** adds `positioning` and partner `ownership` / `countedInOwnedFleet` fields, and rewords the fleet summaries.
  - **Schema:** every tool now has a `title`, every input parameter has a description, and examples use the JSON Schema `examples` keyword.
  - **Structured output:** adds `outputSchema` and `structuredContent` alongside the unchanged text content.
  - **Inquiry flow:** `submit_project_inquiry` now uses the two-step preview-and-confirm flow, with a signed, expiring token and stricter phone and link checks.
  - **Compatibility:** no tools, parameter types, enums or existing result fields were removed.
- **1.4.2** — `get_company_profile` adds verifiable credentials (`credentials`, `credentialsUrl`, `credentialsPage`, `naics`, `eligibilityLimitations`) and a fleet ownership note. `get_fleet_capabilities` adds `ownershipNote`. `get_services` adds airport construction hauling. Backward compatible: no tools, inputs or existing fields were removed.

This repository contains public integration documentation only, not the private server implementation. Quotes, capacity and schedules are confirmed directly by dispatch.
