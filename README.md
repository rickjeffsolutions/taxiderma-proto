# TaxiDerma Protocol
> Finally, someone automated the CITES paperwork hell that every taxidermist just pretends doesn't exist.

TaxiDerma Protocol manages wildlife import/export permits, CITES Appendix compliance, and formaldehyde chemical inventory for taxidermy studios and natural history specimen dealers. It auto-flags species classification mismatches before shipments cross borders and generates audit-ready documentation in seconds. If you've ever lost a $40k African lion mount to a customs hold because of a checkbox, this is the software you deserved five years ago.

## Features
- Automatic CITES Appendix I, II, and III classification lookup and cross-referencing at permit generation time
- Validates against a database of 94,000+ species common-name aliases to catch mismatches customs officers exploit
- Native integration with U.S. Fish & Wildlife Service eDecs and the EU Wildlife Trade Regulations portal
- Formaldehyde and preservative chemical inventory tracking with SDS-linked audit logs — zero manual entry
- Generates CBP Form 3-177, PWS Declaration, and full provenance chain export in under four seconds

## Supported Integrations
Salesforce, USDA APHIS e-Permits, CITES WCMC Species+ API, ShipStation, FedEx Trade Networks, SpeciLink, VaultBase, ChemTrackr, Stripe, FormidaLog, U.S. Fish & Wildlife eDecs, NaturalBase EDI

## Architecture
TaxiDerma Protocol is built as a set of decoupled microservices behind a single API gateway, with each compliance domain — CITES lookups, chemical inventory, document rendering — running independently so a bad species query never stalls a shipment in progress. Species classification data is persisted in MongoDB for flexible document-level querying across nested taxonomic hierarchies and permit metadata. Session state and permit draft caching are stored long-term in Redis, which handles the write volume without complaint. The document renderer runs in a sandboxed worker pool and outputs PDF/A-3 with embedded XML — because an auditor shouldn't need your software to read your records.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.