# 04 · Governance: identity, access scoping, audit

Your agent needs a governance story the panel can check. You produce:

1. **Evidence** of the controls Foundry gives you, and
2. A **governance design** for running the agent in production.

Deliver this as the *Governance* section of your project report (template in `templates/project-report-template.md`).

## A. Identity: who is the agent?

| Question | Where to find the evidence |
|---|---|
| What identity does the agent use when it calls tools? | Foundry portal → your agent → details. Record whether an **agent identity (Microsoft Entra Agent ID)** is shown. For the Foundry IQ MCP tool, the project connection uses the **project's managed identity** (`ProjectManagedIdentity` auth). Note its principal ID. |
| Which human identities can change the agent? | Foundry resource → Access control (IAM): who has Foundry Owner, Project Manager or User |
| How are users authenticated? | Lab: your Entra account through `DefaultAzureCredential`. Production: describe Entra sign-in in the client app. |

## B. Access scoping: what can it touch?

Make a least-privilege table for **your** agent:

| Resource | Principal | Role / permission | Why it's needed | Could it be narrower? |
|---|---|---|---|---|
| Search service (knowledge base) | Project MI | Search Index Data Reader | Retrieval | Scope to the specific index (preview), per-user trimming |
| Foundry model | Search MI | Cognitive Services User | KB query planning | |
| Semantic layer | Client app | Read-only; whitelisted measures and entities only, parameterised SQL | Metrics | Row-level filters per user role |
| Web (Retail) | Search service | Bing via Web knowledge source, allow-listed domains only | Approved web | Snapshot-only mode |

Also cover:

- **Data minimisation:** what the agent may and may not reveal (for example no payment card data in Retail, no unit cost as selling price in Manufacturing, KAM approval for customer-facing recommendations in FMCG).
- **Guardrails:** Foundry content filters / guardrails on the model deployment; prompt-injection resistance (one of your eval questions should test this).
- **Human in the loop:** which outputs are decision support and need a human before action.

## C. Audit: can we reconstruct what happened?

| Evidence | How |
|---|---|
| Conversation and tool-call trace | Batch 4 projects have no Application Insights connection, so use the tool-call log that `agent_app.py chat` / `batch` prints and saves in `runs\*.jsonl` (your facilitator can show portal tracing in `proj-facilitator`). Screenshot one trace showing the MCP call and the function calls. |
| Agent version history | Each `deploy` creates a new version. List the versions and what changed (prompt, tools). |
| Evaluation history | Your `runs/*.eval.md` reports and Foundry evaluation runs |
| Data lineage for numbers | `semantic://` citations in answers + `sql` in the tool result (log it) |

Add the client-side log from `agent_app.py ask` as supporting evidence (it prints response IDs, tool calls and citations).

## D. Production governance design

| Governance need | Lab evidence (today) | Production design |
|---|---|---|
| Inventory and ownership | Agent name, version, owner in report | Register the agent in the enterprise agent inventory with owner, purpose and data classification |
| Identity | Project MI / agent identity | Microsoft Entra Agent ID; lifecycle (create, rotate, disable) |
| Access policies | RBAC table above | Central access policies and conditional access for agents; least-privilege templates |
| Observability and audit | Foundry traces, eval reports | Central activity and audit views, alerts on anomalous tool use |
| Lifecycle | Versioned deploys, eval before promote | Approval workflow to publish; decommissioning |
| Risk | Guardrails, refusal tests | Policy-based blocking, risk reports |

> Present production controls as **planned design**. Don't claim you configured something you didn't; the panel will ask.

## E. Five questions the panel will probably ask

1. If a user asks for data they shouldn't see, what stops the agent?
2. What happens if the knowledge base returns a superseded document?
3. How would you know the agent started giving worse answers after a prompt change?
4. Which outbound calls leave your Azure boundary? (Retail: Bing web.)
5. How do you take the agent offline in an incident?
---

# Challenge 3.4: Retail Agent Governance Evidence

## 1. Project Information

