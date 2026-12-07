# P4: Final analysis package (due Fri Dec 11, 11:59 pm, 31 points)

**Team:** <names>  **Component:** <what you analyzed>

Each heading with points is a row of the rubric; the items it is graded on are
in [`p4-assignment.md`](p4-assignment.md). Upload this file as one PDF to the
[P4 assignment](https://byu.instructure.com/courses/36965/assignments/1440428),
with the finite element analysis (FEA) model and any meeting recording
(required).

## Abstract

<150 words or fewer: the component, the hand and FEA values, $`\Delta_\%`$,
the final $n$, and what they mean.>

## Introduction

<The engineering decision this analysis answers, as a question with a number in
it.>

## Methods

<A dimensioned figure or table giving every dimension the hand calculation
uses, and any fillet or hole radius at the quantity of interest. Every input's
tier and source goes in Appendix A.>

## FEA model (2 points)

| Solver setting | Value |
|---|---|
| Analysis type | |
| Element type and order | |
| Units | |
| Material: $E$, $\nu$, and the strength you compare against, each with its source | |
| Contact: formulation, bonded or not, and the joint it represents (or "none") | |

| Load or support | Magnitude and where it acts | What it represents on the real part |
|---|---|---|
| | | |

<Figure: the model with its loads and supports shown, captioned.>

**What changed since the P3 preliminary model, and why:**

| Item | P3 preliminary model | P4 model | Why it changed, or why the P3 choice held up |
|---|---|---|---|
| Geometry | | | |
| Material | | | |
| Boundary conditions | | | |
| Loads | | | |
| Mesh | | | |

## Mesh convergence (5 points)

**Quantity of interest:** <what it is and where on the part, with the figure
that marks it. If it is not the one you named in P3, why it changed.>

| Mesh | Element size | Element count | Quantity of interest | $\varepsilon$ from the previous mesh (%) | Peak at each singular feature, if there is one |
|---|---|---|---|---|---|
| 1 | | | | n/a | |
| 2 | | | | | |
| 3 | | | | | |

**Converged?** <Whether $\varepsilon$ between the last two meshes is below 5%,
and if it is not, what that means for the comparison. If the model has no
singular feature, say so here.>

## FEA versus hand calculation (8 points)

**Agreement tolerance stated in P3:** <value>

**Where that tolerance comes from:** <each assumption the two models make
differently, with an estimate in percent of how far it could move the two
values apart, plus $\varepsilon$ from the convergence study, and whether
together they support the P3 value.>

**Comparison:**

| Field | Entry |
|---|---|
| Quantity, its location, its units, and its sign | |
| Hand value | |
| FEA value on the finest mesh | |
| Signed $`\Delta_\%`$ | |
| Inside the tolerance? | |

**Diagnosis:** <the cause you think most likely explains the difference, one
result in this report that tests it, the value it gave, and whether it
confirms or rules out the cause.>

## Engineering decision (5 points)

**What the FEA showed that the hand calculation could not:** <specific to this
component, with its number and a figure>

| Failure mode from P3 | Final $n$, or life | Target ($n_d$, or the cycles needed) and where it comes from | From the FEA or the hand calculation? |
|---|---|---|---|
| Static yielding | | | |
| | | | |

**What we would change, and the recalculated $n$:** <or why we would leave it
as it is, with the margin that supports that>

## Meeting with a professor or another professional (3 points)

| Brief sent on | Who: name and role | Meeting date | Members who attended | Recording: file name, or link |
|---|---|---|---|---|
|12/6/26 |Dr. Colton; Engineering Professor | |Emelia | |

<If the person declined to be recorded, say so in the last column, and under
the table give each question from the brief with their answer.>

**The brief, as we sent it:** 

Hey Dr. Colton,
As promised, here's my briefing on our Machine Design project. My team is working on a mechanical component analysis project for Machine Design, where we selected the lever/carriage mechanism inside a toaster to evaluate its structural performance. We are analyzing the aluminum lever that transfers the user's downward force to the spring-loaded toaster basket.
For our analysis, we modeled the component as an Aluminum 6061-T6 part and evaluated two primary failure modes: static yielding and fatigue. Our governing service load case is a downward force of 100 N applied to the end of the lever. Using hand calculations, we found a nominal bending stress of approximately 200.8 MPa and a nominal factor of safety against yielding of 1.29. When accounting for the stress concentration, our estimated local factor of safety decreases to approximately 0.60.
We also created an ANSYS FEA model to compare our hand calculations. At the 100 N load, our FEA model reports a von Mises stress of approximately 179 MPa at the critical section, compared to our hand-calculated stress of 200.8 MPa. We would appreciate your feedback on our modeling assumptions, loading conditions, and how we should interpret the differences between our hand calculations and FEA results.
Thank you for taking the time to meet with me!
Best,
Emelia Stout

| # | Suggestion | Adopted in P4, or not adopted | Why |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

## References

<One consistent style, each one cited in the text. Shigley by section and
page.>

## Appendix A: Sources

| Input | Value and units | Tier (measured, instrumented, sourced, assumed) | Citation, or the range if assumed |
|---|---|---|---|
| | | | |

<Inputs unchanged since P3 may point to the P3 sources table.>

## Appendix B: AI Use Statement (3 points)

One row for each `@claude` issue or other AI interaction whose output went
into the model or any project submission, P1 to P4 and the P4a video. If you
used no AI, replace the table with one sentence saying so.

| # | Tool and version | Prompt (word for word, or a link to the `@claude` issue) | Output used | What we changed or checked, and how | Why we accepted or rejected it |
|---|---|---|---|---|---|
| | | | | | |

## Appendix C: Individual contribution statements (2 points)

<One per member: the sections, calculations or model work that member did.>

**<Name>:**

## Appendix D: Corrected or new hand calculation (only if you have one)

<A corrected P3 hand calculation, or the hand calculation for a new quantity
of interest.>
