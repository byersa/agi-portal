# Automation Groups International (AGI) — HEMP Source Specification (`automationgroups.org`)

## 1. Why AGI Exists (Mission, Vision & Objectives)
<!-- Maps to runtime/components/addon/agi/hemp/business-case.xml -->

- **Core Problem:**
  Open-source ERP platforms—specifically Moqui Framework and its predecessor, the Apache Open For Business (OFBiz) project—deliver enterprise-grade capabilities comparable to proprietary suites costing hundreds of thousands of dollars[cite: 1]. Despite zero software license cost, widespread adoption among small businesses and developing economies has been held back by a steep learning curve, high implementation friction, and buyer hesitation over committing funds without confidence in long-term, competitive support[cite: 1]. Without a sustainable marketing, training, and ecosystem layer, these platforms remain under-adopted and under-resourced relative to their technical value[cite: 1].

- **Mission (What AGI Does Today):**
  Automation Groups International (AGI, `automationgroups.org`) builds and stewards a non-profit, open-source cooperative ecosystem around `mr-moqui` (and Apache OFBiz)[cite: 1]. AGI connects prospective adopters, independent system integrators, educators, hosting providers, and sponsors so organizations can adopt transparent, maintainable ERP software without vendor lock-in[cite: 1].

- **Vision (Long-Term Outcome — "Big Tech for Everyman"):**
  AI-assisted development in `mr-moqui` removes boilerplate coding drudgery and lowers the technical barrier to entry, freeing human system integrators to focus on creative solution architecture, real-world workflow alignment, staff onboarding, data sovereignty/security, and accountability[cite: 1]. Unlike opaque AI-generated code, `mr-moqui` builds on modular, battle-tested ERP foundations that remain inspectable and maintainable over decades[cite: 1]. By pairing accessible technical-college-level training, independent multi-model code attestation, vetted hosting partners, and a competitive network of integrators, AGI turns ERP integration into a thriving, accessible skilled trade—creating a self-reinforcing cycle of business adoption, local economic empowerment, and sustainable ecosystem funding[cite: 1].

- **Key Objectives (Prioritized, Verifiable Goals):**
  1. **Communicate the AGI & `mr-moqui` Value Proposition:** Present the mission, "Big Tech for Everyman" positioning, and transparent open-architecture benefits clearly to prospective clients, integrators, educators, and civic/economic sponsors[cite: 1].
  2. **Deliver Tiered Practitioner & User Training:** Provide introductory and advanced training curricula enabling both technical-college-level newcomers and experienced developers to build and support `mr-moqui` solutions[cite: 1].
  3. **Operate a Guided Evaluation Sandbox with Clean Portability:** Enable prospective clients and integrators to spin up a time-bounded evaluation sandbox, prototype a real business solution, and export their work cleanly to run on self-hosted hardware or an AGI-partnered hosting provider[cite: 1].
  4. **Connect Clients with Accountable Integrators:** Register prospective clients and vetted system integrators, facilitate transparent matchmaking, and publish verified client feedback on integrator strengths and specialties[cite: 1].
  5. **Host Public Community & Developer-Only Forums:** Operate open community discussion spaces alongside a dedicated developer-only forum where integrators collaborate with AI tools and peers to solve tough implementation problems[cite: 1].
  6. **Establish Trustworthy Attestation & Hosting Standards:** Support independent multi-model security/quality attestation for shared components and partner with hosting providers that guarantee strict client data isolation and privacy[cite: 1].
  7. **Sustain Ecosystem Operations Without High Entry Barriers:** Keep initial small-business entry accessible while funding ongoing portal, sandbox, and platform stewardship through transparent integrator/partner revenue-share, commercial certifications, and sponsor/economic-development grants[cite: 1].

---

## 2. Real People & External Groups (Actors)
<!-- Maps to runtime/components/addon/agi/hemp/actors.xml -->
<!-- Rule: Human roles or external organizations only; never "AGI Portal" or "The System" -->

- **`Visitor` (Portal Visitor):** Prospective user, developer, or organization exploring AGI's mission, educational materials, and offerings before registering[cite: 1].
- **`Client` (Owner / Client):** Business owner or organizational decision-maker evaluating, funding, and adopting an `mr-moqui` solution[cite: 1].
- **`ClientUser` (End User):** Day-to-day operational staff at a client organization using the implemented `mr-moqui` application[cite: 1].
- **`BusinessAnalyst` (Business Analyst):** Practitioner who works with client stakeholders to capture real-world workflows, validate requirements, and verify alignment with HEMP process stories[cite: 1].
- **`SystemIntegrator` (System Integrator / Developer):** Technical practitioner or firm using `mr-moqui`, AI tooling, and AGI resources to design, customize, secure, deploy, and support client solutions[cite: 1].
- **`CodeAttestor` (Code Attestor):** Independent reviewer or multi-model audit contributor verifying shared components against security, privacy, and maintainability standards[cite: 1].
- **`HostingProvider` (Hosting Provider):** External infrastructure partner offering `mr-moqui` and private/local LLM hosting with contractual client data-privacy guarantees[cite: 1].
- **`Trainer` (Instructor / Curriculum Author):** Educator or economic-development partner creating and delivering introductory and expert training programs[cite: 1].
- **`Sponsor` (Donor / Economic Development Sponsor):** Civic agency, nonprofit, or aligned organization funding workforce training, local business modernization, or AGI operations[cite: 1].
- **`BoardSteward` (AGI Steward):** Cooperative governance representative overseeing charter compliance, partner/attestation standards, and treasury stewardship.

