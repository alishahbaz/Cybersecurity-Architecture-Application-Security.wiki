# Application Security

Application security is the practice of building, testing, operating, and protecting software so that it can resist attacks, handle sensitive data safely, and limit the impact of bugs.

← Back to [Home](Home.md)

---

## Why care about application security?

The simple reason is that software is rarely perfect.

Every application of meaningful complexity will have bugs. Some of those bugs are only functional problems, but some become **security vulnerabilities**.

That means:

- if an application processes user input, it may be vulnerable to injection attacks
- if it handles authentication, it may be vulnerable to credential abuse
- if it uses libraries, it may inherit vulnerabilities from those libraries
- if it connects to other systems, it can become a gateway into a larger network

Application security helps reduce the chance that these weaknesses are exploited.

---

## The cost problem

One of the most important ideas in this section is cost.

Vulnerabilities are often introduced early, especially during coding. However, they are often discovered later, during testing, release, or production.

The later a vulnerability is found, the more expensive it is to fix.

| Stage | Cost idea | Why |
|---|---:|---|
| Coding | 1x | Bug is local, easy to understand, and cheap to fix |
| Testing | Higher | More rework, testing, and coordination needed |
| Release | Much higher | Deployment, communication, and possible rollback required |
| Production | Up to 640x | Incident response, patching, customer impact, reputation, and compliance risk |

This is why modern application security emphasizes **shift-left**: moving security work earlier in the process.

---

## Core principles

Application security is not only about running scanners at the end of a project. It is about:

- designing securely
- writing secure code
- using trusted components
- testing continuously
- automating security checks
- responding quickly to new vulnerabilities
- learning from past mistakes

---

## How the wiki is organized

| Topic | Page |
|---|---|
| Why application security matters | [Application Security](Application-Security.md) |
| SDLC, DevOps, and DevSecOps | [SDLC & DevSecOps](SDLC-and-DevSecOps.md) |
| Secure coding practices | [Secure Coding Practices](Secure-Coding-Practices.md) |
| SAST and DAST | [Vulnerability Testing](Vulnerability-Testing.md) |
| AI-generated code risks | [AI & Chatbot Code Risks](AI-Chatbot-Code-Risks.md) |
| Useful resources | [References](References.md) |

---

## Simple application security model

```mermaid
flowchart TD
  A[Business requirements] --> B[Secure design]
  B --> C[Secure coding]
  C --> D[Automated testing]
  D --> E[Release]
  E --> F[Operate and monitor]
  F --> G[Feedback and improvement]
  G --> B

  H[Security controls] -.-> B
  H -.-> C
  H -.-> D
  H -.-> E
  H -.-> F
