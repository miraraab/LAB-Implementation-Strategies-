# AI Agent Implementation Strategies – Research Summary

> **Lab:** Implementation Strategies Extra  
> **Author:** Mira Raab  
> **Date:** May 2026  

---

## 1. Case Studies Reviewed

### Case Study 1: DoorDash – Voice Support Agent (AWS Bedrock + Claude)

**Use Case:** Automated voice support for Dashers (delivery drivers) at massive scale.  
**Technology:** Amazon Bedrock, Anthropic Claude, custom voice pipeline  

**Implementation:**
- Phase 1: Define the highest-volume, most repetitive call categories (order status, payment issues)
- Phase 2: Build voice agent with strict latency requirements (<2.5s response time) — tested on real call recordings
- Phase 3: Production rollout handling hundreds of thousands of calls daily
- Timeline: ~6–9 months from scoping to full production (2024–2025)

**Challenges:**
- Latency was a hard constraint — users hang up if voice response exceeds ~3 seconds; solved by optimizing model calls and caching
- Escalation design: poorly designed human handoffs would erase containment gains — invested heavily in context-passing at handoff

**Results:**
- Handles hundreds of thousands of Dasher support calls daily
- Conversational latency at or below ~2.5 seconds
- Reduces escalations to human agents by several thousand per day

**Key Learnings:**
- Latency SLAs must be defined before architecture is chosen, not after
- The hardest part is not the AI — it's the handoff to humans when AI fails
- Narrow use case → fast, measurable win

---

### Case Study 2: Klarna – Customer Service AI Agent

**Use Case:** Replace a significant portion of customer service capacity with a single AI agent.  
**Technology:** GPT-based agent, custom integration with Klarna's backend systems  

**Implementation:**
- Phase 1: Shadow mode — agent ran in parallel with human agents; no customer-facing output
- Phase 2: Limited rollout for low-stakes queries (order status, returns)
- Phase 3: Full deployment across customer-facing channels
- Timeline: ~12 months from pilot to full scale (2023–2024)

**Challenges:**
- Initial over-scoping caused quality issues; Klarna *reduced* agent scope mid-rollout — a key lesson in iterative narrowing
- Repeat inquiry rate rose initially when agent gave incomplete answers → forced continuous feedback loop
- Regulatory considerations around financial advice required strict guardrails

**Results:**
- Equivalent output of 853 full-time customer service agents as of Q3 2025
- $60 million in annual savings
- 25% drop in repeat inquiries after scope refinement

**Key Learnings:**
- Scope reduction mid-rollout is not failure — it is good engineering
- Define KPIs (repeat inquiry rate, CSAT, containment) before first line of code
- Feedback loops between agent output and human review must be automated, not manual

---

### Case Study 3: ServiceNow – Internal IT Support ("Now-on-Now")

**Use Case:** Deploy AI-powered IT support deflection internally, at enterprise scale (as a proof point for selling the same to customers).  
**Technology:** ServiceNow Now Assist, RAG over internal knowledge base  

**Implementation:**
- Phase 1: Identify highest-volume IT tickets (password resets, "report an issue" forms)
- Phase 2: Deploy Now Assist on top of existing knowledge base — no new data creation required
- Phase 3: Instrument deflection metrics per channel and ticket type
- Timeline: Phased across 2023–2024; metrics published in 2024 white paper

**Challenges:**
- Knowledge base quality was the limiting factor — agent could only be as good as the articles it retrieved
- "Deflection" metric was contested internally — needed clear methodology (non-creation within a time window + positive engagement signal)
- Change management: support engineers worried about role displacement

**Results:**
- Up to 54% deflection on the "Report an issue" form
- +14% employee self-service; +10% customer self-service
- 12–17 minutes of agent time saved per case
- ~$5.5M annualized savings from case/incident avoidance

**Key Learnings:**
- Knowledge base quality is a prerequisite, not an afterthought
- Define and agree on deflection methodology before launch — ambiguity erodes trust in results
- Internal deployment first = de-risked proof of concept + credibility with external customers

---

### Case Study 4: EY – Enterprise-Scale Agentic AI Operating System

**Use Case:** Unify 400,000+ employees onto a single agentic AI platform spanning intelligence, orchestration, data, and governance.  
**Technology:** Microsoft Azure, Microsoft 365, NVIDIA, custom EY Fabric data layer  

