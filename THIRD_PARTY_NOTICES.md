# Third-Party Open Source Notices

This project incorporates architectural concepts and/or components inspired by or derived from the following open-source projects. All original licenses and copyright notices are preserved.

## PentestGPT
- **Source:** https://github.com/GreyDGL/PentestGPT
- **License:** MIT License
- **Copyright:** Copyright (c) GreyDGL / PentestGPT Authors
- **Modifications in this project:** Removed third-party telemetry (`langfuse`), replaced aggressive CTF prompts with non-destructive defensive audit prompts, added strict evidence verification, scope enforcement, and hard budget/time controls.

## ProjectDiscovery Tools (`httpx`, `nuclei`)
- **Source:** https://github.com/projectdiscovery
- **License:** MIT License
- **Usage:** Executed inside the isolated container in non-intrusive, rate-limited mode for deterministic Stage 1 discovery.

## Nmap
- **Source:** https://nmap.org
- **Usage:** Invoked as an external CLI binary inside the isolated container for gentle service/port discovery.

## Podman
- **Source:** https://podman.io
- **License:** Apache License 2.0
- **Usage:** Default open-source container runtime without commercial seat restrictions.
