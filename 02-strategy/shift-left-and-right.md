# Shift Left and Shift Right

Testing strategy conversations focus almost exclusively on shift left — 
moving quality activities earlier in the development lifecycle. 
This is correct and important. It is also incomplete.

The organisations with the highest confidence in what they ship 
test thoroughly before release and monitor rigorously after it. 
Both directions matter. A strategy that only shifts left 
has a blind spot for everything that happens after deployment.

---

## Shift Left — Testing Earlier

Shift left means quality thinking begins at the start of a feature's 
life — at requirements, at design, at the first line of code — 
rather than arriving as a phase after development is complete.

### Why it matters

The cost of fixing a defect increases significantly the later it is found. 
A defect caught during design costs a conversation. 
A defect caught in development costs a fix and a test. 
A defect caught in QA costs a cycle of rework. 
A defect in production costs engineering time, customer impact, 
incident management, and reputational cost.

Shift left is about cost as much as quality. 
The organisations that test early are the ones with the 
lowest cost of change — not because they do less testing, 
but because they do it where it is cheapest.

### What shift left looks like in practice

**At requirements:**
- Acceptance criteria are testable — specific, unambiguous, 
  with error paths defined
- Non-functional requirements (performance, accessibility, security) 
  are captured alongside functional requirements
- QE reviews stories before sprint planning — 
  not to approve them, but to identify testability gaps early

**At design:**
- Testability is a first-class design consideration
- Architecture decisions consider how components will be tested
- New services are designed with observable interfaces — 
  logging, health endpoints, metrics
- QE contributes to design reviews and architecture decisions

**At development:**
- Developers write unit tests alongside production code
- Integration tests cover external dependencies at the interface level
- Test-driven development (TDD) applied to complex business logic
- PR reviews include test coverage as a standard dimension

**At code review:**
- Test coverage reviewed alongside functionality
- Missing error path tests flagged before merge
- Test code quality held to the same standard as production code

### The shift left skill requirement

You cannot shift left without the capability to do it. 
Developers who have not been supported in writing good unit tests 
will not write them — not because they are unwilling, 
but because the skill and habit have not been built.

Shift left requires:
- Developer testing skills — QE enables these through coaching, 
  pairing, and tooling
- Automation capability at the API and integration layer — 
  QE builds and maintains these
- Pipeline infrastructure that makes test execution fast and reliable — 
  QE and DevOps own this together
- A definition of done that includes test coverage — 
  QE and engineering managers agree and enforce this

---

## Shift Right — Testing in Production

Shift right is the practice of validating software behaviour in 
production or production-like conditions, after deployment. 
It is not an admission that pre-production testing is insufficient. 
It is an acknowledgement that production is the only environment 
that perfectly represents reality — and that some classes of 
failure can only be detected there.

### Why it matters

No pre-production environment perfectly replicates production:
- Real traffic patterns and data volumes differ
- Infrastructure and configuration differences exist
- Third-party integrations behave differently in production
- User behaviour is unpredictable in ways that test scenarios cannot anticipate

Shift right practices detect these failures early, minimise their 
impact, and build the feedback loops that improve future releases.

### What shift right looks like in practice

**Synthetic monitoring:**  
Automated scripts running critical user journeys against production 
on a scheduled cadence. Not functional testing — 
production validation that key paths are working for real users. 
Run every 5-15 minutes. Alert on failure.

**Production smoke tests:**  
A fast subset of critical tests run immediately after each deployment 
to validate the deployment was successful and key functionality 
is available before traffic is fully routed.

**Feature flags and canary deployments:**  
Releasing features to a percentage of users before full rollout. 
Monitoring quality metrics (error rates, performance, user behaviour) 
for the canary cohort before expanding. Ability to roll back 
without a full deployment if issues are detected.

**Observability and alerting:**  
Structured logging, distributed tracing, and metrics that make 
production behaviour visible and debuggable. Error rates, 
response times, and business metric anomalies triggering 
alerts before customers report problems.

**Real user monitoring (RUM):**  
Understanding how real users experience the application — 
page load times, error rates by user segment, 
performance across device and network conditions 
that test environments do not replicate.

**Chaos engineering:**  
Deliberately introducing failure conditions in controlled 
production-like environments to validate that the system 
degrades gracefully and recovers correctly. 
Finds resilience gaps that only manifest under real conditions.

### Shift right in regulated environments

In financial services, healthcare, and other regulated industries, 
production testing requires careful governance:

- Synthetic monitoring accounts must be clearly identifiable as 
  automated accounts — not real customer data
- Production smoke tests must not create financial transactions, 
  health records, or other regulated artefacts
- Chaos engineering in production requires change management approval 
  and incident response readiness
- Observability data from production must comply with data 
  residency and privacy requirements

These constraints are real but workable. 
Design shift-right practices with compliance in mind from the start — 
retrofitting compliance onto production testing is significantly harder.

---

## The Combined Strategy

```
SHIFT LEFT                              SHIFT RIGHT
│                                       │
│ Requirements  Design   Development   │ Post-deploy  Production  Monitoring
│                                       │
│ ◄─── Quality thinking moves earlier  │  Quality validated after release ───►
│                                       │
│ Requirements review                   │ Production smoke tests
│ Testability in design                 │ Synthetic monitoring
│ Three amigos / story refinement       │ Feature flags / canary
│ TDD and unit tests                    │ Observability and alerting
│ API and integration tests             │ Real user monitoring
│ CI quality gates                      │ Chaos engineering
│                                       │
└───────────────────────────────────────┘
                    │
        High confidence in both
        what you ship and what
        is running in production
```

A testing strategy that only covers the left side of this picture 
is incomplete. The right side is not an advanced practice for 
mature engineering organisations — it is a fundamental part of 
responsible software delivery.

---

## Getting Shift Right Started

If shift right is absent from your current strategy, 
the entry point is synthetic monitoring and production smoke tests. 
These are the highest-value, lowest-risk shift-right practices 
and can be introduced without significant infrastructure change.

**Starting point:**
1. Identify the 3-5 most critical user journeys
2. Write lightweight scripts that validate these journeys against production
3. Run them on a 15-minute schedule
4. Alert to the engineering on-call when they fail
5. Expand coverage as the practice matures

This is not a large investment. It is a significant improvement 
in production quality visibility.

---

*Back to: [Core Testing Principles](../01-foundations/core-testing-principles.md)*  
*Next: [Layers of Testing](./layers-of-testing.md)*
