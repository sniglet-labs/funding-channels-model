# Funding Channels Model

## Purpose

The model provides a common vocabulary for describing
and classifying funding channels for open source software.

## Definition

A funding channel is a mechanism through which financial
resources can be directed towards the development,
maintenance or sustainability of open source software.

## Funding channel categories

### Direct funding

Financial contributions without the purchase of a
specific product or service.

Examples:

- Donations
- Sponsorships
- Grants
- Membership contributions
- Crowdfunding

### Indirect funding

Financial contributions through the purchase of products
or services that support open source software.

Examples:

- Support and maintenance
- Consultancy
- Software development
- Training
- Managed services
- Public procurement

## Funding channel characteristics

| Characteristic | Description |
|---|---|
| Identifier | A unique and stable identifier. |
| Name | The preferred name of the funding channel. |
| Category | Direct or indirect funding. |
| Definition | An unambiguous description of the funding channel. |
| Contributor | The party providing the funding. |
| Recipient | The party receiving the funding. |
| Mechanism | How the financial contribution is made. |

## Model principles

- Multiple funding channels can coexist.
- No funding channel is inherently superior to another.
- The model is descriptive rather than prescriptive.
- Definitions are independent of specific platforms,
  providers and technologies.
- Funding channels have unique and stable identifiers.
- Model changes are versioned and traceable.
- The model supports human-readable and machine-readable
  representations.

## Modelling approach

The model draws inspiration from the following standards:

- ISO 704 — Terminology work: Principles and methods.
- W3C SKOS — Simple Knowledge Organization System.

These standards provide guidance for defining concepts,
establishing terminology and classifying funding channels.

Formal compliance with these standards is not claimed.

## Machine-readable representation

Funding channel definitions are intended to be represented
in YAML and validated using JSON Schema.

The structured representation should support:

- Consistent interpretation
- Automated validation
- Automated assessment
- Version traceability
- Generation of human-readable documentation

The model and assessment methodology are maintained
separately.

## References

- [ISO 704](https://www.iso.org/standard/79077.html)
- [W3C SKOS Reference](https://www.w3.org/TR/skos-reference/)
- [YAML Specification](https://yaml.org/spec/)
- [JSON Schema Specification](https://json-schema.org/specification)
