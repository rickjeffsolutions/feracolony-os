# FeraCMS
> A management tool for municipal TNR programs — colony records, trapping logistics, and compliance reporting in one place

FeraCMS is an early-stage prototype aimed at animal welfare organizations running Trap-Neuter-Return programs across cities. The concept replaces the patchwork of spreadsheets most programs rely on with a purpose-built tool that tracks colonies, individual cats, volunteer activity, and grant-required reporting in a single system.

## Features
- GPS-mapped colony locations for field workers and coordinators
- Per-cat records including health notes and surgery history
- Trapping schedule and volunteer dispatch management
- Auto-generated compliance reports formatted for city animal control contracts
- Shelter intake integration design to prevent returned cats from being double-counted

## Integrations
Shelter intake API integration is part of the concept but not yet fully implemented. No third-party services are wired up in the current prototype.

## Architecture
This is a prototype codebase exploring the core data model and UI flows for colony and cat record management. The application is structured as a single-tier web app; persistent storage and any external API connections are not yet production-configured.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT