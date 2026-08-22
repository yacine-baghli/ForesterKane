# ForesterKane

**The compliance copilot for urban trees.**

ForesterKane turns a property, a proposed tree intervention, and its supporting evidence into a complete, traceable case file. It checks the applicable local rules, identifies missing documents, calculates explainable preliminary outcomes, and prepares the case for a qualified human reviewer.

This project is being developed for the **Munich EHL Hackathon — Cognition track**, using **Devin** for agentic software engineering and workflow orchestration and **Entire** to preserve the AI-assisted development trail.

> ForesterKane does not issue permits or replace legal and arboricultural judgment. It helps people reach better-supported decisions faster.

## The problem

Urban-tree administration sits at the intersection of maps, local law, construction planning, ecology, field evidence, and long-running obligations. Even a seemingly simple request—“Can this tree be removed?”—can require a reviewer to answer several different questions:

- Is the parcel inside the legally protected area?
- Does the plant meet the species, form, and circumference rules?
- Is the planned activity regulated even if the tree is not felled?
- Is the application complete and is its evidence sufficient?
- Do emergency, construction, seasonal, or species-protection rules create a separate route?
- What replacement planting or compensation may be required?
- Has the replacement survived through the required monitoring period?

The result is repetitive case preparation for municipal staff, uncertainty and resubmissions for applicants, and fragmented evidence that can be difficult to audit later.

Munich makes the opportunity concrete:

- Its current tree-protection ordinance applies only within a mapped area defined by 81 controlling detail maps and generally protects qualifying plants from a trunk circumference of 60 cm.
- The city's 2023 balance recorded 7,788 protected trees in felling decisions and 7,361 replacement trees. These are tree records under the previous 80 cm ordinance, not application counts or proof that every tree was felled that year.
- In 2026 Munich tendered a specialist tree-management system with an estimated value of €504,105 net and a maximum estimated value of €727,785 net over 96 months. The scope includes migration, interfaces, integration, testing, support, and customisation—not merely points on a map.
- Germany's Agentic AI Hub selected 20 pilots across 19 municipalities to test agents that inspect applications, analyse documents, and prepare decision proposals. This validates the workflow category while reinforcing that accountable administrative decisions remain human work.

## Our solution

ForesterKane is an **intelligence and workflow layer**, not another tree map and not a satellite-imagery company.

Given an address or parcel, tree details, the intended work, and uploaded evidence, the product produces:

1. **Jurisdiction check** — resolves the parcel against the legally controlling protection area.
2. **Rule assessment** — applies a dated, municipality-specific rule pack to tree type, circumference, multi-stem measurements, intended intervention, and relevant exceptions.
3. **Evidence preflight** — checks required fields, plans, photographs, ownership information, reasons, and proposed replacement planting.
4. **Parallel-risk flags** — surfaces construction, emergency, seasonal, habitat, and landscape-protection workflows that require separate treatment.
5. **Explainable calculation** — reproduces deterministic calculations such as preliminary replacement-planting points and shows every input and rule used.
6. **Case packet** — assembles a sourced summary, missing-information request, and draft recommendation for a municipal specialist.
7. **Obligation tracking** — records planting evidence, deadlines, legal succession, and the five-year replacement survival obligation.

Every result carries its rule version, source, input evidence, confidence, and unresolved questions. A reviewer can correct, approve, or reject the proposed output before anything becomes official or is sent externally.

## MVP workflow

```mermaid
flowchart LR
    A[Address, tree data, intended work] --> B[Parcel and map lookup]
    A --> C[Document and photo intake]
    B --> D[Versioned local rule pack]
    C --> E[Completeness and evidence checks]
    D --> F[Deterministic assessment]
    E --> F
    F --> G[Traceable case packet]
    G --> H{Human review}
    H -->|Request more evidence| C
    H -->|Approve or revise| I[Export and obligation tracking]
```

The hackathon demo focuses on one bounded Munich workflow: **preflighting an individual tree-felling or major-pruning application**. A successful demo should:

