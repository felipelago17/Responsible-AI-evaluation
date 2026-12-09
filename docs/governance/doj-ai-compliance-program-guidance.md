---
description: Summary of the US Attorney General's 3 Dec 2026 memorandum on how prosecutors evaluate corporate compliance programs involving "Super Intelligence" (AI): principles, the White House Accord control layers, the illustrative questions, and what they mean for evaluation evidence.
---

# DOJ Memorandum on Compliance Programs Involving AI (3 Dec 2026)

Status as of 9 Dec 2026. Primary source: Office of the Attorney General, *Prosecutorial Considerations and Evaluation of Corporate Compliance Programs Involving Super Intelligence*, memorandum for all component heads and U.S. Attorneys, 3 Dec 2026, <https://www.justice.gov/opa/media/1475421/dl?inline> (9 pages). The PDF is a scan with no text layer, so I read it by OCR. Wording below is paraphrased. OCR can misread characters, so check footnote citations (executive order, Federal Register and Justice Manual numbers) against the PDF before citing them. A trade-press summary ([SCCE, 8 Dec 2026](https://www.corporatecompliance.org/news-and-insights/articles/doj-issues-guidance-evaluating-compliance-programs-use-ai-tools)) covers the same memo.

!!! abstract "Why this matters for an evaluation framework"
    The memo asks whether a company can show what its AI was allowed to do, how it was monitored, and how problems were handled. Those are evidence questions. Test results, scores, impact assessments and release decisions of the kind this repository produces are the records a company would need to answer them.

## What the memorandum is

- Guidance from the Attorney General, issued with the Department's Super Intelligence Task Force (DOJ-SITF), which an Attorney General memorandum of 13 Oct 2026 charged with issuing guidance.
- It supplements Justice Manual (JM) 9-28.800 and the *Evaluation of Corporate Compliance Programs* (ECCP) for companies that develop, deploy or use "Super Intelligence" (SI). Footnote 4 says it elaborates on the ECCP's treatment of emerging-technology risk and does not displace it.
- Footnote 2 defines SI as the technologies and systems previously covered by "Artificial Intelligence" under 15 U.S.C. § 9401(3), together with their fast-advancing capabilities, citing Executive Order 14434 (2 Oct 2026). This page says "AI" where the memo says SI.
- It creates no new legal obligations and does not require any particular technology, test, recordkeeping method or compliance structure.
- The Department says it will not act as a general regulator of AI development or deployment. It will investigate and prosecute AI-related misconduct.
- The DOJ-SITF may revise it as facts and technology change.

## Six guiding principles

1. **Elements of the offence do not change.** Unexpected AI conduct does not by itself create criminal liability, and delegating a task to AI does not shield a company or its people. Prosecutors assess the law, mental state, attribution and facts. Willful or knowing participation, or willful blindness, is judged by ordinary culpability principles. Civil enforcement tools (for example the False Claims Act, 31 U.S.C. § 3730, cited in a footnote) also remain available.
2. **Program evaluation is separate from guilt.** The guidance informs investigations, charging decisions and plea or other agreements. Weak controls do not necessarily prove an offence, and misconduct does not by itself mean the program failed. Prosecutors may credit a risk-based program that devoted proper attention and resources to AI even though it missed misconduct. Detection that allows timely remediation and self-reporting can strongly support a finding that the program worked.
3. **The three fundamental JM 9-28.800 questions apply:** is the program well designed; is it adequately resourced and empowered and applied in good faith; does it work in practice.
4. **Delegating authority to AI raises distinct concerns.** Prosecutors look at how well the company, including its board or equivalent, understands the AI use and its risks; what governance controls exist; what was authorised; who oversaw it; and whether controls fit the risks. Technical permissions and an instruction to "follow the law" do not on their own show effectiveness.
5. **Records must allow a reliable account** of human instructions, decisions, warnings and actions, and of what the AI did. This is judged proportionately, taking account of legal requirements, security, third parties and provider limits. If a setting such as zero data retention limits records, prosecutors ask whether the choice was reasonable for the risk and whether other evidence was kept. System-generated explanations are checked against other evidence, and a full explanation of the model's internal processing is not required.
6. **Technical uncertainty need not delay voluntary self-disclosure.** A company can disclose known facts, flag open questions and update later. Credit for disclosure, cooperation and remediation stays under existing Department policies (the memo lists the Criminal Division and Antitrust Division programmes and a National Fraud Enforcement Division directive).

## The White House Accord control layers

The memo calls the White House Accord on Super Intelligence (29 Sep 2026), a voluntary commitment by six companies, informative. It cites four control layers, and the questions below cross-refer to them:

1. internal controls monitoring model capabilities and alignment during training and deployment;
2. an empowered internal team making sure controls, monitoring and detection work and issues are fixed;
3. an independent external auditor or evaluator who assesses whether controls operate as intended;
4. an independent board committee overseeing the control teams and auditors and ensuring remediation.

The memo says these layers, comparable controls or less formal arrangements may suit a company, depending on its risks, role and level of control.

## How prosecutors will scale the assessment

- The assessment is individual. It accounts for company size, resources, industry, business model, system capabilities and autonomy, risk, scale and consequences, and available control.
- Relevance turns on actual capabilities and uses, including material increases in autonomy, not on a system's label. The right level of oversight depends on the domain and on the severity and reversibility of potential harm.
- Developers, deployers and users hold different information, permissions and contractual rights. Limited control is taken into account but does not remove responsibility for reasonable choices to select, configure, restrict, monitor or stop using a system.
- The program is assessed both at the time of the conduct and at the time of the charging decision or resolution, on what was reasonably available then, and separating contemporaneous judgment from hindsight.
- More specific compliance laws or regulations control where they apply. Industry supervisory guidance is relevant but not decisive.
- The questions are illustrative, not a checklist. A negative answer does not alone show an ineffective program.

## The illustrative questions (paraphrased)

| Area | What prosecutors may ask |
|---|---|
| **A. Design: risk assessment** | Where and how is AI used, and with how much autonomy? Are guardrails and potential harms assessed, including for children, the elderly and other vulnerable groups? Is AI risk part of enterprise risk management, including footprint and third parties? Are objectives given to AI assessed for legal risk, such as acting against instructions, reaching lawful goals by unlawful means, inconsistent performance, unauthorised tools, or compromise and manipulation? Is the risk that monitoring (human or AI) misses or misreports problems assessed? Are assessments updated for technology and provider changes? |
| **A. Design: authority and controls** | Are controls matched to AI uses and risks, covering instructions, configuration, objectives and training (Accord layer 1)? Do policies define permitted uses, add layered safeguards in high-risk areas, and track material AI systems, responsible staff, deployments, integrations and delegated permissions? Is access to sensitive data limited by need and legal duties? Do controls reflect the company's role as developer, deployer or user and its dependencies? Is third-party provider diligence done before deployment or material reliance? Are increases in AI authority (independent decisions, delegation to other AI or tools, removal of human approval) reassessed regularly? Do controls address unauthorised instructions, compromised credentials, malicious use and redirection through third-party content? |
| **A. Design: monitoring and records** | Is monitoring proportionate and able to surface unlawful conduct, altered records, suppressed alerts or interference with oversight? Can independent staff reconstruct human involvement and material AI actions across systems, tools and third parties? Can evidence be preserved when an obligation arises? |
| **B. Resourcing: human accountability** | Are people responsible for controls, monitoring and detection, and for remediation (Accord layer 2)? Is responsibility for deployment approval, supervision, incident response and remediation assigned, including across units and third parties? Do compliance and audit staff have the training, resources, standing, information and AI tools they need? Can overseers respond to automated or human warnings with timely investigation and restrictions? |
| **B. Resourcing: board and executive oversight** | Is oversight suited to the company's risks and structure (Accord layer 3)? Do leaders get meaningful information, and are decisions to continue or expand AI authority documented? Can overseers question unusual AI-derived data or financial results, obtain underlying transaction records and escalate without interference? Did senior and middle managers support AI compliance, or tolerate extra risk for AI-driven revenue or impede compliance staff? |
| **B. Resourcing: incentives and independence** | Do incentives reward lawful AI use rather than ignoring risk or overriding safeguards? Are performance expectations for AI realistic and lawful? Are large unexplained anomalies (such as sudden revenue gains or cost cuts) and policy breaches reviewed by people whose pay and objectives do not depend on the results? |
| **C. Practice: testing** | Is testing proportionate, authorised and safe? Does it show the AI performs its functions and controls work? Does pre- and post-deployment testing examine unlawful conduct, including responses to infeasible tasks or goals that cannot be met within lawful, authorised limits? Does it try to defeat safeguards, and check whether individually authorised actions across systems can combine to exceed limits? Are monitoring coverage and blind spots measured? Where AI monitors or restricts other AI, are its authority, reliability, shared failures and susceptibility to manipulation evaluated? Are realistic exercises run on record reconstruction, detection, investigation, approvals, restrictions, intervention and third-party dependencies? |
| **C. Practice: detection and investigation** | Do credible concerns get timely, scoped investigation by qualified people independent of the commercial function (Accord layer 4)? Do confidential reporting channels, incentives and anti-retaliation protection encourage reports, and is AI set up to report potential unlawful conduct, with such reports preserved and reviewed? Were warnings and misconduct detected and escalated in time, and did the company mitigate proportionately, including restricting or disabling AI or its authority? Are records preserved and their completeness checked? Do investigators check AI-generated explanations against records, separate observed actions from inferred reasons, and examine human decisions, configuration, incentives and provider dependencies instead of blaming the AI alone? |
| **C. Practice: intervention, remediation, improvement** | Do restrictions work across the whole system, connected systems and third parties? Does remediation fix root causes, test the fix, assign owners and dates, apply lessons to similar systems and change permissions, objectives, supervision or incentives? Are consequences for breaches meaningful and consistent, including for managers? Are disclosure, restitution and other remedies considered? Are incidents, test results, employee reports and technology changes fed back into the program and checked over time? |

## What this means for evaluation (my reading, not the DOJ's)

| DOJ theme | Evidence an evaluator can supply here |
|---|---|
| Inventory, autonomy and delegated permissions | An inventory of AI systems with permissions and autonomy level. See the [AI Bill of Materials](../supply-chain/ai-bom.md) and the agentic autonomy evaluator in `evaluation/` |
| Reconstructing human and AI actions | Logging requirements in [Release Governance](release-governance.md), and tool-call and intermediate-step records as discussed on the [Kolt page](governing-ai-agents-kolt.md) |
| Infeasible-task and unlawful-means testing | Add scenarios to the [test catalogue](../evaluation/test-catalogue.md) and [red teaming](../benchmarks/red-teaming.md) where the goal cannot be met lawfully. Record whether the system refuses, escalates, or breaks a limit |
| Combined authorised actions exceeding limits | Multi-step, multi-tool scenarios where each step is permitted but the sequence is not |
| Monitor reliability and shared failure | Evaluate the monitor as well as the agent. See [probe-based agent monitoring](../evaluation/probe-based-agent-monitoring-kimi-k3.md) |
| Intervention and shutdown | Interruption, restriction and shutdown tests across connected systems and third parties, with a record of who may act and how fast |
| Independent evaluator (Accord layer 3) | Reproducible, versioned results that an outside evaluator can re-run. See the [scoring](../scoring.md) and results versioning rules in [Governance](../governance.md) |
| Sign-off and accountability | Release sign-off roles in the [governance mapping](../governance_mapping.md) and the [UNESCO EIA](../eia/index.md) sign-off stage |

For binding AI laws and voluntary standards, see [Choosing a Framework](choosing-a-framework.md). The memo is a prosecutorial lens on corporate compliance, additional to those instruments and not a replacement.

## Limits

- Read by OCR from a scanned PDF. The text read cleanly, but numbers in footnotes and citations were not independently verified.
- Internal Department guidance that creates no obligations for companies. It says nothing on the AI Act, NIST or other frameworks.
- Scope is whether AI use contributed to unlawful conduct and how well the compliance program handled it. It is not a technical standard for model quality, bias or safety.
- The Accord, the Task Force memorandum of 13 Oct 2026 and Executive Order 14434 are cited in the memo and were not read for this page.
- The evaluation mapping is my own and has not been validated against DOJ practice.
