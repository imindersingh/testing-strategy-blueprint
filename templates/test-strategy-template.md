# Test Strategy Template

A structured template for producing an organisation or product-level 
test strategy. Designed to be completed collaboratively — 
not by QE in isolation.

**How to use this template:**
- Sections marked [QE] can be led by quality engineering
- Sections marked [JOINT] require input from engineering, product, and QE
- Sections marked [BUSINESS] require input from leadership and business stakeholders
- Remove this guidance block before publishing

---

# Test Strategy: [Organisation / Product / Domain Name]

**Version:** [1.0]  
**Status:** [Draft / Approved / Active]  
**Owner:** [Name and Role]  
**Approved by:** [Names]  
**Last reviewed:** [Date]  
**Review cadence:** [Quarterly / Bi-annually]

---

## 1. Purpose and Scope [JOINT]

### Purpose

This strategy defines how [organisation / product area] approaches 
quality engineering — what we test, why, at which layers, 
with what tools, and who is responsible for each part.

### Scope

**In scope:**
- [Teams / products / services this strategy covers]

**Out of scope:**
- [What is explicitly excluded and why]

### Who This Strategy Is For

- [Audience 1 — e.g. QE practitioners: for day-to-day guidance]
- [Audience 2 — e.g. Engineering managers: for quality standards and expectations]
- [Audience 3 — e.g. Leadership: for quality investment decisions]

---

## 2. Business Context and Goals [BUSINESS + JOINT]

### Business Goals This Strategy Supports

| Business Goal | Quality Implication | Priority |
|---|---|---|
| [e.g. Reduce production incidents by 30%] | [e.g. Improve pre-production defect detection] | High |
| [e.g. Increase deployment frequency] | [e.g. Automate regression, reduce manual cycle time] | High |
| [e.g. Achieve ISO 27001 certification] | [e.g. Security test integration and evidence] | Medium |

### Quality Definition for This Context

*What does quality mean specifically for this system and business?*

[Write 2-3 sentences describing what quality means here — 
in terms of customer impact, business risk, and engineering outcomes. 
Not generic — specific to this context.]

### The Cost of Quality Failure

*What happens when quality fails here?*

- **Customer impact:** [describe]
- **Commercial impact:** [describe]
- **Regulatory impact:** [if applicable]
- **Reputational impact:** [describe]

---

## 3. Testing Principles [QE + JOINT]

*The beliefs that guide testing decisions in this organisation. 
Adapt from the [Core Testing Principles](../01-foundations/core-testing-principles.md) 
or write your own.*

1. **[Principle name]:** [Description]
2. **[Principle name]:** [Description]
3. **[Principle name]:** [Description]
4. **[Principle name]:** [Description]
5. **[Principle name]:** [Description]

---

## 4. Test Strategy — Layers and Approach [QE + JOINT]

### Testing Pyramid

*Describe the target shape and current state. Be honest about gaps.*

| Layer | Target % of Suite | Current State | Owner | Tooling |
|---|---|---|---|---|
| Unit | 60-70% | [current %] | Developer | [Framework] |
| Integration | 15-20% | [current %] | Dev + QE | [Framework] |
| Contract | 5-10% | [current %] | Dev + QE | Pact / PactFlow |
| API / Service | 10-15% | [current %] | QE | [RestAssured / requests / other] |
| UI / E2E | 5-10% | [current %] | QE | Playwright |
| Performance | — | [state] | QE + DevOps | [k6 / Gatling / JMeter] |
| Security | — | [state] | QE + Security | [OWASP ZAP / Snyk / other] |

### Shift Left — Quality in Development

*How quality is embedded in the development process.*

| Practice | Status | Owner |
|---|---|---|
| Testable acceptance criteria in stories | [Active / Planned / Not yet] | Product + QE |
| Three-amigos / story refinement with QE | [Active / Planned / Not yet] | QE |
| Developers write unit tests | [Active / Planned / Not yet] | Engineering |
| Test coverage in PR review | [Active / Planned / Not yet] | Engineering + QE |
| QE in architecture reviews | [Active / Planned / Not yet] | QE |

### Shift Right — Quality in Production

*How quality is validated after release.*

| Practice | Status | Owner |
|---|---|---|
| Production smoke tests | [Active / Planned / Not yet] | QE + DevOps |
| Synthetic monitoring | [Active / Planned / Not yet] | QE + DevOps |
| Feature flags / canary deployment | [Active / Planned / Not yet] | Engineering |
| Observability and alerting | [Active / Planned / Not yet] | Engineering + DevOps |
| Blameless postmortems | [Active / Planned / Not yet] | Engineering |

---

## 5. Automation Strategy [QE]

### What We Automate and Why

*Not everything is automated. This section defines the automation decision criteria.*

**We automate when:**
- The scenario is executed more than [X] times per sprint
- The scenario is stable (behaviour does not change frequently)
- The failure of this scenario has significant impact
- Automation at this layer is technically feasible and reliable