- accept a Munich address and the application's core fields;
- establish whether the ordinance applies at that location;
- evaluate the 60 cm and multi-stem thresholds;
- distinguish a standard application from an emergency notification;
- list missing or contradictory evidence;
- provide a transparent preliminary replacement assessment; and
- generate a reviewer-ready packet with citations and an audit log.

Construction permitting, habitat assessment, outbound communications, and five-year field monitoring are designed into the model but are stretch or post-hackathon workflows.

## Why Devin

Devin is useful here at two levels.

### Building ForesterKane

Devin can implement and test vertical slices across ingestion, geospatial lookup, the rule engine, APIs, and the reviewer interface. Repeatable playbooks let the team delegate bounded engineering and validation tasks while retaining code review and test gates.

### Operating the workflow

Through its API, automations, browser tooling, and MCP integrations, Devin can orchestrate tasks such as:

- monitoring authoritative municipal pages for changed forms or guidance;
- opening a proposed rule-pack update and its regression tests;
- extracting structured fields from incoming case documents;
- drafting requests for missing information;
- synchronising approved case data with existing systems; and
- producing periodic exception and obligation reports.

The legal logic that can be stated as rules belongs in deterministic, tested code. Ambiguous concepts—such as reasonableness, vitality, safety, or evidentiary sufficiency—are surfaced to a person with the relevant context. Email or telephony would require separate services, explicit identities and permissions, an approval policy, and an auditable send step; they are not assumed to be autonomous native Devin actions.

## Safety and public-sector requirements

ForesterKane is designed around administrative accountability:

- **Human authority:** the system proposes; an authorised person decides.
- **Rule provenance:** every result points to the exact rule text, map, table, and effective date used.
- **Deterministic core:** thresholds, deadlines, and published calculations are code, not model guesses.
- **Uncertainty is visible:** missing data and judgment calls cannot silently become facts.
- **Reproducibility:** the same versioned inputs and rules reproduce the same mechanical result.
- **Least privilege:** integrations receive only the data and actions required for their task.
- **Approved communication:** no regulatory email, form submission, or call occurs without a configured approval gate.
- **Appeal-ready records:** user, timestamp, input, source, model or rule version, recommendation, correction, and final decision are retained according to policy.
- **Privacy by design:** collect the minimum personal data, separate tenants, encrypt data, and define retention and deletion policies before a real pilot.

## Business thesis

### Initial customer

The initial buyer is a **municipal tree-protection or planning authority**. The first users are specialist reviewers who need to process applications and retain defensible records. A secondary applicant-facing product can serve arborists, architects, property managers, and construction teams as a paid preflight channel while improving the quality of submissions received by authorities.

### What customers buy

They are not buying generic AI or raw imagery. They are buying:

- fewer incomplete applications and manual follow-ups;
- shorter preparation time per case;
- consistent application of the currently effective local rules;
- a defensible evidence and decision trail;
- integration with the systems they already operate; and
- portable rule packs for additional municipal workflows.

The commercial model is an annual software and support contract, plus implementation, integration, data migration, and municipality-specific rule-pack onboarding. Early pilots should be priced only after discovery establishes present handling cost, procurement constraints, and measurable value; this repository intentionally does not invent contract values.

### Go-to-market wedge

1. Prove the Munich application-preflight workflow with public rules and synthetic cases.
2. Validate it with municipal reviewers and with professionals who submit tree applications.
3. Run a tightly scoped, human-in-the-loop pilot using historical or sandboxed cases.
4. Demonstrate reduced preparation time and fewer completeness errors without lowering decision quality.
5. Expand into replacement compliance, construction-site tree protection, and another Bavarian municipality through a new versioned rule pack.

Municipal rules vary materially, so the scalable product is not a single Germany-wide decision tree. It is a shared case platform with jurisdiction-specific rules, provenance, tests, and effective dates.

## Defensibility

Tree crowns can already be detected from imagery by commercial and open-source systems. Recognition alone is therefore a weak moat for this project.

ForesterKane becomes defensible through the operational layer:

- a growing library of tested, versioned municipal rule packs;
- integrations into real application and case-management workflows;
- structured corrections and outcomes from qualified reviewers;
- high-quality links between parcels, evidence, rules, actions, and obligations; and
- a trusted audit architecture suitable for administrative review.

