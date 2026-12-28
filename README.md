# Signal CVE

A personal CVE triage desk that brings together recent records from multiple trusted sources and keeps the default queue short.

## Sources

- NIST NVD for CVE records, descriptions, affected products, and CVSS
- GitHub's reviewed Global Security Advisories for additional open source advisories and package ranges
- CISA Known Exploited Vulnerabilities catalog for confirmed exploitation
- FIRST EPSS for the estimated probability of exploitation in the next 30 days

NVD and GitHub advisory records are merged by CVE ID. NVD remains the main record link. CISA KEV and FIRST EPSS add prioritization signals.

## Focus list

The focus list includes CVEs confirmed in CISA KEV, critical CVEs, and high severity CVEs with EPSS of at least 10 percent or an EPSS percentile of at least 90. The full recent feed remains available under All CVEs. Items are sorted by confirmed exploitation, then EPSS, CVSS, and publication date.

Personal saved CVEs and statuses stay in this browser's local storage. They do not sync between browsers. The hosted site is public.

## Run locally

Open `index.html` in a browser. Internet access is needed for the public feeds. No build step or API key is required. Public API availability and rate limits can affect refreshes.