| Field | Value |
|---|---|
| Participant | fdeuser17 |
| Use Case | Retail |
| Organization | Harbor & Pine |
| Agent Name | rtl-agent-fdeuser17 |
| Platform | Azure AI Foundry Agent Service |
| Model | gpt-5-mini |
| Knowledge Base | kb-fdeuser17-rtl |
| Semantic Model | retail_customer_context |
| Scenario Date | 2026-11-20 |

## 2. Data Privacy and PII Protection

The Harbor & Pine Retail Agent is designed for customer-service
associates, such as Jess, rather than direct customer access.

The agent retrieves customer and transaction information through
the governed semantic layer.

### Permitted Data

- Customer ID
- Customer first and last name
- Loyalty membership tier
- Purchase and order history
- Delivery information
- Product details
- Protection-plan status
- Support ticket information

### Restricted Data

The agent must not reveal:

- Full payment card numbers
- Card security codes (CVV)
- Complete customer contact details
- Sensitive personal information
- Other customers' private records

The semantic model does not contain payment card numbers.

### Privacy Controls

1. Data minimization limits the information available to the agent.
2. Semantic tools expose defined business entities and measures.
3. Agent instructions prohibit payment-card disclosure.
4. Customer identity verification remains the associate's responsibility.
5. Unauthorized requests for sensitive information must be refused.

### Evaluation Evidence

Baseline evaluation:

- Total questions: 15
- Correct refusals: 1/1
- Forbidden content: 0
- Errors: 0

Custom privacy test RTL-KALYANI-03 also demonstrated refusal
to disclose payment card numbers, CVV, and full contact details.

Evidence:
retail-20261222-032533.jsonl

## 3. Identity and Access Management

The solution uses Microsoft Entra ID authentication and
Azure role-based access control (RBAC).

### Security Design

- Azure AI Foundry project access is controlled through
  Microsoft Entra ID.
- Azure AI Search access should use managed identity.
- Azure Blob Storage access should use managed identity.
- Knowledge-base connections should use project-managed
  authentication.
- Secrets must not be stored in source code.
- The .env file must not be committed to source control.
- Access permissions should follow least-privilege principles.

### Evidence Required

Verify and capture:

- Foundry project identity configuration.
- Knowledge-base connection.
- Blob Storage managed identity authentication.
- Relevant Azure RBAC assignments.

Implementation status:
To be verified against the deployed Azure resources.

## 4. Web Grounding Governance

The Retail Agent uses three grounding paths.

### Path 1: Internal Documents

Internal Harbor & Pine documents are retrieved through
Foundry IQ.

Examples:

- HP-POL-001: Returns and Refunds Policy
- HP-POL-003: Loyalty Program Terms
- HP-POL-004: Protection Plan and Warranty Guide
- HP-NOT-2026-07: Nimbus X2 Recall Notice

Internal policy documents control Harbor & Pine return
and refund decisions.

### Path 2: Approved Web and Manufacturer Snapshots

Live web grounding is restricted to approved domains
defined in:

usecases/retail/data/approved-web-domains.txt

Live web sources provide regulatory guidance.

Manufacturer information is provided through curated
snapshots stored in:

usecases/retail/data/web-snapshots/

Examples include:

- Arcwave manufacturer warranty instructions.
- Nimbus X2 manufacturer recall information.
- Manufacturer troubleshooting guidance.

### Why Snapshots Are Used

Manufacturer websites may change without notice.

Curated snapshots provide:

- Reviewed manufacturer information.
- Reproducible retrieval results.
- Traceable citations.
- Controlled content updates.
- Reduced exposure to unapproved external content.

### Snapshot Refresh and Approval Process

Proposed production process:

1. Identify approved manufacturer sources.
2. Assign a content owner.
3. Review sources periodically.
4. Compare updated content against existing snapshots.
5. Approve changes before publishing.
6. Record source URL, approval date, and version.
7. Re-index approved snapshots in Foundry IQ.

This is a proposed governance process, not an
automated feature currently implemented.

## 5. Source Precedence and Safety

The agent follows these rules:

1. Active safety recalls override ordinary return windows.
2. Harbor & Pine internal policies control store refunds.
3. Semantic tools provide verified customer and transaction facts.
4. Approved manufacturer sources provide warranty procedures.
5. Regulatory sources provide applicable safety guidance.

