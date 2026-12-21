# Analytics Quest
## Turning academic material into daily analytical practice

**Owner:** María Camila Serrano  
**Career alignment:** Marketing Analytics, Consumer Insights, Marketing Intelligence, Growth Marketing  
**Current stage:** Product specification and validated synthetic content package. The iPhone implementation, account integrations, and user-outcome measurements are pending.

## Project summary

Analytics Quest is a proposed personal learning product that brings short analytical challenges to an iPhone widget. It combines course-grounded flashcards, small SQL/R/Python exercises, an AI-agent engineering track, and exam-specific study informed by Canvas and Apple Calendar.

The product is designed around a practical problem: learning many analytical concepts across classes and online courses without enough repeated application. Its intended habit is a short, deliberate study session in moments that might otherwise become unplanned scrolling.

## User and business relevance

The initial user is a marketing master's student preparing for analytical and insights roles. Practice connects code and statistical results to campaign decisions, customer behavior, research quality, pricing, retention, and growth experiments. The project also develops the ability to specify, inspect, evaluate, and explain AI-assisted systems.

This is initially a single-user project. Wider demand, product-market fit, and outcomes have not been established.

## Proposed product

- An iPhone widget surfaces a concise question and the next confirmed assessment countdown.
- A short companion interaction reveals the answer, teaches the main trap, and saves a review.
- Topic Focus and Exam Focus constrain practice to selected concepts and verified exam material.
- A source-aware Claude workflow prepares cards and reconciles course evidence.
- Local scheduling handles ordinary daily review without a model call per card.
- A synthetic demo allows the product to be shown without exposing private academic material.

## Proposed architecture

```mermaid
flowchart TD
    C["Canvas and syllabi"] --> A["Claude content workflow"]
    P["Apple Calendar"] --> B["Phone calendar bridge"]
    B --> X["Academic snapshot"]
    X --> A
    A --> D["Verified cards"]
    A --> E["Assessment registry"]
    D --> W["Widget and review view"]
    E --> W
    B --> W
    W --> H["Local review history"]
    H --> W
```

The initial Apple-to-Claude transfer may be a user-exported snapshot. A direct or scheduled connection must be implemented and tested before it is described as automatic. The phone runtime is a deterministic study application; the source-processing workflow is AI-assisted. A multi-agent system is not required for the first release.

## Design decisions worth discussing

| Decision | Purpose | Tradeoff |
|---|---|---|
| Scriptable instead of a custom native app | Lower installation/build burden | Host-app and iOS widget constraints |
| Content generation separated from daily play | Offline use and predictable behavior | New material requires a real refresh workflow |
| Both calendars reconciled | Relevant deadlines without duplicate exams | Conflicts and subscription lag must be explicit |
| Code exercises with transparent grading | Analytical practice on a small screen | Open code needs self-checking unless a runner is added |
| Finite sessions | Support intentional study | Engagement is not optimized for maximum time spent |
| Stable card IDs and separate progress | Preserve learning history across imports | Requires a validated data contract |
| Source citations on production cards | Inspectable academic grounding | Source access and verification take work |

## Contribution record

Maintain this section as the project develops. Attribute product requirements, curriculum decisions, prompt design, code generation, debugging, evaluation, and writing accurately. Specify which decisions María Camila made and which components were generated with AI assistance. Her ability to explain and test the result is a separate skill from obtaining generated code.

At the current stage, the evidence package contains documented requirements, a proposed architecture, a content schema, 30 original synthetic cards, an assessment template, and reproducible content checks. See the validation report for exact executed checks and limitations.

## Evaluation plan

| Question | Measure | Evidence to collect |
|---|---|---|
| Is it easy to use? | Session completion and median time among completed rounds | Local events; include number of sessions and time window |
| Is content grounded? | Supported production cards / audited production cards | Source audit with locators |
| Are objective answers improving? | First-attempt, unassisted correctness | Separate by topic, difficulty, and sample size |
| Is recall sustained? | Correct delayed reviews after a specified interval | Exclude hints, same-session retries, and practice replays |
| Are calendars reliable? | Correctly reconciled assessments and unresolved conflicts | Compare against direct course evidence |
| Does it replace scrolling? | Voluntarily supplied before/after usage measure | Comparable period and measurement method; no causal claim |
| Is the agent workflow robust? | Results on a fixed, held-out task set | Tool traces, schema checks, review rubric |

All outcome values are **not yet measured**. Do not fill this table with invented percentages. Self-reported recall and objective accuracy must remain separate. A personal before/after comparison does not establish a causal treatment effect.

## Evidence checklist before job applications

1. A 60–90 second recording of the real widget, one code exercise, and one exam-focused round.
2. Screenshots from the synthetic demo and a labeled architecture diagram.
3. A sanitized source/prompt repository with installation instructions and reproducible tests.
4. One meaningful bug report and its regression test, such as a duplicate calendar entry or incorrect join grain.
5. A small measured pilot with its period, denominator, limitations, and raw non-sensitive summary.
6. A short explanation of why this architecture is sufficient and what would justify a future change.

Do not include private calendar records, actual course links, classmates' data, full syllabi, copied exam material, credentials, or an implied UT endorsement in public materials.

## Resume wording by stage

**Truthful at the specification stage:**

> Designed Analytics Quest, a source-aware learning product specification combining marketing analytics and coding practice, calendar-linked exam preparation, structured AI workflows, and a validated synthetic content package.

**Use only after implementation and device validation:**

> Built and evaluated an iPhone study widget using AI-assisted content generation, local spaced review, and reconciled academic calendar data; documented source provenance, failure handling, and reproducible tests.

Add measured outcomes only after collecting them. Avoid claiming production scale, autonomous operation, learning gains, or professional certification without supporting evidence.

## Ninety-second demo script

**0–15 seconds:** Explain the user problem and intended habit.  
**15–35 seconds:** Open the real widget, answer a SQL/Python question, and show the concise explanation.  
**35–50 seconds:** Switch to a clearly labeled synthetic exam profile and its scope/countdown.  
**50–70 seconds:** Explain source grounding, calendar deduplication, and local progress storage.  
**70–90 seconds:** Show one actual test result, one tradeoff, and the next improvement justified by evidence.

Until the widget exists, use this only as a storyboard and label mockups as proposed.
