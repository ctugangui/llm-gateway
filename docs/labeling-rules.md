# Labeling rules

How to label `data/postings/labels.jsonl`. Answer each open decision once,
at the start of #7, then apply it to every posting.

## Open decisions (settle these at the start of #7)
- **languages:** Does shell/Bash count? Does TypeScript count when it's only used for infrastructure code (Populous CDK)?
- **seniority:** Title or body when they disagree (Seesaw)? Where do "Lead" (Huntington) and "Engineer 4" (Capital One) map?
- **remote:** "USA" with no remote status (Seesaw): remote or unknown? Does an explicit "Workplace Type: Office" win over flexible-work text (Huntington)?
- **salary:** min > max (Huntington): as posted or null? Several ranges by location (Capital One): lowest min / highest max, or null?
- **mentions_gateway:** Proposed definition: an LLM/AI gateway or model-access proxy. A network/home gateway does not count (Qualcomm).
- **mentions_cost_attribution:** Do "cost controls" count (Huntington)? Cost as a measure of agent performance (Vanta)?
- **Where a mention counts:** Only in the company blurb (Ocient)? Only in the title (Capital One)?

## Decided
(move each item here with its answer)
