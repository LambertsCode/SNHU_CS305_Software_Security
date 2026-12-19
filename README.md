#SNHU_CS305_Software_Security

This repository contains my work for CS 305 (Software Security): Project Two, the Practices for Secure Software Report, for Artemis Financial's RESTful web application.

Client and Requirements

Artemis Financial is a consulting company that builds individualized financial plans for its customers, covering savings, retirement, investments, and insurance. They wanted to modernize their operations and needed their custom web application secured before it went into wider use. The specific requirements were to protect data in transit, add a checksum feature so file integrity could be verified, move the application from HTTP to HTTPS, and find and fix vulnerabilities in the code and its dependencies.

Finding Vulnerabilities, and Why Secure Coding Matters

I did well at working through the code methodically. I used a vulnerability assessment process flow to review areas like input validation, APIs, cryptography, client/server communication, error handling, and code quality, and I paired that manual review with an OWASP Dependency-Check scan of the project's libraries. That combination caught issues a single approach would have missed.

Secure coding matters because the cost of a breach is far higher than the cost of building security in from the start. For a financial company like Artemis, security protects customer data, keeps them compliant with regulations, and preserves the trust their business depends on. A single breach can mean lost clients, legal penalties, and lasting damage to the company's reputation.

Challenging or Helpful Parts of the Assessment

The most challenging part was interpreting the Dependency-Check report. It flagged many CVEs, and I had to work out which ones actually applied to how the application used each library and which were false positives. That same report was also the most helpful part, because it showed me how much risk can come from third-party dependencies rather than code I wrote myself.

Increasing Layers of Security

I added layers of security by:

Implementing a SHA-256 checksum to verify data integrity
Generating a self-signed certificate with Java Keytool and configuring the application to run over HTTPS
Updating vulnerable dependencies identified by the Dependency-Check scan

In the future, I would assess vulnerabilities by combining static analysis tools like OWASP Dependency-Check with manual code review against the OWASP Top 10 and the CVE/NVD databases. To decide on mitigations, I would rank each finding by severity and likelihood of exploitation, then fix the highest-risk issues first.

Verifying Functionality and Security

To confirm the application still worked, I ran it after refactoring and checked that it loaded over HTTPS and that the checksum endpoint returned the correct SHA-256 hash for the given data. To check whether I had introduced new vulnerabilities, I re-ran the OWASP Dependency-Check scan on the refactored code and compared the results against the original report.

Useful Resources, Tools, and Practices

OWASP Dependency-Check for scanning project dependencies against known CVEs
Java Keytool for generating certificates and keystores
Java's MessageDigest class for hashing with SHA-256
Spring Boot and Maven for building and managing the application
The OWASP Top 10 and NVD as references for understanding and prioritizing vulnerabilities
The practice of scanning before and after every change, so security is checked continuously rather than once

What I Would Show Employers

I would show the refactored code alongside my Practices for Secure Software Report. Together they show that I can review an existing application for vulnerabilities, use industry-standard tools to find and document risks, and implement fixes such as HTTPS and checksum verification without breaking functionality. This is directly relevant to any role that involves building or maintaining secure software.
