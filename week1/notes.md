# Week 1 - Secure Software Basics

## Simplified: Chapter 1 - Web Application Security Basics

This chapter introduces how to build secure web applications. You learn the basics of HTTP (the protocol browsers and servers use to talk), common mistakes that create security holes, and better patterns that help protect code.

### Key points in simple terms
- **HTTP basics**: The foundation of web apps. Requests come from clients (browsers/apps); responses come from servers.
- **GET vs POST**:
  - **GET**: Used to *ask for* data. Parameters appear in the URL (visible in browser history, logs, and can be bookmarked/cached). Good for searches or retrieving pages. Not for sensitive data or actions that change something.
  - **POST**: Used to *send* data (often in the request body). Not visible in the URL. Better for forms, logins, creating records, or any action that changes state. Still needs protection (HTTPS, validation).
- **Anti-patterns / weaknesses**: Trusting user input, not checking what comes in, building queries by string concatenation, missing output encoding, etc. These lead to injection attacks, XSS, etc.
- **Positive patterns / security controls**: Validate input early, use prepared statements or safe APIs, encode output, apply least privilege, use HTTPS.
- **Input validation (fundamental technique)**:
  - Spell-checking alone is **not** enough.
  - Also check: data type, length, range, format, and whether the value is in an allowed list (whitelist).
  - Sanitize or reject unexpected characters.
  - Validate on the server side (client-side checks can be bypassed).
  - Goal: never trust input; treat everything from outside as untrusted.

Chapters are assigned out of order — always check the module for the correct chapter numbers.

## Simplified: Chapter 10 - Secure Software Development Life Cycle (SSDLC)

This chapter explains how to prevent big security disasters by building security into the whole process of making software (not just at the end). Doing this early saves money and reduces costly fixes later.

### Key points in simple terms
- **SSDLC**: Security activities and reviews happen during design, coding, testing, deployment, and while the software is running.
- **Security roles**: Different team members (architects, developers, testers, product owners, security specialists) have responsibilities. Security is not just one person's job.
- **At what stage is security *not* a concern?**  
  Nowhere. Security matters at every stage: requirements, design, implementation, testing, release, and maintenance. Waiting until the end is expensive and often incomplete.
- **Agile teams — is security only for developers?**  
  No. In agile, the whole team shares responsibility. Product owners include security needs in user stories, testers check security scenarios, and everyone looks for risks. Developers implement the secure code, but they do not carry the entire burden alone.
- **Can you write and deploy an application that will never be compromised?**  
  No. New vulnerabilities appear, dependencies change, and attackers improve. The realistic goal is to make attacks harder, detect them quickly, and respond well (defense in depth + continuous improvement). Perfect security does not exist.

## Diagram: Vulnerability Assessment Process Flow
The diagram shows the flow for reviewing architecture and code to find security vulnerabilities. Use it as a guide for the Module One quiz. It typically covers identifying assets, threat modeling or review steps, finding issues in design and source code, and prioritizing fixes.

## Resources
- **Secure Coding Guidelines for Java SE**: Updated list of common Java security concerns with example code and safer alternatives. Review a few this week.
- **OWASP Secure Coding Practices Quick Reference Guide**: Practical list of common web application security issues and recommended practices.
- **What Is Maven?**: Maven is a build and dependency management tool for Java projects. You will use it (and tools like OWASP Dependency-Check-Maven) to build projects and scan for known vulnerabilities in libraries.
- **OWASP Dependency-Check-Maven** (optional): Open-source tool that scans Java projects for libraries with known security issues and produces an HTML report.

## Discussion draft
A local draft for the 1-1 Discussion is kept outside this repository (see personal notes or the discussions folder if copied later).