---

## 3. Core Workflows (Process Stories)
<!-- Maps to runtime/components/addon/agi/hemp/story/*.xml -->
<!-- Rule: Every step follows "<Actor> <active domain verb phrase>..." — no UI verbs (click, submit, display, navigate) -->

### Summary Story: `AutomationGroupsOperations`
1. `Visitor` reviews AGI mission materials, training pathways, and ecosystem offerings (`detail`: `VisitorDiscoveryAndRegistration`).
2. `Client` evaluates `mr-moqui` in a time-bounded sandbox and exports the resulting solution (`detail`: `SandboxEvaluationAndExport`).
3. `Client` engages a `SystemIntegrator` and `BusinessAnalyst` to deliver and support a production solution (`detail`: `ClientIntegratorMatchingAndDelivery`).
4. `SystemIntegrator` collaborates in developer forums, publishes attested components, and contributes ecosystem support (`detail`: `IntegratorCommunityAndAttestation`).
5. `Trainer` and `Sponsor` publish courses and fund regional adoption initiatives (`detail`: `TrainingAndSponsorPrograms`).

### Detailed Story 1: `VisitorDiscoveryAndRegistration`
- **Main Flow:**
  1. `Visitor` reviews narrative and video explanations of AGI's mission and `mr-moqui` capabilities[cite: 1].
  2. `Visitor` queries an AI assistant regarding AGI programs, licensing, training, and adoption paths (with AI assistance noted as an implementation aid, not a human actor)[cite: 1].
  3. `Visitor` registers as a prospective `Client`, `SystemIntegrator`, `Trainer`, `HostingProvider`, or `Sponsor` and records their areas of interest and notification preferences[cite: 1].
- **Alternate Flows:**
  - If `Visitor` only requests updates without creating a full profile, `Visitor` records a contact address and topic preferences for announcements[cite: 1].

### Detailed Story 2: `SandboxEvaluationAndExport`
- **Main Flow:**
  1. `Client` requests a time-bounded `mr-moqui` evaluation sandbox and records initial business goals[cite: 1].
  2. `Client` (optionally assisted by a `BusinessAnalyst` or `SystemIntegrator`) models workflows and tests prototype screens and data in the sandbox[cite: 1].
  3. `Client` exports the completed component artifacts and configuration package before the evaluation window closes[cite: 1].
  4. `Client` deploys the exported package onto self-hosted infrastructure or provisions production hosting with a `HostingProvider`[cite: 1].
- **Alternate Flows:**
  - If `Client` requires additional evaluation time for an active pilot, `BoardSteward` or `HostingProvider` approves a documented extension.
- **Time-Flow (Scheduled):**
  - Daily, `HostingProvider` checks expired evaluation sandboxes and archives unclaimed environments after notifying the `Client`[cite: 1].

### Detailed Story 3: `ClientIntegratorMatchingAndDelivery`
- **Main Flow:**
  1. `Client` publishes a project brief specifying industry vertical, desired timeline, hosting preference (on-premise vs. partner cloud), and support needs[cite: 1].
  2. `SystemIntegrator` reviews open project briefs, inspects peer feedback profiles, and submits a solution and support proposal[cite: 1].
  3. `Client` selects a `SystemIntegrator` and records engagement milestones covering workflow analysis, customization, security hardening, and staff training[cite: 1].
  4. `BusinessAnalyst` and `SystemIntegrator` capture process stories, configure `mr-moqui` components, and train `ClientUser` staff[cite: 1].
  5. `Client` records post-launch feedback evaluating the `SystemIntegrator`'s responsiveness, domain fit, and delivery quality[cite: 1].
- **Alternate Flows:**
  - If multiple `Client` organizations in the same industry vertical share non-competitive requirements, `SystemIntegrator` coordinates a joint component initiative so participants split development costs while keeping proprietary data and workflows isolated.

### Detailed Story 4: `IntegratorCommunityAndAttestation`
- **Main Flow:**
  1. `SystemIntegrator` posts technical questions, architectural patterns, and troubleshooting findings in the developer-only forum[cite: 1].
  2. `SystemIntegrator` publishes a reusable ERP component or vertical template for community review.
  3. `CodeAttestor` executes multi-model security, privacy, and maintainability reviews and records an attestation report on the component release.
  4. `SystemIntegrator` reports commercial ecosystem revenue and remits agreed cooperative support contributions[cite: 1].
- **Alternate Flows:**
  - If `CodeAttestor` identifies a security or data-leakage defect, `CodeAttestor` flags the release as unattested and records remediation findings for the `SystemIntegrator`.

### Detailed Story 5: `TrainingAndSponsorPrograms`
- **Main Flow:**
  1. `Trainer` publishes introductory and advanced `mr-moqui` and HEMP training modules[cite: 1].
  2. `SystemIntegrator` or `ClientUser` completes training modules and earns practitioner credentials[cite: 1].
  3. `Sponsor` establishes a regional or vertical adoption grant subsidizing training or initial sandbox/onboarding costs for qualifying businesses[cite: 1].

---

## 4. Rules, Policies & Open Ideas
<!-- Maps to runtime/components/addon/agi/hemp/requirements.xml -->

- **Hard Rules & Constraints (Requirements):**
  1. **Free Sandbox Export Portability:** Every evaluation sandbox must allow the `Client` to export their component code, HEMP artifacts, and configuration data in standard, portable form with zero proprietary lock-in[cite: 1].
  2. **Developer-Only Forum Isolation:** Troubleshooting and architectural discussions designated as developer-only must remain restricted to verified `SystemIntegrator` / `CodeAttestor` participants so practitioners can discuss edge cases candidly[cite: 1].
  3. **Credible Attestation Over Absolute Guarantees:** Component attestations must record specific checks performed, tools/models used, and version hashes—never blanket claims of "100% vulnerability-free" software.
  4. **Hosting Partner Data-Privacy Commitments:** Partnered `HostingProvider` listings must bind the provider to explicit client data isolation and non-training/non-sharing guarantees for client business data and AI prompts[cite: 1].
  5. **Verified Feedback Integrity:** Public integrator feedback and ratings must tie back to verified `Client` engagements[cite: 1].
  6. **Mantle UDM & `mr-pass` Boundary Discipline:** Reuse Mantle UDM entities (`Party`, `PartyRole`, `PartyRelationship`, `Agreement`, `WorkEffort`) for core cooperative records and mount public portal capabilities (`Forum`, `Smithy`, `Shop`, `Blog`) via `mr-pass` without duplicating upstream entities.

- **Open Questions & Future Ideas (Ideas — `status="open"` until linked):**
  1. **Altruistic Sliding-Scale Thresholds:** Define exact annual revenue thresholds below which small businesses and developing-economy adopters pay zero platform/licensing fees, and the tiered contribution schedule above that ceiling.
  2. **Technical-College Certification Standard:** Partner with vocational/technical colleges to recognize AGI practitioner certifications as a credentialed trade pathway[cite: 1].
  3. **Automated Sandbox Provisioning & AI Assistant Integration:** Embed an interactive AI guide inside the portal and sandbox to answer visitor questions and walk `Client` users through initial HEMP story capture[cite: 1].
  4. **Local LLM Deployment Playbooks:** Publish standardized hardware/software blueprints for on-premise Ollama/local-inference setups for privacy-sensitive clients.

---

## 5. Key Records & External System Boundaries (Data Notes)
<!-- Maps to runtime/components/addon/agi/hemp/data-statement/*.xml -->

- **Core Information AGI Must Remember (Mantle UDM Reuse):**
  - **Organizations, Cells & People (`mantle.party.Party`, `PartyRole`, `PartyRelationship`):** Track `Client`, `SystemIntegrator`, `Trainer`, `HostingProvider`, `Sponsor`, regional/vertical cells, and role memberships.
  - **Agreements, Licensing Tiers & Partner Commitments (`mantle.party.agreement.Agreement`, `AgreementTerm`):** Record evaluation sandbox terms, hosting partner data-privacy commitments, integrator revenue-share/membership agreements, and sponsor grant terms.
  - **Engagements, Reviews & Attestations (`mantle.work.effort.WorkEffort`, `WorkEffortParty`):** Track client project briefs, sandbox instances, training cohorts, component attestation reviews, and verified post-engagement feedback.
- **External / Companion System Boundaries (`mr-pass`):**
  - **Forum (`/forum`):** Hosts public Moqui/AGI community categories alongside role-restricted developer-only categories.
  - **Smithy (`/code`):** Hosts shared AGI component repositories, merge requests, release tags, and CI/attestation pipelines.
  - **Shop / Blog (`/shop`, `/blog`):** Publishes AGI narrative/editorial content, training enrollments, and packaged vertical starter kits without duplicating Mantle UDM party/agreement records.