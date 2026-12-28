# Signal CVE

A clean, responsive vulnerability dashboard that brings recent CVE disclosures and the CISA Known Exploited Vulnerabilities catalog together.

## Features

- Recent disclosures from the public NIST NVD API (last 7 days by default)
- CVSS severity summaries and per-record scores
- CISA KEV flags to surface vulnerabilities known to be exploited in the wild
- Search across CVE IDs, descriptions, products, and source publishers
- Severity, timeframe, and KEV-only filters
- CSV export of the current filtered results
- Direct links to the NVD record for verification and remediation context
- Responsive layout with graceful feed error handling

## Run locally

Open `index.html` in a browser. The dashboard uses public APIs directly and needs an internet connection. No API key or build step is required. The NVD service may rate limit rapid repeated requests; use the refresh control thoughtfully.

## Sources

- [NIST National Vulnerability Database API](https://nvd.nist.gov/developers/vulnerabilities)
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- CVE publisher attribution is shown from each NVD record's `sourceIdentifier` field when available.

This dashboard is an aggregation aid. Confirm affected versions and remediation guidance in the publisher's advisory before making operational decisions.
