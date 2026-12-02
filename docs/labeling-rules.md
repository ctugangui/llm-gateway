# Labeling rules

How to label `data/postings/labels.jsonl`. Apply these to every posting.
Guiding principle: a label records what the posting text says, not how well
the role fits me. If a rule needs judgment the text can't support, the
extractor will be scored wrong for disagreeing with it.

## Decided (Dec 2)

### languages
- Count every language the posting names as something you'd write, including
  shell/Bash and TypeScript used only for infrastructure code (Populous CDK).
- Normalize to lowercase. `shell`, `sh` and `bash` all become `"bash"`.

### seniority
- The title wins when it has a level word (junior, senior, staff, principal...).
- When the title has no standard level word ("Lead", "Engineer 4"), map by the
  body's required years of experience: under 2 → `junior`, 2–5 → `mid`,
  5–8 → `senior`, 8+ → `staff`.

### remote
- An explicit structured field ("Workplace Type: Office") beats flexible-work
  prose. Huntington → `onsite`.
- A location with no stated work arrangement ("USA", Seesaw) → `unknown`.
  The label describes the posting. Whether a role fits my remote or Portland
  search is a filter applied later, not a label.

### salary
- min > max (Huntington): treat it as a typo and swap them.
- Several ranges by location (Capital One): lowest min, highest max.

### mentions_gateway
- True only for an LLM/AI gateway or model-access proxy. A network, home or
  edge gateway does not count (Qualcomm → false).

### mentions_cost_attribution
- True for anything about measuring or controlling AI/compute spend:
  "cost controls" (Huntington) and cost as an agent performance measure
  (Vanta) both count.
- The name is narrower than the rule. Consider renaming it to `mentions_cost`
  before Sprint 3 turns these fields into the Pydantic schema.

### Where a mention counts
- The title and the role-specific sections (responsibilities, requirements)
  count. The company blurb does not (Ocient → false).

## Ambiguous while labeling
(add any field or posting that made you hesitate)
