# Business Alignment — Strategy Starts Here

Testing strategy conversations that begin with frameworks, tools, 
or automation approaches have skipped the most important step. 
Before any of those decisions, there is a more fundamental question 
that most organisations either do not ask or do not ask rigorously enough:

**What does quality mean for this business, and what happens when it fails?**

The answer to that question shapes everything that follows — 
what you test, how deeply, with what tools, at what cost, 
and with what tolerance for risk.

---

## Why Business Alignment Comes First

A testing strategy built without business alignment will eventually 
face one of two fates: it will be defunded because nobody with budget 
authority understands why it matters, or it will be preserved 
as a QE process document that has no connection to the decisions 
that actually drive the engineering organisation.

Neither is useful.

Business alignment means the testing strategy answers questions 
that business stakeholders care about — not questions that QE cares about. 
The questions look like this:

- What would a quality failure in [area] cost us commercially? 
  Regulatorily? Reputationally?
- Where are our customers most sensitive to quality problems?
- What does "fast enough to stay competitive" mean in our context, 
  and how does testing enable or constrain that?
- What quality bar does our regulatory environment require us to maintain?
- What have production incidents cost us, and what would have prevented them?

These are business questions. The testing strategy must answer them.

---

## The Business Alignment Conversation

This conversation happens before the testing strategy is written — 
not as a consultation exercise after the fact.

### Who needs to be in the room

- Engineering leadership — VP Engineering, CTO, or equivalent
- Product leadership — CPO or senior product managers
- Commercial or risk leadership where quality has commercial or 
  regulatory consequences (CFO, Chief Risk Officer, compliance)
- QE leadership

The conversation should not be led by QE presenting a strategy. 
It should be a facilitated discussion about business priorities, 
quality risks, and what investment is justified.

### What the conversation covers

**1. Business priorities for the next 12 months**  
What is the organisation trying to achieve? Faster delivery of new features? 
Expansion into a new market? Compliance with a new regulation? 
Reduction of operational cost? Each priority has different quality implications.

**2. The cost of quality failure**  
Make this concrete. What did the last major production incident cost — 
in engineering time, in customer impact, in commercial consequences? 
What would a data breach or compliance failure cost? 
Quality investment looks very different when the cost of failure is quantified.

**3. The current quality state — honestly**  
Not what the dashboard says. What is the actual experience of quality 
for customers, for engineers, for support teams? Where is quality failing 
in ways that matter to the business?

**4. The appetite for investment**  
What is the organisation willing to invest in quality improvement — 
in time, in tooling, in people? This conversation should happen before 
the strategy is designed, not after. A strategy designed without a 
budget conversation will be descoped.

**5. What success looks like**  
In 12 months, if the testing strategy has worked, what is different? 
Not for QE — for the business. Fewer customer-facing incidents? 
Faster time to market? Lower cost of change? Easier regulatory audits?

---

## Translating Business Goals Into Quality Requirements

Once business goals are understood, the testing strategy translates 
them into quality requirements — the specific quality standards, 
test coverage priorities, and risk-based decisions that follow.

### Example translations

**Business goal:** Reduce production incidents by 40% to improve 
customer retention and reduce support costs.

**Quality requirement:** Increase pre-production defect detection rate. 
Improve coverage of the most incident-prone system areas. 
Introduce automated regression for the journeys most frequently 
implicated in incidents.

---

**Business goal:** Achieve ISO 27001 certification within 12 months.

**Quality requirement:** Security testing integrated into CI/CD pipeline. 
Evidence of test coverage available for audit. 
Documented test approach for data handling and access control.

---

**Business goal:** Increase deployment frequency from monthly to weekly 
to accelerate feature delivery.

**Quality requirement:** Regression cycle reduced from days to hours. 
Automated quality gates in CI/CD. 
Manual regression eliminated for stable features.

---

**Business goal:** Launch in a new regulated market within 18 months.

**Quality requirement:** Compliance-focused test coverage for new 
regulatory requirements. Evidence trail for auditors. 
Performance testing to validate SLA requirements for the new market.

---

## What Alignment Looks Like in Practice

Genuine business alignment is not a presentation where QE explains 
the testing strategy to leadership. It is an ongoing relationship 
where quality outcomes are part of leadership conversations — 
not because QE put them there, but because the business understands 
what quality means for its own success.

**Signs that alignment exists:**
- Engineering leadership can articulate why the testing strategy 
  prioritises specific areas without looking at QE documents
- Quality trade-off decisions are made with commercial context — 
  "what is the risk if we ship without this test?" — not just 
  time pressure
- Quality outcomes appear in business performance reviews alongside 
  delivery velocity metrics
- Investment in quality tooling and people is made based on 
  understood ROI, not resisted as overhead

**Signs that alignment is missing:**
- QE has to justify its existence in every budget conversation
- Quality work is deprioritised whenever delivery pressure increases
- The testing strategy was written by QE and reviewed by nobody else
- Business stakeholders do not know or care what the test coverage is 
  for the most business-critical parts of the system

---

## Points of Contention — Navigate Honestly

Business alignment does not mean universal agreement. 
Some tensions are genuine and worth naming explicitly.

**Quality vs speed:**  
The perception that better testing slows delivery is persistent. 
Acknowledging this tension rather than dismissing it is more effective. 
The response is evidence — from within the organisation where possible — 
that mature quality practices reduce delivery drag rather than add to it. 
See: [Trial and Adopt](../04-implementation/trial-and-adopt.md)

**Investment timing:**  
Quality investment has upfront cost and delayed return. 
This creates a real tension with organisations focused on 
short-term delivery targets. The business alignment conversation 
must include a realistic timeline for when quality investment 
pays back — and a commitment to protecting the investment 
until that point.

**Risk tolerance:**  
Different parts of the business may have different tolerance for 
quality risk. A product team shipping a new feature may accept 
higher risk than the team responsible for core payments processing. 
The testing strategy should reflect these differences explicitly, 
not apply a uniform standard to every part of the system.

---

*Next: [Core Testing Principles](./core-testing-principles.md)*
