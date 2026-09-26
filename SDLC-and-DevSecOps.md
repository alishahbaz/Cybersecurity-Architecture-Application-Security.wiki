
# SDLC & DevSecOps

This page explains how application security fits into the software development lifecycle, and why modern teams use DevSecOps instead of waiting until the end to add security.

← Back to [Home](Home.md)

---

## Traditional SDLC

A traditional software development lifecycle often looks like a linear process:

1. **Design** the application
2. **Code** the application
3. **Test** the application
4. **Release** the application
5. **Operate** the application in production

In many organizations, development and operations were treated as separate groups. Developers built the software, then handed it to operations. This created an “over the wall” mentality.

### Traditional model

```mermaid
flowchart LR
  subgraph Dev [Development]
    D[Design] --> C[Code] --> T[Test]
  end

  subgraph Ops [Operations]
    R[Release] --> O[Operate]
  end

  T -->|Throw over the wall| R
