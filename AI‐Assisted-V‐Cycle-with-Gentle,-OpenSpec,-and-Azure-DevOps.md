# AI-Assisted V-Cycle with Gentle, OpenSpec, and Azure DevOps

 

# 1. What is Gentle Coding

 

Gentle-AI is an AI orchestration framework for software development.

 

It provides:

- multi-agent workflows,

- role-based agents,

- spec-driven development,

- integration with OpenSpec,

- memory/context management,

- workflow orchestration.

 

Gentle is mainly:

 

```text

Code orchestration layer

+ workflow engine

+ LLM calls

```

 

not a fully autonomous AI swarm.

 

Typical agents:

- Requirements agent

- Architecture agent

- Coding agent

- Test agent

- Review agent

 

The orchestration layer decides:

- which agent to invoke,

- in which order,

- with which context and artifacts.

 

---

 

# 2. How Gentle Fits into the V-Cycle

 

Gentle + OpenSpec can support both sides of the V-cycle.

 

## Left Side — Definition & Design

 

```text

Requirements

↓

System Design

↓

Software Design

↓

Implementation

```

 

OpenSpec manages:

- requirements,

- specifications,

- architecture decisions,

- implementation tasks.

 

Gentle orchestrates AI agents to:

- refine requirements,

- generate designs,

- generate implementation code,

- prepare verification scenarios.

 

---

 

## Right Side — Verification & Validation

 

```text

Unit Tests

↓

Integration Tests

↓

System Tests

↓

Acceptance Tests

```

 

Gentle orchestrates:

- test generation agents,

- review agents,

- verification agents.

 

Actual execution is done by external testing tools:

- pytest

- JUnit

- Playwright

- Robot Framework

- GoogleTest

etc.

 

---

 

# 3. What is Needed for Requirements Traceability

 

Gentle/OpenSpec alone do NOT provide enterprise-grade traceability.

 

The key requirement is:

 

```text

Persistent IDs everywhere

```

 

Example:

 

```text

SW-REQ-001

TEST-LOGIN-001

```

 

Requirements traceability requires:

 

## A. Requirement IDs

 

Inside OpenSpec:

 

```md

## Requirement: SW-REQ-001

 

The system shall lock the account after 5 failed login attempts.

```

 

---

 

## B. Test Linkage

 

Tests must reference the requirement IDs.

 

Example:

 

```python

@pytest.mark.requirement("SW-REQ-001")

def test_account_lockout():

```

 

Equivalent tagging exists for:

- JUnit,

- Playwright,

- C# test frameworks,

- Robot Framework,

etc.

 

---

 

## C. Traceability Matrix Generation

 

The system must generate:

 

```text

Requirement

↔ Test

↔ Pipeline Execution

↔ Result

```

 

Example:

 

```text

SW-REQ-001

↔ TEST-LOGIN-001

↔ Build #551

↔ PASS

```

 

---

 

# 4. What is Needed to Integrate Azure DevOps

 

Azure DevOps provides:

- enterprise traceability,

- requirements management,

- test plans,

- dashboards,

- audit history,

- compliance evidence,

- governance workflows.

 

---

 

# Azure DevOps Integration Flow

 

```text

OpenSpec

↓

AI syncs requirements to Azure DevOps

↓

AI generates tagged automated tests

↓

Azure Pipelines execute validation

↓

Pipeline publishes results back to Azure DevOps

↓

Traceability dashboards updated

```

 

---

 

# Required Integrations

 

## A. Azure DevOps API Integration

 

Agents must be able to:

- create Requirement work items,

- create Test Case work items,

- update relationships,

- synchronize requirement metadata,

- attach validation results.

 

---

 

## B. Azure Pipelines Integration

 

Azure Pipelines become the automation engine.

 

Pipelines execute:

- builds,

- tests,

- coverage analysis,

- report generation.

 

Example:

 

```yaml

steps:

- script: pip install -r requirements.txt

- script: pytest --junitxml=results.xml

```

 

---

 

## C. Result Publishing

 

Pipeline uploads:

- test results,

- pass/fail status,

- logs,

- coverage reports,

- artifacts.

 

Azure DevOps then links:

 

```text

Requirement

↔ Test Case

↔ Automated Execution

↔ Build Result

```

 

---

 

# 5. What Gentle Would Need to Become Enterprise-Grade

 

To fully support enterprise-level requirements tracking with Azure DevOps, Gentle would need additional capabilities.

 

---

 

# A. Azure DevOps Connector Agent

 

Responsibilities:

- create/update Azure work items,

- synchronize OpenSpec requirements,

- manage requirement-test relationships,

- publish execution status.

 

---

 

# B. Traceability Agent

 

Responsibilities:

- maintain Requirement ↔ Test mappings,

- detect uncovered requirements,

- generate traceability matrices,

- perform impact analysis.

 

---

 

# C. Compliance / Review Agent

 

Responsibilities:

- verify all requirements have linked tests,

- validate process rules,

- enforce engineering governance.

 

Example rule:

 

```text

Every SW requirement must have:

- ID

- linked test

- verification result

- approval status

```

 

---

 

# D. Azure Pipeline Skills

 

Gentle would need tooling integration for:

- triggering Azure Pipelines,

- reading pipeline status,

- parsing test results,

- parsing coverage reports,

- analyzing execution logs.

 

Example flow:

 

```text

Coding agent creates feature

↓

Gentle triggers Azure Pipeline

↓

Azure runs tests

↓

Gentle reads failures

↓

Fix agent proposes corrections

```

 

---

 

# E. Standardized Metadata Templates

 

Templates for:

- requirements,

- test tags,

- work item mappings,

- verification attributes,

- coverage metadata.

 

---

 

# F. Persistent Artifact Relationship Graph

 

A central relationship model tracking:

 

```text

Requirement

↔ Design

↔ Code

↔ Test

↔ Build

↔ Release

```

 

This is the main missing capability required for enterprise-grade traceability today.

 

---

 

# Final Architecture

 

```text

OpenSpec

  → source of specifications

 

Gentle

  → orchestrates AI agents

 

Azure DevOps

  → enterprise traceability + governance

 

Azure Pipelines

  → automated validation and execution

 

Testing frameworks

  → actual verification engines

```

 

 

--------------------------------------------------------

Best regards

 

Alejandro Becerril

Serial Risk Managment
A ANS B2P SRM

 

AUMOVIO Germany GmbH

Siemensstraße 12, D-93055 Regensburg

 

Tel:            [+49 941 790 6435](tel:+499417906435)

Mobile:    [+49 170 9194 852](tel:+491709194852)

E-Mail:     [Alejandro.Becerril-Bernal@aumovio.com](mailto:Alejandro.Becerril-Bernal@aumovio.com)

 


Internal