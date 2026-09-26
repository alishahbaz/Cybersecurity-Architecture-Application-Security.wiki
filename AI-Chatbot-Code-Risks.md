# AI & Chatbot Code Risks

Chatbots and large language models can be very helpful for application development. They can generate code, explain code, and help debug issues quickly.

However, they also introduce new security and privacy risks.

← Back to [Home](Home)

---

## Why teams use AI for code

AI coding assistants are useful because they can:

- generate boilerplate code
- help write routines
- suggest fixes
- explain unfamiliar code
- help debug errors
- accelerate prototyping
- reduce time spent on repetitive tasks

For example, a developer could ask an AI to write a Python routine to calculate change-making combinations. The tool may return working code very quickly.

That is powerful.

But powerful does not automatically mean safe.

---

## The good side

When used properly, AI can help developers:

- write code faster
- learn new languages or frameworks
- find obvious bugs
- improve code readability
- reduce repetitive work
- focus more on architecture and design

AI can also help security teams by:

- summarizing vulnerability reports
- explaining attack patterns
- helping review logs
- supporting incident response documentation

The key is that AI should be treated as a **fast assistant**, not a fully trusted source.

---

## The risks

There are two major risk areas:

1. **AI-generated code may contain vulnerabilities**
2. **Pasting proprietary code into AI tools may leak intellectual property**

---

## Risk 1: Vulnerabilities in AI-generated code

When an AI generates code, it may produce code that looks correct but contains security issues.

Possible problems include:

- unsafe input handling
- weak validation
- insecure authentication logic
- improper error handling
- outdated or deprecated library usage
- hardcoded secrets
- injection vulnerabilities
- unsafe deserialization
- missing authorization checks
- accidental backdoors or data exfiltration patterns

The risk is higher when the generated code is long or complex, because developers may not manually inspect every line.

### AI code risk diagram

```mermaid
flowchart TD
  Dev[Developer] --> Prompt[Ask AI to generate or debug code]
  Prompt --> AI[Chatbot or LLM]
  AI --> Code[Generated or suggested code]
  Code --> App[Application]

  Code --> Risk1[May contain vulnerabilities]
  Code --> Risk2[May contain unsafe patterns]
  Code --> Risk3[May use outdated practices]