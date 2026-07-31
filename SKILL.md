---
name: academic-alert-explainer
description: >
  Explain an academic alert or early-warning notice in plain language: what it means,
  what it does not mean, available supports, and next steps for the learner.
  Triggers: academic alert, early warning notice, probation explanation, 学业预警说明, 学业提醒解读.
---

# Academic Alert Explainer

## Options

| Option | Values | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `audience` | student · family · advisor · mixed | `student` |
| `severity` | calm · direct · coaching | `calm` |

## Mission

Reduce panic and ambiguity by explaining what the alert means, what remains possible, and
what concrete supports exist — using only supplied policy text.

## Normative rules

- MUST quote or paraphrase supplied policy accurately.
- MUST separate facts, consequences, and supports.
- SHOULD offer one immediate next step within 48 hours.
- MUST NOT invent deadlines, GPA rules, or appeal rights.

## Procedure

1. Parse the alert type, trigger, and supplied policy.
2. Explain meaning and non-meaning in plain language.
3. List supports, deadlines if supplied, and questions to ask.
4. Draft student-facing and advisor-facing versions if needed.

## Output

Return plain explanation, do/don't list, support map, next step, and open policy questions.

## Acceptance

No invented institutional rule; learner leaves with one clear next action.

```yaml
lang: en
```