**Implementation:**
- Phase 1 (Foundation): Deploy EY.ai EYQ — governed GenAI environment with centralized model catalog, guardrails, multimodal capabilities
- Phase 2 (Orchestration): Add orchestration layer for autonomous, end-to-end multi-step workflows across Microsoft 365 and EY Fabric
- Phase 3 (Surface agents): Embed agents directly into email, documents, meetings — lifecycle management + security layer
- Phase 4 (Data governance): Governed, permissioned, lineage-rich data infrastructure tied across cloud ecosystems
- Timeline: Multi-year initiative; 2024–2026 execution window

**Challenges:**
- Scale (400,000+ users, 40+ countries) required centralized governance *before* agentic rollout — not concurrently
- Regulatory and client confidentiality requirements demanded fine-grained data permissions at agent level
- Avoiding "yet another tool" syndrome: users needed agents embedded in existing workflows (email, docs) to drive adoption

**Results:**
- Single unified platform across 400,000 employees
- Agents embedded in everyday tools — no context switching required
- Sets the foundation for multi-agent coordination at enterprise scale

**Key Learnings:**
- Governance and data infrastructure must be built *before* scaling agents — not after
- Embedding agents in existing tools (email, docs) is the single biggest driver of adoption
- You don't need a new tool; you need the existing tools to become agentic

---

### Case Study 5: Smarsh – Knowledge Base Automation + Customer Agent "Archie"

**Use Case:** Automate knowledge base article creation, then deploy a customer-facing AI agent.  
**Technology:** Salesforce Agentforce platform  

**Implementation:**
- Phase 1 (Q4 2024): Identify use case portfolio — internal stakeholders aligned on starting with knowledge base creation
- Phase 2 (Q1 2025): Acquire Agentforce platform; set up infrastructure
- Phase 3 (Q2 2025): Deploy autonomous knowledge base article creation agent; replace human-written articles
- Phase 4 (Q3 2025): Launch customer-facing "Archie" agent on Smarsh Central portal (with avatar for humanization)
- Timeline: ~12 months from ideation to customer-facing deployment

**Challenges:**
- Years of manual knowledge base creation meant inconsistent quality — agent quality was capped by article quality (same as ServiceNow)
- Avatar design ("Archie") was a deliberate trust-building decision — users engage more with agents that have identity
- Phasing mattered: internal agent first, customer-facing agent second — trust was built sequentially

**Results:**
- Autonomous KB article creation at scale (previously required engineers worldwide)
- Customer-facing agent handling support queries on Smarsh Central
- Faster onboarding and reduced support ticket volume

**Key Learnings:**
- Start with internal-facing agents to build organizational trust and refine quality before customer exposure
- Giving the agent a name and face meaningfully increases user engagement
- Sequential phasing (internal → customer-facing) is a reliable risk management pattern

---

## 2. Common Patterns Identified

### Implementation Phases
All five case studies followed a recognizable phase structure:
1. **Scoping / portfolio identification** — narrow down to highest-volume, lowest-risk use case
2. **Internal / shadow deployment** — test with real data, no external exposure
3. **Limited rollout** — controlled user group, instrument everything
4. **Full deployment** — scale with feedback loops in place

No case study went directly from concept to full deployment. Every successful one included at least one internal or limited phase first.

### Recurring Challenges
| Challenge | Appeared In |
|---|---|
| Knowledge base / data quality as hard constraint | ServiceNow, Smarsh |
| Defining metrics before deployment | Klarna, ServiceNow |
| Latency / performance SLAs | DoorDash |
| Governance and permissions at scale | EY |
| Change management / user adoption | EY, Smarsh, ServiceNow |

### Success Factors Across All Cases
- **Narrow scope at launch** — every winning implementation started smaller than initially planned
- **Internal use first** — de-risks, builds credibility, produces real data for stakeholder buy-in
- **Pre-defined KPIs** — success was measured before deployment, not improvised afterward
- **Feedback loops** — automated pipelines to detect quality degradation and trigger retraining/refinement
- **Executive sponsorship** — DeVry CIO: *"You need all the stakeholders in every way"*

### Technology Patterns
- RAG over internal knowledge base is the dominant architecture for information-retrieval agents
- Voice agents require additional latency optimization layer beyond standard LLM APIs
- Multi-agent coordination requires a governance/orchestration layer before deployment, not after
- Embedding agents in existing tools (email, Slack, portals) drives higher adoption than standalone interfaces

---

## 3. Best Practices (by Category)

### Planning & Scoping
- **Start with the highest-volume, most repeatable workflow** — where automation ROI is fastest and most defensible
- **Define 2–3 KPIs before any code is written** — deflection rate, CSAT, MTTR, cost-per-case
- **Involve legal, compliance, and data governance teams at Phase 0** — retroactive governance kills momentum

