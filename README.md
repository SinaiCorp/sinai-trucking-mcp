## Version: 1.5.6

### Changelog

#### 1.5.6 — December 11, 2026

- **Contractor credentials:** Added NCDOT Subcontractor Prequalification (work codes `000050` and `000055`, Vendor ID `0000139713`), alongside the existing NCDOT SBE and RDU Airport Authority SBE credentials.

- **Contact:** [dispatch@sinaicorp.com](mailto:dispatch@sinaicorp.com) is the primary email; [sinaigroup.us@gmail.com](mailto:sinaigroup.us@gmail.com) is also accepted (`alternateEmail` in `get_company_profile`).

- **Languages:** `get_company_profile` accepts `language` (`en`, `es`, `ar`, or `all`; default `all`).

- **Expanded material coverage:** Added `hot_mix_asphalt`, `unsuitable_soil` (undercut, muck, wet soil), and `contaminated_soil` to `request_quote` and `check_project_eligibility`. Contaminated soil hauling is limited to non-hazardous materials, subject to waste characterization, an approved receiving facility, and applicable permits and insurance requirements.

- **Expanded project types:** Added `utility`, `public_works`, and `renewable_energy` (solar farm construction).

- **Service details:** `get_services` adds `pricingBasis` (hourly, per ton, or per load), `planningGuideUrl` (dump truck capacity planning guide), and `excludedWork`.

- **Service terms:** Expanded terminology covering aggregates (#57, #67, #78M, ABC, screenings, riprap), mill and overlay, RAP, earthwork, and NCDOT lettings.

- **Fleet:** Fleet ownership is now distinguished from availability (`fleetAvailabilityBasis`); dispatch confirms the trucks assigned to each project.

- **Coverage policy:** Long-term contracts outside North Carolina (60+ working days) are reviewed case by case, subject to applicable interstate operating authority and regulatory requirements.

- **Compatibility and security:** All nine MCP tools, structured outputs, and the two-step consent requirement are preserved. All changes are additive and backward-compatible; existing tool contracts are preserved.
