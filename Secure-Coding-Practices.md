
---

## 8. `Secure-Coding-Practices.md`

```markdown
# Secure Coding Practices

Secure coding practices are the rules, patterns, and habits developers use to reduce the chance of introducing security vulnerabilities into applications.

← Back to [Home](Home.md)

---

## Why secure coding matters

Most application vulnerabilities are introduced while code is being written.

If developers have clear guidance, they are less likely to repeat common mistakes.

Secure coding is not only about avoiding attacks. It is also about:

- reducing technical debt
- improving reliability
- making code easier to review
- making testing more effective
- reducing emergency patching later

---

## What secure coding requires

To write secure code, a team generally needs:

1. **Secure coding standards**
2. **Trusted libraries and components**
3. **Standard secure architectures**
4. **Known common mistakes to avoid**
5. **A way to track software components**, such as an SBOM

---

## 1. Secure coding guidelines

Secure coding guidelines tell developers what to do and what to avoid.

Common examples include:

- validate all user input
- avoid unsafe memory handling
- use strong authentication
- use appropriate cryptography
- handle errors without leaking sensitive information
- avoid hard-coded secrets
- use least privilege
- log security-relevant events safely
- avoid known vulnerable patterns

### Input validation example

If an application expects a small piece of data, it should reject or safely handle input that is too large.

```mermaid
flowchart TD
  A[User sends input] --> B[Application checks size, type, and format]
  B -->|Valid| C[Process input safely]
  B -->|Invalid| D[Reject or sanitize]
  C --> E[Application continues]
  D --> F[Prevent buffer overflow or injection]