### Technology Selection
- **Match architecture to latency requirements** — voice requires <3s; text-based support tolerates more
- **Audit knowledge base quality before choosing RAG** — garbage in, garbage out; fix data first
- **Prefer existing platforms over custom builds** for first deployment — reduce variables, faster to value

### Implementation Phases
- **Shadow mode first** — run agent in parallel with humans before replacing anything
- **Phase internally before externally** — internal users are more forgiving, provide better feedback, and build organizational trust
- **Scope reduction mid-rollout is valid strategy** — Klarna's refinement improved outcomes, not a sign of failure

### Stakeholder Management
- **Secure C-suite sponsorship explicitly** — not just IT, but operations, legal, HR
- **Communicate displacement risk proactively** — ServiceNow addressed support engineer concerns early
- **Show internal wins before customer exposure** — credibility is earned, not assumed

### Change Management
- **Embed agents in tools users already use** — not a new portal, but existing email/Slack/CRM
- **Give the agent an identity** — name, avatar, consistent persona increases engagement (Smarsh "Archie")
- **Train users, not just the model** — adoption requires human onboarding, not just technical deployment

### Risk Mitigation
- **Instrument everything from day one** — you cannot improve what you cannot measure
- **Design human escalation paths before launch** — not as an afterthought
- **Build approval gates for irreversible actions** — never allow autonomous agents to execute destructive operations without human sign-off

---

## 4. Implementation Framework

### Phase 1: Proof of Concept (2–4 weeks)
**Objective:** Validate technical feasibility on a real but low-risk use case  
**Activities:**
- Select single, high-volume, low-stakes workflow
- Define success KPIs with stakeholders
- Build minimal working prototype using existing tools/platforms
- Run against synthetic or anonymized data

**Success Criteria:** Agent produces correct output on 80%+ of test cases  
**Risks:** Scope creep → mitigate by hard cap on use cases in this phase  
**Stakeholders:** Engineering, Product, 1 domain expert  
**Timeline:** 2–4 weeks

---

### Phase 2: Internal Pilot (4–8 weeks)
**Objective:** Test with real data and real users; no external exposure  
**Activities:**
- Deploy in shadow mode (agent runs alongside humans, output not shown to end users)
- Instrument all KPIs defined in Phase 1
- Collect structured feedback from internal users
- Iterate on prompt, retrieval, and tool configurations

**Success Criteria:** KPIs within 10% of target; internal user satisfaction >70%  
**Risks:** Knowledge base quality issues → mitigate by data audit before phase start  
**Stakeholders:** Add operations, customer success, legal/compliance  
**Timeline:** 4–8 weeks

---

### Phase 3: Limited External Rollout (6–8 weeks)
**Objective:** Validate at real-world scale with controlled external user group  
**Activities:**
- Deploy to 5–20% of real users
- A/B test: agent vs. baseline
- Monitor for quality drift, edge cases, escalation gaps
- Build automated feedback loop (flag low-confidence responses for human review)

**Success Criteria:** KPIs at or above target; escalation rate within acceptable threshold  
**Risks:** Scope too broad → reduce scope rather than reduce quality thresholds  
**Stakeholders:** Add executive sponsors, communications team  
**Timeline:** 6–8 weeks

---

### Phase 4: Full Deployment + Continuous Improvement (ongoing)
**Objective:** Scale to full production; establish ongoing governance  
**Activities:**
- Roll out to 100% of target users
- Establish monthly quality reviews
- Define re-training/refinement cadence
- Document lessons for next agent initiative

**Success Criteria:** Sustained KPI performance; no quality regression over 90 days  
**Risks:** Context drift (65% of enterprise AI failures) → mitigate with automated data freshness checks  
**Stakeholders:** Full organization; ongoing executive review  
**Timeline:** Ongoing

---

### Critical Success Factor Checklist

- [ ] Use case selected based on volume + repeatability, not novelty
- [ ] 2–3 KPIs defined and agreed upon before Phase 1
- [ ] Data/knowledge base quality audited before RAG implementation
- [ ] Shadow mode included before any user-facing deployment
- [ ] Human escalation path fully designed (not "to be decided")
- [ ] Approval gates exist for any irreversible agent actions
- [ ] C-suite sponsor named and actively engaged
- [ ] Legal and compliance reviewed at Phase 0
- [ ] Feedback loop automated (not dependent on manual review)
- [ ] Agent embedded in existing user tools, not standalone portal

---

## 5. Key Insights

