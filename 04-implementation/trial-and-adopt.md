# Trial and Adopt

New practices, new tools, new frameworks — these should never be 
introduced at scale without first being validated in a controlled 
context. The history of QE transformation is littered with 
organisation-wide rollouts of approaches that did not survive 
contact with reality, leaving behind cynicism, technical debt, 
and resistance to the next initiative.

Trial before you scale. Validate before you commit. 
Adopt based on evidence, not enthusiasm.

---

## Why Wholesale Adoption Fails

The appeal of a big-bang adoption is understandable — 
one decision, organisation-wide change, consistent standards 
from day one. The reality is different:

**You do not yet know what you do not know.**  
A tool or practice that looks straightforward in a proof of concept 
reveals its real costs and complexity at scale. The overhead of 
maintaining a framework across 10 teams is qualitatively different 
from maintaining it in one pilot team. Discovering this after 
organisation-wide adoption means absorbing the cost everywhere simultaneously.

**Teams are not uniform.**  
Different teams have different codebases, different skills, different 
delivery contexts. A practice that works well in a greenfield 
microservices team may need significant adaptation for a legacy monolith team. 
Wholesale adoption does not account for this — it applies one approach 
to every context and then wonders why it does not work everywhere.

**Resistance scales with disruption.**  
A new practice introduced to one team that experiences 
some friction is a manageable problem. The same friction 
introduced across ten teams simultaneously is a crisis 
that consumes significant management attention and 
often ends with the initiative being abandoned.

**Buy-in requires evidence.**  
Engineering managers and developers who have not seen 
a practice work in their context will not believe the 
case studies from other organisations. The most persuasive 
evidence is always local — a team they know, 
in a context they recognise, producing a result they can see.

---

## The Trial and Adopt Model

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STAGE 1         STAGE 2         STAGE 3         STAGE 4              │
│  SELECT          TRIAL           EVALUATE         ADOPT               │
│                                                                         │
│  Choose one      Run for         Honest           Scale with           │
│  willing team    defined period  assessment       adaptations          │
│  and scope       with clear      of outcomes      for each             │
│                  success         and costs        context              │
│                  criteria                                              │
│                                                                         │
│  2-4 weeks       6-12 weeks      2 weeks          Sprint by            │
│  planning        running         analysis         sprint               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Stage 1: Select

**Choose the right pilot team.**  
The best pilot team is not the team with the most problems — 
it is the team with the most appetite for change. 
An engaged engineering manager, some willingness to invest time, 
and enough stability to run a trial without constant 
delivery emergencies.

**Define clear scope.**  
A trial should be focused. "We are trialling automated API testing 
using RestAssured for the Payments service" is a defined trial. 
"We are trialling better testing practices" is not — 
it is too vague to evaluate.

**Set success criteria before you start.**  
What would tell you the trial was successful? 
What would tell you it was not? 
Define this before running the trial, not after — 
post-hoc success criteria are not honest evaluation.

Example success criteria:
- Suite runs in CI without manual intervention within [X] weeks
- Test execution time under [Y] minutes
- At least [Z] meaningful test scenarios covering critical paths
- Engineering manager reports the process is sustainable and valuable
- At least one defect caught that would not have been caught otherwise

**Get explicit commitment from the pilot team.**  
The trial requires time investment from the team — 
not just QE involvement. Get an explicit agreement 
from the engineering manager that this time is protected.

---

### Stage 2: Trial

**Run for long enough to see real results.**  
A two-week trial of a new practice tells you almost nothing — 
you are still learning the tool and the team has not had 
time to internalise the new behaviour. 
Six to twelve weeks is a realistic minimum for most practices.

**Document what is happening.**  
Keep a lightweight log of what is working, what is not, 
and what the team is saying. This documentation is 
the raw material for the evaluation stage. 
Without it, the evaluation will be based on impression 
rather than evidence.

**Adapt as you learn.**  
A trial is not a rigid experiment. If something is not 
working and there is an obvious adjustment, make it. 
Document what changed and why. 
The goal is to learn what works — not to prove 
that the original approach works unchanged.

**Involve the team in the trial.**  
The trial should not be something QE does to the team. 
Regular check-ins with the engineering manager and developers — 
what is useful, what is overhead, what they wish was different — 
produces better learning and builds the buy-in 
that adoption will require.

---

### Stage 3: Evaluate

**Be honest.**  
The evaluation of a trial should be based on evidence, 
not advocacy. If the practice did not deliver the value 
expected, say so — and understand why before 
deciding what to do next.

A practice that failed in one context may succeed 
with different tooling, different timing, or a different team. 
Or it may simply be the wrong approach for this organisation. 
Honest evaluation tells you which.

**Evaluate against the success criteria.**  
Return to the success criteria defined in Stage 1. 
Were they met? If not, which ones fell short, and why?

**Capture the full cost.**  
Not just the benefits — the costs. 
How much time did it take? 
What was the maintenance overhead? 
What did the team find frustrating? 
What would need to be different to make this sustainable?

**Produce a brief evaluation document.**  
This does not need to be long — a one-page summary 
of what was tried, what was found, and what the recommendation is. 
This document is what you share with other engineering managers 
when you propose wider adoption.

---

### Stage 4: Adopt

**Sequence by readiness, not coverage.**  
Adoption should go to teams with the most readiness and appetite first — 
not to every team simultaneously. 
The second team benefits from what was learned in the trial. 
The third team benefits from what was learned in the second. 
By the time you reach teams with more resistance, 
you have local evidence and refined implementation.

**Adapt for each context.**  
What works for one team's codebase and technology may need 
adjustment for another. 
Build flexibility into the adoption approach — 
the goal is consistent principles and outcomes, 
not identical implementation everywhere.

**Build internal champions.**  
The most effective adoption driver is an engineer or QE practitioner 
from the pilot team who can speak to what they experienced — 
not QE leadership presenting a strategy deck. 
Identify these people and give them visibility.

---

## The Senior Management Buy-In Requirement

One truth that undercuts every well-designed trial and adopt approach: 
if senior management does not protect the time for trials and adoption, 
trials will always be interrupted by delivery pressure 
and adoption will never get traction.

This is not a management failure of intent — it is a structural problem. 
Engineering managers who are measured on delivery velocity 
will rationally deprioritise anything that appears to slow it, 
even temporarily. Without explicit protection from above, 
the time for trials disappears.

**What senior management commitment looks like:**
- Engineering managers are told explicitly that trial participation 
  time is protected and will not be held against them in delivery reviews
- Quality improvement work is recognised alongside feature delivery 
  in performance conversations
- When trials surface genuine impediments to quality improvement 
  (technical debt, skills gaps, tooling constraints), 
  investment to address them is made available

Without this, tell leadership what you are doing and why — 
but be honest about the risk that it will be crowded out 
by delivery pressure.

---

## What to Do When Trials Fail

Trials will sometimes fail. A practice that looked promising 
does not deliver the expected value. A tool that works 
in other organisations does not fit this one. 
A team that seemed ready turns out not to be.

The failure of a trial is not a transformation failure — 
it is information. The right response is:

1. Conduct an honest evaluation — what went wrong and why?
2. Determine whether the issue is timing, context, or the practice itself
3. If timing or context: redesign the trial and try again later
4. If the practice: don't scale it — and document why, 
   so the same mistake is not repeated by the next person 
   who wants to try

---

*Back to: [Core Testing Principles](../01-foundations/core-testing-principles.md)*  
*Next: [Continuous Improvement](./continuous-improvement.md)*
