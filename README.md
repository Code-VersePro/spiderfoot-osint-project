# OSINT-Based Digital Footprint Reconnaissance Using SpiderFoot

## Project Overview

This project demonstrates OSINT (Open-Source Intelligence) based digital footprint reconnaissance using SpiderFoot. The objective is to understand how publicly available information can be automatically collected, categorized and analyzed during a cybersecurity reconnaissance process.

## Objectives

* Understand the fundamentals of OSINT-based reconnaissance.
* Use SpiderFoot to automate the collection of publicly available information.
* Analyze information related to accounts, email addresses, domains, IP addresses and web metadata.
* Document and interpret reconnaissance findings.
* Understand the difference between information exposure and an actual security vulnerability.

## Tools & Technologies

* SpiderFoot v4.0.0
* Python 3.12
* Windows
* Web Browser
* OSINT reconnaissance techniques

## Methodology

1. Set up Python 3.12 and a virtual environment.
2. Installed the required SpiderFoot dependencies.
3. Started the SpiderFoot local web server.
4. Accessed the SpiderFoot interface through the local browser.
5. Performed an OSINT reconnaissance scan.
6. Reviewed the collected information through the Browse and Summary sections.
7. Analyzed different categories of discovered data.
8. Captured screenshots of relevant findings.
9. Documented the results in a presentation.

## Findings

The reconnaissance process demonstrated how an OSINT tool can organize publicly available information into different categories, including:

* Accounts on external sites
* Email addresses
* Domains and WHOIS information
* IP addresses and IPv6 addresses
* HTTP headers and status codes
* Human names
* Hosting provider information
* Linked URLs
* Interesting files
* Leak-related indicators

The results were treated as reconnaissance findings and not automatically as proof of a vulnerability.

## Evidence

Screenshots captured during the practical implementation are included in this repository.

The project presentation containing the methodology, observations and screenshots is also included.

## Ethical Considerations

This project is intended for educational and cybersecurity learning purposes. OSINT reconnaissance should only be performed on systems, domains or information for which appropriate authorization exists. Publicly available information should be handled responsibly and should not be used for unauthorized access, harassment or other harmful activities.

## Limitations

* The results depend on publicly available information and the modules enabled during the scan.
* OSINT findings may contain incomplete, outdated or false-positive information.
* A discovered email, account, IP address or other data element does not by itself indicate that a system has been compromised.
* Further verification is required before treating any finding as a confirmed security issue.

## Project Files

* `spiderfootpro.pptx` — project presentation
* `Screenshot (111).png` — reconnaissance evidence
* `Screenshot (112).png` — reconnaissance evidence
* `Screenshot (113).png` — reconnaissance evidence
* `Screenshot (114).png` — reconnaissance evidence
* `Screenshot (118).png` — reconnaissance evidence

## Conclusion

This project provided practical exposure to OSINT-based reconnaissance and demonstrated how SpiderFoot can automate the discovery and organization of publicly available digital footprint information. It also helped in understanding reconnaissance workflows, evidence collection and responsible interpretation of security-related findings.
