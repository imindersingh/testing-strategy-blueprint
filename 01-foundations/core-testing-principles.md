# Core Testing Principles

Principles are the foundation of a testing strategy. 
They are the beliefs that guide decisions when specific rules 
do not exist — when you face a new situation, a trade-off, 
or a disagreement about the right approach.

A testing strategy without stated principles can be debated 
endlessly at the level of specific decisions. A strategy with 
clear, agreed principles resolves most of those debates at the level 
of belief — and makes the specific decisions faster and more consistent.

These principles represent an opinionated set derived from experience. 
Adopt them, challenge them, and replace any that do not fit your context — 
but have principles, and make them explicit.

---

## Principle 1: Quality Is an Engineering Discipline, Not a QE Function

Quality engineering exists to build quality capability across the 
engineering organisation — not to own quality on everyone else's behalf.

The measure of a mature quality practice is not how much QE does. 
It is how much the engineering organisation has internalised quality 
as part of how it works, without needing QE to police it.

**What this means in practice:**
- Developers own unit and integration tests
- QE designs, enables, and extends — not replaces
- Test strategy is owned by engineering collectively, not by QE alone
- Quality conversations happen in sprint planning without QE initiating them

---

## Principle 2: Test at the Right Layer

Every test should exist at the lowest layer where it provides 
meaningful coverage. Testing something at the UI layer that could 
be equally well tested at the API layer costs more, runs slower, 
and breaks more often — for no additional confidence.

The testing pyramid is a principle, not a rigid formula. 
The shape it produces varies by system and context. 
But the direction it points — more tests closer to the code, 
fewer tests through the full stack — is almost always right.

**What this means in practice:**
- Business logic tested at unit level — not through the UI
- Service interactions tested at integration and contract level 
  — not through end-to-end journeys
- UI tests reserved for what only UI tests can test — 
  user experience, visual behaviour, accessibility

---

## Principle 3: Automate What Is Worth Automating

Automation is not the goal. Confidence is the goal. 
Automation is one tool that builds it.

The decision to automate a test should be based on:
- **Frequency:** Is this scenario executed often enough to justify automation cost?
- **Stability:** Is the thing being tested stable enough that the test 
  will not constantly break?
- **Value:** Does a failure in this scenario have significant enough impact 
  to warrant automated detection?
- **Feasibility:** Can this be automated reliably, or will the automation 
  create more noise than signal?

If the answer to any of these is no, manual, exploratory, or 
risk-based sampling may be a better approach than automation.

**What this means in practice:**
- Automation coverage is a quality decision, not a volume target
- Some scenarios are better tested manually — this is not a failure
- Brittle automation that is not trusted is worse than no automation

---

## Principle 4: Shift Left and Shift Right

Shift left — testing earlier in the development lifecycle — 
is widely understood. Shift right — testing in production, 
after release — is equally important and frequently underinvested.

A complete testing strategy covers both directions:

**Shift left:** Design reviews, testability in architecture, 
three-amigos, test-driven development, unit and integration tests, 
API testing in CI/CD.

**Shift right:** Feature flags and canary deployments, 
synthetic monitoring, production smoke tests, chaos engineering, 
observability and alerting, A/B testing, real user monitoring.

The organisations that experience the most confidence in what 
they ship are those that test thoroughly before release 
and monitor rigorously after it.

---

## Principle 5: Common Language, Common Approach

A testing approach that varies significantly across teams is not 
a consistent organisation-wide approach — it is multiple independent 
approaches that happen to coexist. The cost of this inconsistency is:

- Knowledge that does not transfer between teams
- Tooling that cannot be shared
- Standards that cannot be enforced
- Quality outcomes that cannot be compared

A testing strategy establishes a common language (what we call things), 
a common approach (how we make decisions about testing), and common 
standards (what we expect from everyone) — while allowing teams 
appropriate autonomy in how they implement them.

---

## Principle 6: Data-Driven Decisions

Testing strategy decisions should be informed by data: 
defect escape rates, incident root causes, test suite health metrics, 
pipeline reliability. The areas receiving the most testing investment 
should be the areas with the highest risk — and risk should be 
understood from evidence, not assumption.

**What this means in practice:**
- Quality decisions are made with metric evidence, not instinct alone
- Test coverage is directed toward high-risk areas identified by data
- Improvement efforts are evaluated by outcome metrics, 
  not activity metrics
- Strategy evolves based on what the data shows, not what was planned

---

## Principle 7: Continuous Improvement, Not One-Time Design

A testing strategy is not a document produced once and followed. 
It is a living approach that evolves as the system changes, 
as the team matures, as new tools emerge, and as data reveals 
what is and is not working.

The mechanism for continuous improvement is structured — 
regular retrospection, defined review cycles, and protected 
time for improvement work. Without structure, continuous 
improvement remains an aspiration rather than a practice.

---

## Principle 8: Buy-In Is Not Optional

A testing strategy that QE believes in but engineering does not follow 
is not a testing strategy — it is a wishful thinking document.

Strategy requires buy-in at two levels:

**From above:** Leadership must protect quality investment when it 
competes with delivery pressure. Without this, the strategy will 
be deprioritised whenever a deadline approaches.

**From within:** QE practitioners must advocate for the strategy — 
not as a set of rules to impose, but as an approach they understand, 
believe in, and can explain to their engineering colleagues. 
If QEs cannot explain why the strategy works, they cannot persuade 
engineers to follow it.

---

*Next: [What Good Looks Like](./what-good-looks-like.md)*
