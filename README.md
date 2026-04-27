# Artemis Financial Security Assessment

## Overview

This project focused on improving the security of an application for Artemis Financial. The goal was to identify vulnerabilities and refactor the application to use secure communication and stronger cryptographic practices. The main issue was that the application was not using secure protocols or modern hashing techniques, which left it exposed to potential data integrity and interception risks.

## What I Did Well

I focused on applying practical security improvements instead of just identifying issues. This included implementing SHA-256 for data integrity and enabling HTTPS using TLS. Coding securely is important because even small gaps can be exploited, especially in financial systems. Strong security reduces risk, protects sensitive data, and helps maintain trust in the system.

## Challenges

One of the more challenging parts was working through vulnerability scanning and understanding which issues actually mattered. Tools can generate a lot of noise, so figuring out what to prioritize is important. At the same time, this was one of the more useful parts of the project because it reflects how security work happens in real environments.

## Security Improvements

I added multiple layers of security by implementing SHA-256 hashing and enabling TLS for encrypted communication. In the future, I would continue using tools like OWASP Dependency Check, along with static analysis and CI/CD pipeline integrations, to identify vulnerabilities early and prioritize fixes based on severity.

## Validation

After refactoring, I tested the application to make sure everything still worked as expected. This included verifying checksum generation and confirming the HTTPS endpoint was accessible. I also attempted to run vulnerability scans to ensure no new issues were introduced. In practice, this process would be repeated continuously as part of a deployment pipeline.

## Tools & Practices

* OWASP Dependency Check
* Java Keytool (certificate generation)
* SHA-256 hashing
* Secure coding practices (encryption, input validation)

These are all tools and practices that translate directly into real-world engineering work.

## Portfolio Value

This project demonstrates my ability to identify security issues, apply fixes, and think through secure system design. It shows not just tool usage, but how to make decisions around risk, implementation, and validation. This is directly relevant to roles involving infrastructure, backend systems, and application security.
