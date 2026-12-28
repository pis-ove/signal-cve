# Signal CVE

A personal CVE triage desk that organizes recent vulnerability records by practical urgency.

## Triage features

- A review queue that excludes CVEs marked fixed or muted
- Priority ordering that puts CISA known exploited vulnerabilities first, then sorts by CVSS score and publication date
- Personal saved CVEs and review states for Review, Investigating, Fixed, and Muted
- Browser local storage for saved items and triage states
- Search, severity, publication date, sort controls, and CSV export
- Responsive layout for desktop and mobile

## Data and privacy

The live feed comes from the public NIST NVD API, with exploited status matched from the CISA KEV catalog. Publisher attribution comes from each NVD record. Saved CVEs and review states stay in the current browser's local storage and are not synced between browsers. The hosted site itself is public.

## Run locally

Open `index.html` in a browser. Internet access is needed for the public feeds. No build step or API key is required.
