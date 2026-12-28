# Signal CVE

A personal CVE desk with direct software search and a short, risk-ranked daily focus list.

## Search

Enter a product, platform, or vendor in the search bar. The app searches NVD's CVE catalog by keyword and adds GitHub reviewed advisories when the search is a single open source package name. Results are merged by CVE ID. Results show NVD and GitHub source links, affected products, CVSS severity, CISA KEV status, and FIRST EPSS likelihood.

## Focus list

The focus list includes CVEs confirmed in CISA KEV, critical CVEs, and high severity CVEs with EPSS of at least 10 percent or an EPSS percentile of at least 90. The full recent feed remains available under All CVEs. Items are sorted by confirmed exploitation, then EPSS, CVSS, and publication date.

## Sources

- NIST National Vulnerability Database for CVE records, descriptions, affected products, and CVSS
- GitHub's reviewed Global Security Advisories for additional open source advisories and package ranges
- CISA Known Exploited Vulnerabilities catalog for confirmed exploitation
- FIRST EPSS for estimated exploitation likelihood over the next 30 days

Triage statuses stay in this browser's local storage. The hosted site is public.

## Run locally

Open `index.html` in a browser. Internet access is needed for the public feeds. No build step or API key is required. Public API availability and rate limits can affect refreshes.
