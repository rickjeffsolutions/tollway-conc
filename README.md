# TollwayConc
> Concession agreements for toll roads are 400 pages of pain — this software reads them so your lawyers don't have to every single quarter.

TollwayConc manages the full lifecycle of toll road concession contracts between governments and private operators. It ingests the actual contract PDF, extracts every obligation, milestone, and penalty clause automatically, and puts them on a dashboard your CFO can actually read. Miss a reporting window once and lose $2M — or use this.

## Features
- Full concession contract lifecycle management: revenue-share tracking, KPI dashboards, regulatory filing calendars, and arbitration timelines in one place
- Automated obligation extraction engine parses and classifies over 340 distinct clause types across standard FIDIC, PPP, and bespoke concession frameworks
- Native integration with GovFilings API for jurisdiction-aware regulatory calendar sync
- Configurable alert system that fires warnings at 90, 30, and 7 days before any contractual deadline — because "I didn't know" is not a defense
- Arbitration timeline management with evidence packet organization and escalation tracking built in

## Supported Integrations
Salesforce, DocuSign, GovFilings API, ContractVault, SharePoint, NeuroSync, Procore, VaultBase, Jira, TollMetrics Pro, LexisNexis, S3

## Architecture
TollwayConc is a microservices-based system with a Python FastAPI core, a React frontend, and a MongoDB cluster handling every transactional obligation record and audit log the platform generates. The PDF ingestion pipeline runs as an isolated worker service that normalizes raw contract text into a structured obligation graph before anything touches the main application layer. Clause extraction models are versioned independently and hot-swapped without downtime. The whole thing is containerized, ships as a single `docker compose up`, and runs on anything with 4GB of RAM.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.