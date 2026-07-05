# When Not to Automate

The assumption that more automation is always better is one 
of the most persistent and most damaging misconceptions in 
quality engineering. It leads organisations to invest significant 
effort in automation that produces no lasting confidence — 
and sometimes actively impedes delivery.

Automation is a tool with specific characteristics: it pays off 
when the cost of building and maintaining it is lower than the 
cost of not having it. When those conditions are not met, 
automation is waste.

This document covers the situations where manual, exploratory, 
or alternative approaches are more appropriate than automation — 
and gives concrete criteria for making that decision.

---

## The Automation Decision Framework

Before committing to automating a test or a suite, apply these questions:

**1. Is the thing being tested stable?**  
If the UI, API, or behaviour changes frequently — especially without 
a predictable pattern — automation against it will spend more time 
being fixed than running. The test becomes a maintenance burden 
rather than a confidence mechanism.

**2. Is the automation technically feasible at the right layer?**  
Some systems are difficult or impossible to automate reliably. 
Third-party iframes, native mobile controls, complex canvas-based UIs, 
heavily dynamic interfaces — all present automation challenges that 
may make API-level or manual approaches more practical.

**3. Will the automation be trusted?**  
An automated test that produces frequent false failures will not 
be trusted. An untrusted test provides no confidence — it is just noise. 
If the conditions for reliable automation do not exist, 
the test will eventually be skipped or ignored.

**4. Is the scenario executed frequently enough to justify the cost?**  
A test scenario that is relevant once per quarter does not need to be 
automated to catch regressions regularly. Document it, maintain it as 
a manual checklist, and execute it at appropriate intervals.

**5. Can the same confidence be achieved at a lower layer?**  
If the scenario validates business logic that is accessible at the 
unit or API layer, UI automation is an expensive way to get coverage 
that already exists more cheaply elsewhere.

---

## The No-Code and Low-Code Platform Reality

One of the most frequently encountered situations where UI automation 
creates waste rather than value is rapid UI development on low-code 
or no-code platforms.

**The pattern:**  
A team is building user-facing functionality on a low-code platform 
(Salesforce, OutSystems, ServiceNow, Power Apps, or similar). 
The UI is changing rapidly — often multiple times per sprint — 
driven by business configuration rather than developer code commits. 
The platform does not provide traditional version control for UI changes. 

A QE engineer builds automation against the UI. 
Within a sprint, the UI changes and the automation breaks. 
The QE engineer fixes the automation. The UI changes again. 
The cycle repeats. By the end of the sprint, a significant proportion 
of QE time has been spent keeping automation in sync with a UI 
that was never stable enough to automate against.

**The diagnosis:**  
The automation was waste — not because automation is wrong in general, 
but because the specific conditions for reliable UI automation 
did not exist:
- No version-controlled, predictable UI state
- Rapid, business-driven change without engineering oversight
- No stable selectors or component structure to automate against

**The right approach:**  
Manual testing during the rapid change phase. 
Track what is being tested through lightweight session notes 
and structured test checklists. 
Revisit automation when the UI reaches stability — 
when changes become predictable, infrequent, and 
version-controlled enough to maintain automation against.

**The principle this illustrates:**  
UI automation only has value when the UI is stable enough 
to automate against. Investing in UI automation before that 
stability exists is not building quality infrastructure — 
it is building technical debt that has to be rebuilt 
when the UI finally settles.

---

## When Manual Testing Is the Right Answer

Manual testing is not a lesser form of quality practice. 
It is the appropriate tool for specific situations:

### Exploratory testing

No automated test can replicate the value of an experienced 
practitioner exploring a system with curiosity, domain knowledge, 
and the ability to follow an unexpected thread. 
Exploratory testing finds defects that scripted tests — 
automated or manual — do not find, because they require 
the kind of reasoning that only a human can do.

Exploratory testing should be structured (session-based, 
with charters and time boxes) but not scripted. 
It is not manual regression — it is investigative quality work.

### Rapidly changing UI or workflows

As described above — when the rate of change makes automation 
maintenance cost exceed its benefit, manual testing with 
good documentation is more effective.

### One-off or infrequently executed scenarios

Scenarios that are only relevant in specific conditions — 
data migration, peak trading periods, disaster recovery exercises — 
may not benefit from automation if the execution frequency 
does not justify the maintenance cost.

### Novel features with undefined behaviour

When a feature is new enough that its expected behaviour 
is still being discovered through user feedback, 
automating against it locks in assumptions that may 
quickly become incorrect. Manual validation during 
the discovery phase, followed by automation once 
behaviour is understood and stable, is more efficient.

### Usability and user experience

Automated tests can verify that a button exists, 
is clickable, and produces the expected outcome. 
They cannot evaluate whether the experience is good — 
whether the flow is confusing, the error messages are helpful, 
or the interaction pattern matches user expectations. 
This requires human judgement.

---

## The Automation Maintenance Threshold

Every automated test has a maintenance cost. 
That cost should be regularly audited against the value the test provides.

**Apply this threshold:**  
If a test requires manual intervention to fix or update 
more than once per sprint — for reasons unrelated to 
genuine production code changes — it is a candidate for retirement 
or redesign. The maintenance cost has exceeded the value.

**The test suite health check:**  
What proportion of QE time is spent maintaining existing automation 
vs building new capability? If maintenance exceeds 30-40% of QE time, 
the suite has accumulated debt that is actively limiting progress. 
See: [Killing the Zombie Suite](../../qe-transformation-playbook/04-technical-transformation/killing-the-zombie-suite.md) 
for the recovery approach.

---

## The Honest Automation Assessment

When reviewing an existing automation estate or planning a new one, 
use this assessment:

| Test / Suite | Frequency of execution | Stability | Maintenance cost per sprint | Value (defects caught / confidence provided) | Decision |
|---|---|---|---|---|---|
| [Test name] | Daily / Weekly / Monthly | High / Medium / Low | [hours] | High / Medium / Low | Keep / Fix / Retire |

Tests that score Low value and High maintenance cost are retirement candidates.
Tests that score High value and Low stability need redesign at a lower layer.
Tests that score Low frequency and High cost need a frequency justification 
or should become manual checklists.

---

*Back to: [Core Testing Principles](./core-testing-principles.md)*  
*Next: [Shift Left and Shift Right](./shift-left-and-right.md)*
