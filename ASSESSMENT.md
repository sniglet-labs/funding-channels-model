# Funding Channels Assessment

## Purpose

The assessment provides a structured and evidence-based
approach to evaluating the current implementation of
funding channels for open source software.

The assessment is based on the [Funding Channels Model](MODEL.md).

## Assessment principles

- Assess the current state rather than a desired state.
- Base findings on verifiable evidence.
- Distinguish observations from interpretations.
- Make findings transparent and reproducible.
- Document uncertainties and limitations.
- Do not prescribe specific funding channels.

## Assessment dimensions

| ID | Dimension | Assessment question |
|---|---|---|
| AD-01 | Discoverability | Can potential contributors find the funding channel? |
| AD-02 | Clarity | Is the funding channel clearly explained? |
| AD-03 | Accessibility | Can potential contributors use the funding channel? |
| AD-04 | Functionality | Is there evidence that the funding channel works? |

## Assessment outcomes

Each assessment criterion has one of the following outcomes:

| Outcome | Description |
|---|---|
| Met | Evidence demonstrates that the criterion is met. |
| Partially met | Evidence demonstrates partial fulfilment. |
| Not met | Evidence demonstrates that the criterion is not met. |
| Insufficient evidence | Available evidence does not support a conclusion. |
| Not applicable | The criterion does not apply. |

## Evidence

Each finding should include:

- Funding channel identifier
- Assessment criterion identifier
- Assessment outcome
- Source reference
- Observation date
- Observation
- Rationale
- Limitations, where applicable

## Assessment process

1. Define the assessment scope.
2. Identify available funding channels.
3. Collect and verify evidence.
4. Evaluate applicable assessment criteria.
5. Document findings and limitations.
6. Report the assessment results.

## Reproducibility

Each assessment records:

- Assessment date
- Assessment scope
- Model version
- Assessment methodology version
- Assessor
- Evidence sources

## Automation

Assessment criteria and findings are intended to support
machine-readable representations using YAML and JSON Schema.

Each criterion should have:

- A unique and stable identifier
- An unambiguous assessment question
- Explicit evidence requirements
- Defined assessment outcomes
- Defined decision rules

Automated assessments must distinguish verified findings
from assumptions and insufficient evidence.

## Limitations

An assessment represents the observable situation
at the time of assessment.

It does not constitute certification, a financial audit
or a guarantee of sustainable funding.