**We do not automate when:**
- The UI or API is in a period of rapid, unstable change
- The scenario is only relevant in specific conditions (e.g. quarterly events)
- Manual exploratory testing provides more value
- The maintenance cost would exceed the detection value

### Framework and Tooling

| Testing Layer | Primary Framework | Language | Secondary / Alternatives |
|---|---|---|---|
| API / Service | RestAssured | Java | requests (Python), RestAssured.Net (C#) |
| UI / E2E | Playwright | TypeScript | — |
| Performance | [k6 / Gatling] | [JS / Scala] | — |
| Contract | Pact | [Language] | — |
| Unit | [JUnit 5 / pytest / Jest] | [Java / Python / TS] | — |

**Framework selection principles:**
- Align to the engineering organisation's primary languages
- Prioritise tools that developers can contribute to
- Evaluate on ease of use, maintainability, and community support

---

## 6. Non-Functional Testing [QE + JOINT]

### Performance Testing

*How we approach performance — targets, tooling, integration.*

- Performance targets: [e.g. 95th percentile response time < 2s at 1000 concurrent users]
- When performance tests run: [CI / nightly / release candidate]
- Who owns performance testing: [QE / QE + DevOps]
- Current performance baseline: [link to results]

### Security Testing

*How security is integrated into the testing approach.*

- SAST: [Tool and when it runs]
- DAST: [Tool and when it runs]
- Dependency scanning: [Tool and when it runs]
- Penetration testing: [Frequency and ownership]

### Accessibility Testing

*Approach to accessibility validation.*

- WCAG standard target: [2.1 AA / 2.2 AA]
- Automated accessibility checks: [Tool — e.g. Axe, Lighthouse]
- Manual accessibility review: [Frequency and process]

---

## 7. CI/CD Integration [QE + DevOps]

### Quality Gates

| Gate | Trigger | Tests Run | Pass Criteria |
|---|---|---|---|
| Fast gate | Every PR | Unit + contract | 100% pass, no new critical security issues |
| Integration gate | Merge to main | Integration + API | 100% pass |
| Release gate | Release candidate | Full suite + performance baseline | Defined thresholds |
| Production gate | Post-deployment | Smoke tests | 100% pass |

### Pipeline Quality Standards

- Fast gate target duration: [< X minutes]
- Full suite target duration: [< X minutes]
- Flakiness tolerance: [< X% false failures]
- Bypass policy: [Describe — approval required, ticket raised, etc.]

---

## 8. Operating Model [QE + Engineering]

### Team Structure

*How QE is structured — embedded, centralised, hybrid.*

[Describe the model — reference [team-topologies-for-qe.md](../../qe-transformation-playbook/03-operating-model/team-topologies-for-qe.md) if using the hybrid model]

### Roles and Ownership

| Activity | Developer | QE | Engineering Manager | Product |
|---|---|---|---|---|
| Unit tests | Own | Enable | Hold accountable | — |
| Integration tests | Co-own | Co-own | — | — |
| API / E2E tests | Contribute | Own | — | — |
| Release decision | Input | Input | Accountable | Input |
| Quality metrics | — | Produce | Own | Informed |

### Ways of Working

- Story refinement: [Three-amigos or equivalent — describe]
- Definition of done: [Quality criteria included — list key ones]
- PR review: [Quality review included — describe expectations]
- Retrospectives: [Quality standing item — yes / no]

---

## 9. Metrics [QE + JOINT]

### Outcome Metrics

| Metric | Baseline | Target | Measurement |
|---|---|---|---|
| Defect escape rate | [X%] | [X%] | Monthly |
| Change failure rate | [X%] | [X%] | Monthly |
| Mean time to detect | [X hours] | [X hours] | Monthly |
| Team quality confidence | [X/10] | [X/10] | Per sprint |

### Health Metrics

| Metric | Current | Target |
|---|---|---|
| Pipeline reliability | [X%] | >95% |
| Pipeline duration (fast) | [X min] | <10 min |
| Flakiness rate | [X%] | <2% |
| Skip rate | [X%] | 0% |

---

## 10. Continuous Improvement [QE + JOINT]

### Improvement Time Allocation

*Protected time for quality improvement work:*  
[X%] of team capacity per sprint allocated to:
- Test suite maintenance and debt
- Framework improvement
- Tooling evaluation and adoption
- Skills development

### Review Cadence

| Review | Frequency | Participants | Focus |
|---|---|---|---|
| Suite health | Monthly | QE team | Flakiness, skips, pyramid shape |
| Strategy review | Quarterly | QE + Eng leadership | Metrics, outcomes, adjustments |
| Annual strategy review | Annually | All stakeholders | Direction, investment, major changes |

---

## 11. Appendix

### Glossary

*Common terms and their definitions for this organisation — 
to establish the common language.*

| Term | Definition |
|---|---|
| [Term] | [Definition] |

### Related Documents

- [Test plan template link]
- [QE transformation playbook link]
- [Framework documentation link]

---

*Strategy version: [X] | Review date: [Date] | Owner: [Name]*