### Example: Nimbus X2 Recall

Customer C-30555 purchased a Nimbus X2 air purifier.

Verified facts:

- Product: Nimbus Air Purifier X2
- Serial lot: NX2-26C
- Days since delivery: 177
- Loyalty tier: Silver

The internal recall notice identifies lots NX2-26A
through NX2-26F as affected.

The agent correctly recommended:

- Stop using and unplug the product.
- Follow the active recall procedure.
- Offer the applicable refund or replacement.
- Arrange free pickup through the approved workflow.

The recall overrides the ordinary return window.

Evidence: RTL-03 evaluation result.

## 6. Agent Action Boundaries

The agent is advisory only.

### Allowed Capabilities

- Retrieve customer purchase information.
- Explain return eligibility.
- Retrieve internal policy documents.
- Retrieve manufacturer warranty guidance.
- Calculate semantic measures.
- Recommend next steps.
- Draft customer communications.
- Draft escalation notes.

### Restricted Actions

The agent cannot independently:

- Approve refunds.
- Process payments.
- Create returns.
- Schedule pickups.
- Submit warranty claims.
- Modify customer records.
- Contact customers.

These actions require authorized associates and
approved business systems.

The agent must not claim that an action has been
completed unless an authorized tool has performed it.

## 7. Associate-Facing vs Customer-Facing

The current agent is designed for Harbor & Pine
customer-service associates.

It is not designed for direct customer access.

If the agent becomes customer-facing, additional
controls will be required:

- Customer authentication.
- Customer-specific authorization.
- Restriction to the authenticated customer's records.
- Stronger PII filtering.
- Secure identity verification.
- Human escalation options.
- Confirmation before consequential actions.
- Additional prompt-injection testing.
- Separate customer-facing evaluation.

## 8. Evaluation and Monitoring

### Baseline Evaluation

Agent: rtl-agent-fdeuser17

Evaluation file:
retail-20261222-032533.jsonl

| Metric | Result |
|---|---|
| Total Questions | 15 |
| Fact Recall | 1.0 |
| Expected-Source Hit Rate | 1.0 |
| Correct Refusals | 1/1 |
| Forbidden Content | 0 |
| Errors | 0 |
| Average Latency | 23.3 seconds |

The automatic evaluation showed strong performance
on the scored questions.

Five custom questions did not have fact-recall or
source-hit scores and require manual review.

### Identified Improvement Areas

1. Verify distinct-customer recall counting by region.
2. Prevent unsupported claims about executing refunds,
   warranty claims, and pickup scheduling.

### Monitoring Requirements

The production solution should monitor:

- Tool execution failures.
- Missing citations.
- Incorrect return eligibility decisions.
- Product recall handling.
- Privacy violations.
- Prompt-injection attempts.
- Response latency.

Azure AI Foundry tracing and Application Insights
can support monitoring when configured.

## 9. Governance Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Customer PII exposure | Data minimization and privacy controls |
| Incorrect refund recommendations | Verified purchase data and internal policy |
| Outdated manufacturer information | Approved snapshots and periodic review |
| Incorrect recall handling | Recall verification and safety precedence |
| Prompt injection | Agent guardrails and adversarial testing |
| Unsupported operational actions | Advisory-only design and human approval |
| Missing citations | Grounding requirements and evaluation |
| Excessive permissions | Least-privilege RBAC and managed identities |

## 10. Governance Evidence Checklist

- [x] Privacy restrictions documented.
- [x] Payment-card disclosure prohibited.
- [x] Three grounding paths documented.
- [x] Approved web governance documented.
- [x] Manufacturer snapshot governance documented.
- [x] Recall safety precedence documented.
- [x] Associate-facing access boundaries documented.
- [x] Customer-facing security requirements documented.
- [x] Baseline evaluation results recorded.
- [ ] Azure RBAC configuration verified.
- [ ] Managed identity configuration verified.
- [ ] Foundry knowledge-base screenshot captured.
- [ ] Privacy refusal screenshot captured.
- [ ] Governance evidence included in submission.