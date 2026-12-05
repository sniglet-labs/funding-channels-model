# Assessment Scoring

## Purpose

This document defines the scoring model and decision
rules for assessments based on the
[Funding Channels Model](MODEL.md),
[Assessment Methodology](ASSESSMENT.md) and
[Assessment Criteria](CRITERIA.md).

## Scoring scale

The assessment uses an ordinal scoring scale.

| Score | Label | Definition |
|---|---|---|
| 0 | Not found | No evidence was found within sufficiently examined sources. |
| 1 | Mentioned | The subject is explicitly mentioned without sufficient explanation. |
| 2 | Explained | The subject is described, including relevant conditions or processes. |
| 3 | Accessible | The subject is explained and a concrete, accessible next step is available. |
| 4 | Demonstrably operational | Dated evidence demonstrates actual implementation or use. |
| UNKNOWN | Unknown | Available evidence is insufficient or contradictory. |
| NA | Not applicable | A documented structural reason establishes that the subject does not apply. |

## Decision rules

- Scores must be supported by verifiable evidence.
- Higher scores require cumulative evidence.
- Assign the highest score supported by available evidence.
- Retain the lower demonstrated score when evidence
  for a higher score is insufficient.
- Document uncertainties and limitations.
- Assign score 0 only when relevant sources have been
  sufficiently examined.
- Assign UNKNOWN when insufficient access or evidence
  prevents a reliable assessment.
- Assign NA only when non-applicability can be justified.
- An accessible contribution mechanism does not prove
  actual financial contributions.

## Channel-level scoring

Each funding channel receives one score based on its
observable implementation.

The channel-level criteria provide evidence for
determining this score.

| Score | Evidence threshold |
|---|---|
| 0 | The funding channel was not found. |
| 1 | The funding channel is explicitly mentioned. |
| 2 | The funding channel and its mechanism are explained. |
| 3 | A concrete and accessible contribution route is available. |
| 4 | Dated evidence demonstrates actual use of the funding channel. |

Channel-level criteria are not scored separately.

## Project-level scoring

Each project-level criterion receives an independent score.

| Criterion | Score 2 | Score 3 | Score 4 |
|---|---|---|---|
| PC-01 Discoverability | Funding information is identifiable. | Clear routes from the official website and repository are available. | Actual use of funding routes is documented. |
| PC-02 Funding needs | Funding needs and their rationale are explained. | Current and concrete funding needs are accessible. | Dated results or progress are linked to funding needs. |
| PC-03 Funding opportunities | Funding opportunities and intended contributors are described. | Concrete contribution routes are available. | Actual use of funding opportunities is documented. |
| PC-04 Use of funds | Intended use of funding is described. | Concrete fundable objectives and conditions are accessible. | Dated expenditure information is available. |
| PC-05 Accessibility | Contribution processes and conditions are explained. | Accessible contribution routes are available. | Completed contributions are documented. |
| PC-06 Trust | Responsible organisations are identified. | Responsibilities, contact information and relevant conditions are accessible. | Dated governance or financial accountability information is available. |
| PC-07 Accountability | Reporting arrangements are explained. | Current public reports are accessible. | Dated funding expenditure and results are demonstrably linked. |

Scores 0 and 1 follow the general scoring scale.

Project-level scores must reflect the relevant funding
channels collectively rather than the best-performing
individual funding channel.

Differences between funding channels must be documented.

## Assessment coverage

Assessment coverage is expressed as a fraction:

    Coverage = Numerically scored items / Applicable items

Items scored UNKNOWN are included in the denominator.

Items scored NA are excluded from the denominator.

Coverage is reported separately for funding channels
and project-level criteria.

## Reporting

Assessment results include:

- Funding channel scores
- Project-level criterion scores
- Score distributions
- Assessment coverage
- Supporting evidence
- Assessment limitations

UNKNOWN and NA outcomes are reported separately.

## Aggregation

The scoring scale is ordinal rather than numerical
in the mathematical sense.

Therefore:

- Scores are not added or averaged.
- No weighting factors are applied.
- No overall funding readiness score is calculated.
- No project rankings are produced.

## Comparability

Assessment results can be compared over time when
the assessment scope, model version and assessment
methodology are equivalent.

Relevant differences must be documented.

## Machine-readable representation

Valid score values are:

- 0
- 1
- 2
- 3
- 4
- UNKNOWN
- NA

Scoring rules and assessment results are intended
to support machine-readable representations and
automated validation.
