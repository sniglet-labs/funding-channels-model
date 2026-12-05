# Funding Channels Model

## Purpose

The model provides a common vocabulary for describing
and classifying funding channels for open source software.

## Definition

A funding channel is a mechanism through which financial
resources or funded capacity are made available for the
development, maintenance or sustainability of open source
software.

## Funding channel categories

The model distinguishes five categories:

| ID | Category | Definition |
|---|---|---|
| PUR | Purchasing | Funding through the purchase of products or services. |
| DON | Donating | Funding through financial contributions. |
| PEO | People | Funding through the provision of paid human resources. |
| PRD | Product | Funding through financially supported product contributions. |
| GOV | Governance | Funding through organisational participation and shared financial responsibility. |

## Funding channels

### Purchasing

| ID | Name | Definition |
|---|---|---|
| PUR-01 | Project services | Purchasing services directly from the project organisation. |
| PUR-02 | Third-party services | Purchasing services from suppliers that financially support the project. |
| PUR-03 | Feature funding | Funding the development of specific features or improvements. |
| PUR-04 | Procurement with contribution requirements | Purchasing products or services with requirements to contribute back to the project. |

### Donating

| ID | Name | Definition |
|---|---|---|
| DON-01 | One-time donations | Providing a voluntary one-time financial contribution. |
| DON-02 | Recurring donations | Providing recurring voluntary financial contributions. |
| DON-03 | Sponsorship | Providing financial support through a sponsorship arrangement. |
| DON-04 | Grants | Providing financial support through grants or funding programmes. |

### People

| ID | Name | Definition |
|---|---|---|
| PEO-01 | Funded personnel | Making paid personnel available to support project development or maintenance. |

### Product

| ID | Name | Definition |
|---|---|---|
| PRD-01 | Funded upstream contributions | Financing software development that is contributed back to the upstream project. |

### Governance

| ID | Name | Definition |
|---|---|---|
| GOV-01 | Membership contributions | Providing financial contributions through organisational membership or participation. |
| GOV-02 | Joint development funding | Sharing the financial responsibility for software development. |
| GOV-03 | Structural public funding | Providing ongoing public funding through established financial arrangements. |
| GOV-04 | Financial stewardship | Assuming financial responsibility for establishing or sustaining an open source project. |

## Funding channel characteristics

| Characteristic | Description |
|---|---|
| Identifier | A unique and stable identifier. |
| Name | The preferred name of the funding channel. |
| Category | The primary category of the funding channel. |
| Definition | An unambiguous description of the funding channel. |
| Contributor | The party providing the funding. |
| Recipient | The party receiving the funding. |
| Mechanism | How funding is made available. |

## Model principles

- Multiple funding channels can coexist.
- No funding channel is inherently superior to another.
- The model is descriptive rather than prescriptive.
- Funding channels are independent of specific platforms,
  providers and technologies.
- Funding channels have unique and stable identifiers.
- Overlapping funding channels must not result in double
  counting of financial contributions.
- Unfunded voluntary contributions are outside the scope
  of the model.
- Model changes are versioned and traceable.
- The model supports human-readable and machine-readable
  representations.

## Modelling approach

The model draws inspiration from the following standards:

- ISO 704 — Terminology work: Principles and methods.
- W3C SKOS — Simple Knowledge Organization System.

Formal compliance with these standards is not claimed.

## Machine-readable representation

Funding channel definitions are intended to be represented
in YAML and validated using JSON Schema.

The model and assessment methodology are maintained
separately.

## References

The five funding channel categories are inspired by:

- Eva van Sloten (2026-12-01).
  [Hoe draag je bij aan het fundament van IT?](https://opensourcewerken.nl/blog/view/0245a0ec-90e6-4f79-8daa-18943e997d8c/hoe-draag-je-bij-aan-het-fundament-van-it).
  Open Source Werken (Dutch).

The funding channel definitions and their operationalisation
are developed by Sniglet.

### Modelling standards

- [ISO 704](https://www.iso.org/standard/79077.html)
- [W3C SKOS Reference](https://www.w3.org/TR/skos-reference/)
- [YAML Specification](https://yaml.org/spec/)
- [JSON Schema Specification](https://json-schema.org/specification)
