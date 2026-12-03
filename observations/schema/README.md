# Observation formats and historical correspondence

Documented on 2026-12-02. Format validation describes file structure, not the truth,
causal interpretation or primary-evidence completeness of an observation.

| Format | Schema | Bound record |
| --- | --- | --- |
| `legacy-summary-v1` | [legacy-summary-v1.schema.json](legacy-summary-v1.schema.json) | [2026-01-07-incognito-multiagent.json](../2026-01-07-incognito-multiagent.json), preserved unchanged |
| Structured observation format | [observation.schema.json](observation.schema.json) | No retrospective binding of the January summary is asserted |

The legacy schema records the shape actually used in the January file. It does not
relax the existing structured schema, rename the historical keys or manufacture
missing evidence. Its version is explicit in the schema filename and title.

## Correspondence and unavailable information

| Historical field | Structured concept | Limit |
| --- | --- | --- |
| `test_date` | `observation_date` | Direct date correspondence |
| `agents` | `agents` | Names as reported; parenthetical mode labels remain labels |
| `days_since_site_launch`, `days_since_github_launch` | Parts of `context` | Relative durations do not supply a complete environment or source-exposure record |
| `questions` | Topic labels related to `prompts` | Q1/Q2/Q3 labels are not full prompts; original wording is unavailable in this record |
| `key_findings` | Reported summary related to `observed_behaviors` | Flags and lists are claims in a summary, not distributed model responses |
| `critical_negations_to_reinforce`, `next_test_recommended_on` | Proposed follow-up | These are historical proposals, not measured effects or a current execution schedule |
| `examples_of_hallucinations` | Reported examples | Category descriptions, not authenticated verbatim quotations |

No automatic conversion to the structured format is claimed. In particular, missing
`context`, `prompts` and `observed_behaviors` must not be filled with invented values.
Applying the separate structured schema directly to the unchanged January record
fails its four required-field checks; that failure does not establish that a historical
validation had been advertised or bypassed.
