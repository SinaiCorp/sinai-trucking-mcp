# Sinai Trucking Solutions — public MCP integration documentation

Operated by Sinai Group LLC. North Carolina dump truck hauling.

- Website: https://sinaicorp.com/trucking/
- MCP endpoint: https://sinaicorp.com/mcp
- Transport: Streamable HTTP
- Registry name: `com.sinaicorp/trucking`
- Version: 1.4.2
- Privacy: https://sinaicorp.com/privacy.html

## Tools

Read-only: `get_company_profile`, `get_services`, `get_service_areas`, `get_fleet_capabilities`, `check_fleet_availability`, `request_quote`, `request_subcontracting`, `check_project_eligibility`.

Write action: `submit_project_inquiry`. Discover the current input schema with `tools/list`. Show the exact contact and project data and obtain explicit permission before submitting via Formspree. Never infer consent. A successful response confirms acceptance by the form provider, not email receipt, availability, pricing or booking. Identity is not verified. Do not retry automatically after an uncertain delivery. Duplicate and rate limits apply. Use the official project bid form if necessary: https://sinaicorp.com/trucking/project-bid/.

## Credentials

`get_company_profile` returns the company's verifiable credentials, each with its issuing authority, status, verification link and limitations:

- **Certifications:** NCDOT Small Business Enterprise (SBE); Raleigh-Durham Airport Authority Small Business Enterprise (SBE).
- **Registrations:** USDOT 4410994 (FMCSA, intrastate); North Carolina Secretary of State business registration.

The same records are published at https://sinaicorp.com/agent-content/credentials.json and explained at https://sinaicorp.com/trucking/certifications/. SBE certification is not NCDOT prequalification, a project approval or a contract award. Status is subject to continued eligibility and verification through the issuing authorities.

## Fleet & Operational Capacity

Sinai Trucking Solutions operates a dedicated fleet of 5 Mack Granite GU713 dump trucks, supported by an independent carrier network that enables scalable hauling capacity for large-scale infrastructure projects.

Fleet configurations and truck allocations are coordinated according to project requirements, hauling volumes, and operational schedules. Additional capacity can be arranged to support long-term contracts and high-demand operations.

Project-specific capacity and scheduling are confirmed directly with our dispatch team.

## Changelog

- **1.4.2** — `get_company_profile` adds verifiable credentials (`credentials`, `credentialsUrl`, `credentialsPage`, `naics`, `eligibilityLimitations`) and a fleet ownership note; `get_fleet_capabilities` adds `ownershipNote`; `get_services` adds airport construction hauling. Backward compatible: no tools, inputs or existing fields were removed.

This repository contains public integration documentation only, not the private server implementation. No live fleet availability or binding quotes are provided.