1. **The "pilot trap" is the #1 failure mode.** 60% of DIY AI initiatives fail to scale past pilot. The gap is not technical — it's the absence of defined KPIs, governance, and feedback loops before deployment. (Source: AI Monk, 2026)

2. **Scope reduction is strategy, not retreat.** Klarna's public reversal on agent scope — and subsequent $60M savings — is the clearest proof that narrowing scope mid-rollout is a valid, often superior, approach.

3. **Data quality is the real constraint.** In RAG-based implementations (the majority), the knowledge base is the ceiling. Two case studies (ServiceNow, Smarsh) independently confirmed this. No amount of model sophistication compensates for poor retrieval data.

4. **Adoption is won in the interface, not the model.** EY's and Smarsh's adoption success came from embedding agents into email, documents, and existing portals — not from building new interfaces. Users adopt what requires no behavioral change.

5. **Governance must precede scale.** EY built data permissions, model catalogs, and compliance guardrails before scaling to 400,000 users. Teams that skip this step retroactively build governance under production pressure — the highest-risk scenario.

6. **The math on multi-step agents is brutal.** At 85% per-step accuracy, a 10-step workflow succeeds only 20% of the time. Implication: keep workflows short, or design explicit checkpoints for human verification between steps.

---

## 6. Anti-Patterns to Avoid

| Anti-Pattern | Description | Red Flag |
|---|---|---|
| **Big Bang Deployment** | Skip pilot phases, deploy to full user base at once | "We'll fix issues in production" |
| **Dumb RAG** | Retrieve data without quality filtering, ranking, or recency checks | No source validation before context window construction |
| **All-or-Nothing Autonomy** | No approval gates between agent decisions and irreversible actions | Agent can DELETE, SEND, or SUBMIT without human confirmation |
| **Undefined KPIs** | Deploy first, measure later — or use proxy metrics that don't reflect real value | "We'll know success when we see it" |
| **Mega-Prompt Architecture** | One enormous prompt tries to handle every scenario | >20 steps in a single agent instruction set |
| **Context Drift** | Agent's knowledge becomes stale; no mechanism to detect or refresh | No data freshness monitoring; 65% of enterprise failures (MemU, 2026) |
| **Tool Catalog Explosion** | Too many tools degrade agent accuracy (hallucination scales with toolbelt size) | >20 tools in a single agent's available set |
| **Skipping Change Management** | Technical deployment without user training or communication | Zero user onboarding plan; agent launch treated as IT release, not org change |
| **Marketing Metrics** | Report "deflection" or "containment" without defining the methodology | Metrics change definitions between reports |
| **Scope Inflation** | Keep expanding agent scope mid-rollout without re-validating KPIs | "Let's also make it do X while we're at it" |

---

## References

1. DoorDash + AWS Bedrock: https://aws.amazon.com/solutions/case-studies/doordash/ (2024–2025)
2. Klarna AI Agent ROI: https://aimonk.com/agentic-ai-examples-enterprise-roi-case-studies/ (AI Monk, 2026)
3. ServiceNow Now-on-Now: ServiceNow 2024 "Now-on-Now" Now Assist case study + white paper on self-service measurement
4. EY Enterprise Agentic AI OS: https://www.ey.com/en_se/insights/ai/building-an-enterprise-scale-agentic-ai-operating-system (2026)
5. Smarsh + Agentforce: https://www.cio.com/article/4149449/4-agentic-ai-success-stories.html (CIO.com, April 2026)
6. Anti-patterns (technical): https://atlan.com/know/agent-harness-failures-anti-patterns/ (2026)
7. Anti-patterns (enterprise): https://achan2013.medium.com (Allen Chan, March 2026)
8. Failure rates: S&P Global 2025 AI initiative abandonment data; MIT/NANDA Report cited in HBR, August 2025
9. Google Cloud AI case studies: https://cloud.google.com/transform/101-real-world-generative-ai-use-cases-from-industry-leaders (2026)
10. Vellum implementation guide: https://www.vellum.ai/blog/ai-agent-use-cases-guide-to-unlock-ai-roi

---

## README

**How to read this submission:**

| File | Content |
|---|---|
| `AI_Agent_Implementation_Strategies.md` | Main research summary — all 5 lab steps in one document |

**Structure maps to lab requirements:**
- Section 1 → Step 1 (5 Case Studies)
- Section 2 → Step 2 (Pattern Analysis)
- Section 3 → Step 3 (Best Practices)
- Section 4 → Step 4 (Implementation Framework)
- Sections 5 & 6 → Step 5 (Key Insights + Anti-Patterns)