Imagery, LiDAR, and field sensors can later enrich a case, but they are evidence inputs rather than the product's identity.

## Validation plan

The immediate goal is evidence of workflow pain and pilot demand—not compliments about the idea.

### During and immediately after the hackathon

- Interview municipal tree reviewers, district participants, arborists, architects, and property managers about the last real case they handled.
- Map current handling time, hand-offs, systems, common missing documents, and failure modes.
- Demonstrate the MVP using synthetic data, then request feedback on each conclusion and source.
- Ask for access to anonymised historical cases or a controlled sandbox and define a measurable pilot.
- Seek two design partners or letters of intent rather than broad, noncommittal interest.
- Prepare a short submission for Cognition's startup programme and relevant German municipal innovation programmes.

### Pilot metrics

- time from intake to reviewer-ready case;
- percentage of missing fields detected before specialist review;
- false-negative rate for missing or conflicting evidence;
- agreement between deterministic calculations and expert calculations;
- number and type of human corrections;
- time spent per follow-up request; and
- complete provenance coverage for every recommendation.

No external outreach should represent synthetic results as field validation, and no journal submission should describe a prototype as a deployed system.

## Roadmap to a company

| Phase | Target | Deliverable |
| --- | --- | --- |
| Hackathon | August 2026 | Working Munich preflight demo, pitch, and interview pipeline |
| Validation | Q3–Q4 2026 | Design partners, historical-case evaluation, security and procurement requirements |
| Pilot | Q4 2026 | Controlled municipal or professional-user pilot with measured outcomes |
| Formation | Q1 2027 | Company formation, repeatable deployment package, and first contracted implementation |
| Expansion | 2027 | Replacement monitoring, construction workflows, and additional local rule packs |

## What this project is not

- It is not an autonomous permitting authority.
- It is not legal advice or a substitute for an arborist, ecologist, or municipal specialist.
- It is not a carbon-credit, logging-optimisation, wildfire, or utility-vegetation product.
- It does not assume that every map detection is a legally verified individual tree.
- It does not claim that outbound emails or calls happen without governed third-party integrations.
- It does not need to own satellites or train a proprietary vision foundation model to create value.

## Repository status

This repository currently contains the product definition and research-backed scope. Implementation is the next checkpoint. Entire is enabled with Git-ref checkpoints so the team's agent-assisted development history can be reviewed alongside the code.

## Primary sources

The product assumptions above are grounded in primary sources; operational and historical figures retain their stated dates.

- [Munich tree-protection guidance and application workflows](https://stadt.muenchen.de/infos/baumschutzverordnung.html)
- [Enacted Munich Tree Protection Ordinance, published 30 December 2025](https://stadt.muenchen.de/rathaus/stadtrecht/vorschrift/901/version2/0.html)
- [Munich guidance for replacement planting and compensation calculations](https://stadt.muenchen.de/dam/jcr%3A00d976ce-1dad-4017-a53e-7340857830f6/Erlaeuterungen%20und%20Anwendungshinweise%20zur%20neuen%20Baumschutzverordnung%202026.pdf)
- [Munich integrated tree balance for 2023](https://stadt.muenchen.de/dam/jcr%3A46777981-bca2-4f95-9cfc-066a795394ab/baumbilanz_2023.pdf)
- [TED notice 182461-2026: Munich tree-management system](https://ted.europa.eu/en/notice/-/detail/182461-2026)
- [German DigitalService: Agentic AI Hub](https://digitalservice.bund.de/projekte/agentic-ai-hub)
- [Devin API documentation](https://docs.devin.ai/api-reference/overview)
- [Devin automations](https://docs.devin.ai/product-guides/automations)
- [Devin computer-use and browser automation](https://docs.devin.ai/work-with-devin/computer-use)
- [Devin MCP integrations](https://docs.devin.ai/work-with-devin/mcp)

---

**Vision:** begin with one difficult, measurable Munich workflow; become the trusted compliance infrastructure for urban nature management across municipalities.
