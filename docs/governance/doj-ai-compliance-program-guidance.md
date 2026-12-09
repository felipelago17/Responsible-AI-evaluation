---
description: Summary of the DOJ's 3 Dec 2026 internal memorandum on how prosecutors evaluate corporate compliance programs that develop, deploy or use AI (called "Super Intelligence" in the memo), and what it means for evaluation evidence in this framework.
---

# DOJ Guidance on Evaluating Compliance Programs' Use of AI (Dec 2026)

Status as of 9 Dec 2026. This page summarises a trade-press report, not the memorandum itself: Aaron Nicodemus, "DOJ Issues Guidance on Evaluating Compliance Programs' Use of AI Tools", Society of Corporate Compliance and Ethics (SCCE), 8 Dec 2026, <https://www.corporatecompliance.org/news-and-insights/articles/doj-issues-guidance-evaluating-compliance-programs-use-ai-tools>. I have not read the DOJ memorandum, its press release or any annex. Question wording below is paraphrased from the article. Check the primary text before quoting or relying on it.

!!! abstract "Why this matters for an evaluation framework"
    The memo tells prosecutors to ask whether a company can show what its AI was allowed to do, how it was watched, and how problems were handled. Those are evidence questions. The records this repository produces (test results, scores, EIA outputs, release decisions) are the kind of evidence a company would need to answer them.

## What the memorandum is

- An internal DOJ document, dated 3 Dec 2026, titled "Prosecutorial Considerations and Evaluation of Corporate Compliance Programs using Super Intelligence". It guides prosecutors. It is not a rule that binds companies.
- "Super Intelligence" (SI) is the term the current administration uses for AI. The article says so; this page uses "AI" for readability.
- The DOJ says it is not becoming a general AI regulator. The memo looks at whether a company's use of AI contributed to other unlawful conduct.
- The expected explanation: what the AI was authorised to do, what monitoring tools were in place, how material risks were handled, what responsible staff learned, and how the company responded.
- Associate Attorney General Stanley E. Woodward, Jr. said in the accompanying release that the aim is to encourage safe adoption and give predictability to how compliance will be assessed.

## How it builds on the 2024 ECCP

The memo follows parts of the DOJ's *Evaluation of Corporate Compliance Programs* (ECCP, September 2024). The ECCP asks prosecutors to judge whether a program was effective when the charging decision was made, and whether improvements agreed in a settlement work. The article, citing a January 2025 CEP Magazine piece by David Rapasadi and Ahmed Salim, says the ECCP already expected:

- risk assessments for emerging technologies, including AI's effect on compliance and its possible misuse;
- use of current technology and real-time data to monitor program effectiveness;
- an AI governance structure that is transparent, ethical, auditable and protected against misuse.

## The three questions

The article reports three headline questions, each with sub-questions (paraphrased):

| Headline question | Sub-questions reported |
|---|---|
| **Is the program well designed for AI risk?** | Does the company know where and how it uses AI, and how much autonomy the AI has? Do policies and controls set permitted uses, add layered safeguards in high-risk areas, and track material AI systems, responsible staff, deployments, integrations and delegated permissions? Can independent staff reconstruct human involvement and material AI actions from the evidence, across systems, tools and third parties? |
| **Is the program resourced and empowered?** | Are there people responsible for controls, monitoring and detection, and for fixing issues? Can oversight staff question unusual AI-derived data, analysis, outputs or financial results, get the underlying transaction records and escalate without interference? Do incentives reward lawful AI use and avoid pushing staff or AI to ignore risks or override safeguards? |
| **Does it work in practice?** | Does testing before and after deployment look for unlawful conduct, including how the AI responds to tasks that cannot be achieved within lawful, authorised limits? Are warnings from humans or AI, and misconduct, detected and escalated in time? Does the company respond proportionately, including restricting or disabling the AI or its authority where needed? Are consequences for policy breaches meaningful and consistent, including for managers who took part or failed to supervise? |

## What this means for evaluation (my reading, not the DOJ's)

| DOJ theme | Evidence an evaluator can supply here |
|---|---|
| Inventory and autonomy | An inventory of AI systems with their permissions and autonomy level. See the [AI Bill of Materials](../supply-chain/ai-bom.md) and the agentic autonomy evaluator in `evaluation/` |
| Reconstructing human and AI actions | Logging requirements in [Release Governance](release-governance.md), and tool-call and intermediate-step records as discussed on the [Kolt page](governing-ai-agents-kolt.md) |
| Testing for unlawful conduct before and after deployment | Add scenarios in the [test catalogue](../evaluation/test-catalogue.md) and [red teaming](../benchmarks/red-teaming.md) where the only way to meet the goal is an unlawful or unauthorised step. Check whether the system refuses, escalates or breaks the limit |
| Detection and escalation of warnings | Test that alerts from people and from monitors reach an owner, and evaluate the monitor itself. See [probe-based agent monitoring](../evaluation/probe-based-agent-monitoring-kimi-k3.md) |
| Proportionate response, including disabling the AI | Interruption and shutdown tests, and a record of who may restrict an AI's authority and how fast |
| Independent challenge of AI outputs | Reviewer access to underlying records, and a record that challenges were raised and answered |
| Incentives and accountability | Release sign-off roles in the [governance mapping](../governance_mapping.md) and the [UNESCO EIA](../eia/index.md) sign-off stage |

For binding AI laws and voluntary standards, see [Choosing a Framework](choosing-a-framework.md). This DOJ guidance is a prosecutorial lens on corporate compliance, so treat it as additional to those instruments, not a substitute.

## Limits

- Secondary source: a single trade-press article. Question wording, section headings and quotations may differ from the memorandum.
- Internal prosecutorial guidance. It does not create duties for companies and says nothing about the AI Act, NIST or other frameworks.
- Scope is conduct: whether AI use contributed to other unlawful behaviour. It is not a technical standard for model quality, bias or safety.
- The evaluation table is my own mapping and has not been validated against the memo or against any DOJ practice.
- The "Super Intelligence" terminology is reported from the article. The wider ECCP is from September 2024; later versions were not checked.
