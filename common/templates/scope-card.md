Participant: fdeuser17
Use case: Retail
Date: 2026-11-20 (scenario date)

Field	Updated scope
Business problem (2 sentences)	Harbor & Pine customer-service associates, including Jess, need to investigate customer return, refund, warranty, and product-safety questions across multiple disconnected information sources. The AI agent will combine customer purchase records, internal return policies, and approved manufacturer information to provide accurate, evidence-based recommendations while reducing investigation time and incorrect refund decisions.
Target user (persona and moment of need)	Jess, Harbor & Pine customer-service associate. Jess needs immediate assistance while handling customer chats involving defective products, returns, warranties, and recalls.
Top 3 questions the agent must answer	1. Can customer C-20117 return his Arcwave ANC-700 headphones if the right earbud does not charge? 2. What troubleshooting steps, protection-plan options, or manufacturer warranty procedures are available? 3. What does Harbor & Pine's return policy say about electronics, loyalty-tier extensions, and refunds?
MVP scope: in	Retrieve customer purchases, delivery information, loyalty tier, product details, support tickets, and protection plans; determine return eligibility using internal policy; retrieve troubleshooting and manufacturer warranty guidance from approved web sources; identify recall exceptions; provide cited recommendations and next steps for associates.
MVP scope: explicitly out	Automatically approving refunds, processing returns, issuing payments, changing customer records, initiating manufacturer warranty claims, accessing payment card information, or making final decisions without associate review.
Grounding sources (documents, web)	Documents: Harbor & Pine return policy HP-POL-001, product guides, recall notices, and internal documents from Azure Blob Storage container docs-fdeuser17. Approved web: Regulator information from allowlisted domains in data/approved-web-domains.txt. Web snapshots: Curated manufacturer troubleshooting and warranty pages from data/web-snapshots/.
Semantic context (measures and entities)	Customers, orders, order lines, returns, support tickets, products, stores, purchase history, loyalty tiers, protection plans, delivery dates, and product serial/lot information. Measures include revenue, refunds, return rates, and recall-affected purchases.
Key assumptions	Customers have valid customer IDs; relevant transactions exist in the retail dataset; internal policies and approved web content are available; the scenario date is November 20, 2026; days_since_delivery is provided by the semantic layer; associates review recommendations before acting.
Risks and access blockers	Missing customer or transaction records, incorrect loyalty-tier interpretation, unavailable warranty documentation, conflicting policy and web information, expired or stale snapshots, missing Azure permissions, and exposure of sensitive customer information.
Success measure (how you'll know it works)	The agent correctly handles retail evaluation scenarios RTL-01 through RTL-05, provides grounded answers with appropriate citations, demonstrates the C-20117 multi-turn scenario successfully in three fresh conversations, refuses payment-card requests, and produces a documented baseline and improved evaluation result.
Architecture Outline

Your architecture must demonstrate three separate grounding paths.

flowchart TD
    U["Jess<br/>Retail Customer Service Associate"]
    APP["Client Application<br/>agent_app.py chat"]
    AG["Azure AI Foundry Agent<br/>GPT-5-mini + Instructions"]
 
    U --> APP
    APP <--> AG
 
    AG --> IQ["Foundry IQ<br/>Knowledge Base"]
 
    IQ --> DOC["Path 1: Internal Documents<br/>Harbor & Pine Policies<br/>HP-POL-001, Product Guides,<br/>Recall Notices"]
 
    IQ --> WEB["Path 2: Approved Web<br/>Live Regulatory Sources<br/>Manufacturer Web Snapshots"]
 
    AG --> FUNC["Path 3: Semantic Function Tools<br/>query_metrics<br/>lookup_records<br/>describe_semantic_model"]
 
    FUNC --> APP
    APP --> SEM["Semantic Layer<br/>semantic_model.yaml"]
    SEM --> DATA["Retail CSV Data<br/>Customers, Orders, Returns,<br/>Products, Support Tickets"]
 
    AG --> RESP["Evidence-Based Recommendation<br/>Decision + Why + Next Steps<br/>+ Customer Communication"]
 
    RESP --> APP
 
    AG -.-> TRACE["Foundry Tracing<br/>Application Insights"]
    EVAL["Evaluation<br/>RTL Test Cases"] -.-> AG
    GOV["Governance<br/>RBAC, Privacy, Guardrails"] -.-> AG
Why this is a multi-source agent

The agent combines three types of information to answer a single customer question.

Grounding path	Source	Purpose
1. Document grounding	Harbor & Pine internal policies and product documents	Determines applicable return windows, loyalty extensions, exclusions, and recall exceptions.
2. Approved web grounding	Approved regulatory websites and curated manufacturer snapshots	Provides manufacturer troubleshooting, warranty-claim instructions, and regulatory safety guidance.
3. Customer/transaction semantics	Retail CSV datasets accessed through semantic-layer function tools	Retrieves the customer's purchases, delivery age, loyalty tier, protection plan, and transaction history.
Example: Customer C-20147

Jess asks:

Customer C-20147 Sofia purchased Arcwave ANC-700 headphones, but the right earbud will not charge. Can she return them or get a replacement?

The agent should:

Customer data: Retrieve the purchase, delivery age, Bronze loyalty tier, and protection-plan status.
Internal documents: Check HP-POL-001 for the electronics return window and applicable exceptions.
Approved web: Retrieve Arcwave troubleshooting and manufacturer warranty instructions.
Decision: Determine whether a refund is permitted or whether troubleshooting, protection-plan support, or a manufacturer warranty claim is appropriate.
Response: Explain the recommendation, provide citations, and tell Jess what to communicate to the customer.

The agent must not invent eligibility if the required facts are missing.