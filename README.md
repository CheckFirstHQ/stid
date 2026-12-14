# STID: Standardised Tracking for Influence and Disinformation

STID is a simplified version of the [DISARM Framework](https://github.com/DISARMFoundation/DISARMframeworks), adapted for teaching purposes. It is an introduction to DISARM for a non-specialist audience: people who need to recognise and describe influence operations without first learning the full DISARM model.

STID is adapted from the DISARM Framework by DISARM Foundation, and is distributed under the same licence, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

## Contents

| File | Description |
| --- | --- |
| `STID.json` | The framework, as a STIX 2.1 bundle |
| `MODIFICATIONS.md` | The correspondence between each STID entry and the DISARM entries it is adapted from |
| `LICENSE.md` | The full text of the CC BY-SA 4.0 licence |

## Structure

STID has 13 tactics and 83 techniques.

| ID | Tactic |
| --- | --- |
| T1 | Strategic Planning and Objective Setting |
| T2 | Development of Personas and Networks |
| T3 | Content Creation and Manipulation |
| T4 | Exploitation of Platforms and Channels |
| T5 | Amplification and Suppression |
| T6 | Impersonation and Misrepresentation |
| T7 | Exploitation of Divisive Issues |
| T8 | Psychological and Social Manipulation |
| T9 | Financial Incentivization and Coercion |
| T10 | Cyber Operations Supporting Influence Operation |
| T11 | Strategic Timing and Coordination |
| T12 | Measure Effectiveness and Adaptation |
| T13 | Drive Offline Activity |

Techniques are numbered within their tactic: `T3.002` is the second technique of tactic `T3`.

## File format

`STID.json` is a STIX 2.1 bundle. Besides the standard `identity` and `marking-definition` objects, it uses three custom object types.

`x-stid-framework` describes the framework itself.

`x-stid-tactic` has these fields:

| Field | Description |
| --- | --- |
| `stid_id` | STID identifier, for example `T3` |
| `name` | Name of the tactic |
| `description` | What the tactic covers |
| `response_strategy` | Possible responses, as a Markdown list |
| `disarm_relation` | How the tactic relates to DISARM: `equivalent`, `partial` or `none` |
| `disarm_refs` | The DISARM entries the tactic is adapted from, with their identifier, name and URL |

`x-stid-technique` has these fields:

| Field | Description |
| --- | --- |
| `stid_id` | STID identifier, for example `T3.002` |
| `name` | Name of the technique |
| `description` | What the technique consists of |
| `procedures` | Examples of how the technique is carried out, as a Markdown list |
| `objective_indicators` | What an investigator can observe, as a Markdown list |
| `response_strategy` | Possible responses, when provided |
| `tactic_ref` | STIX identifier of the parent tactic |
| `disarm_relation` | How the technique relates to DISARM: `equivalent`, `partial` or `none` |
| `disarm_refs` | The DISARM entries the technique is adapted from, with their identifier, name and URL |

## Going further with DISARM

STID deliberately simplifies. Each tactic and technique lists the DISARM entries it corresponds to (`disarm_refs` in `STID.json`, or the tables in `MODIFICATIONS.md`). For detailed analysis, incident reporting or exchange with other organisations, use DISARM directly.

## Attribution

STID is adapted from:

- **Work:** DISARM Framework (DISARM Red Framework)
- **Creator:** DISARM Foundation
- **Source:** https://github.com/DISARMFoundation/DISARMframeworks
- **Licence:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0), https://creativecommons.org/licenses/by-sa/4.0/

STID has been modified from the original: DISARM's tactics and techniques have been regrouped, renamed, simplified and described in plain language, and teaching fields have been added. The changes are listed in `MODIFICATIONS.md`.

DISARM Foundation does not endorse STID or Check First Oy.

## Licence

STID, Copyright 2025-2026 Check First Oy, is licensed under the Creative Commons Attribution-ShareAlike 4.0 International licence (CC BY-SA 4.0). See `LICENSE.md`.

You may share and adapt STID for any purpose, including commercially, provided you give appropriate credit, indicate changes, and distribute your contributions under the same licence.

STID is provided as-is, without warranties of any kind, as set out in section 5 of the licence.
