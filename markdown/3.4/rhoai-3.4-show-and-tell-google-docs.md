# Dashboard Engineering: RHOAI 3.4 Show & Tell Highlights

The Crimson and Zaffre teams crushed it this sprint—delivering 11 major features that transform RHOAI 3.4 into a production-ready enterprise AI platform. From prompt version control to multi-tenant evaluations to subscription-based MaaS governance, we're shipping capabilities that directly address customer pain points and unlock new revenue models. These aren't incremental improvements—they're foundational shifts in how teams build, deploy, and manage AI at scale.

---

## Crimson: GenAI Studio Evolution

The Crimson team is rapidly maturing our GenAI capabilities, closing the gap between RHOAI and industry-leading platforms. We're officially moving beyond basic playground features into enterprise-grade prompt management, custom model integration, and rigorous evaluation frameworks. Check out the latest [Crimson Show & Tell](#) for demos.

### Top Wins

**Prompt Management with MLflow Version Control:** Data scientists can now save, search, and version prompts directly in the playground with full commit history. This isn't just "saving prompts"—it's enterprise-grade version control powered by MLflow. Teams can collaborate on prompt engineering with the same rigor as code development, complete with tags, rollback capabilities, and audit trails. The system intelligently preserves multi-part prompt structures (system, user, assistant) during edits, preventing accidental overwrites. Available next week behind a feature flag.

**Model-as-a-Service (MaaS) Subscription Integration:** We've officially connected MaaS models to our subscription and API key infrastructure. Users now select a subscription when using MaaS models in the playground, with priority-based ordering and automatic API key generation. This is the foundation for tiered access models—basic, premium, enterprise—enabling chargeback and usage governance at organizational scale.

**Custom Endpoint Integration with OpenAI Validation:** Teams can now connect external LLMs and custom deployments through a complete end-to-end flow. We validate OpenAI compatibility automatically with a test inference request, list endpoints alongside MaaS models, and support cross-namespace connectivity. The architecture stores API keys as secret references in config maps (not mounted to pods), setting us up for future user-scoped secrets. This gives customers the flexibility to use best-of-breed models while maintaining enterprise security standards.

**External Vector Store Support for RAG Workflows:** Platform engineers can now register external vector databases (like Pinecone, Weaviate, Milvus) via config maps. When users select a vector store in the playground, the system auto-selects the associated embedding model—no manual configuration required. This unlocks enterprise RAG applications without forcing customers to migrate their existing vector database investments.

**Multi-Tenant Evaluation Framework:** We've shipped a complete evaluation suite with multi-tenancy support. A single evaluation service in a central namespace now serves all project namespaces—eliminating CR proliferation and slashing infrastructure overhead. Users can select benchmark suites (with descriptions) directly from the UI, tie evaluations to MLflow experiments, and view real-time status tracking with detailed results and metrics. This provides the systematic model evaluation capabilities that enterprises need for AI governance and quality assurance.

**UX Refinements for Compare Mode:** The settings modal has been repositioned for better usability, and we've added side-panel rendering for compare chat mode with visual highlighting to show which configuration you're editing. Small details that dramatically improve the user experience.

---

## Zaffre: Deployment Infrastructure & MaaS Governance

The Zaffre team has delivered critical deployment infrastructure improvements and the administrative backbone for MaaS. From intelligent gateway discovery to comprehensive API key governance, we're making deployment faster, safer, and more observable. Check out the [Zaffre Show & Tell](#) for the full demo.

### Top Wins

**YAML Deployment Wizard with Manual Edit Mode:** Power users finally have an "escape hatch" for complex LLMD configurations. The new YAML viewer and manual edit mode lets advanced users switch from the form UI to direct YAML editing—a one-way transition that prevents accidental returns to the form. This addresses a highly requested capability for handling edge cases and custom configurations that the standard form can't accommodate. Currently feature-flagged for LLMD with plans to expand to all components.

**LLMD Gateway Discovery Across Namespaces:** We've eliminated manual gateway configuration with intelligent auto-discovery. The system queries the backend model serving API to list all available gateways—not just those in the current namespace. When no gateway is selected, it uses automatic configuration (a valid LLMD option). This reduces deployment complexity and catches configuration errors before they become production issues.

**Generative Model Deployment with Smart Hardware Matching (Tech Preview):** Shipping as a Technology Preview, this new deployment method uses LLM inference service configs instead of legacy serving runtimes. The system automatically selects compatible hardware profiles, deploys configurations in parallel, and handles cleanup (deleting the service removes the config automatically). This is the foundation for zero-config model deployment—optimizing resources without manual tuning.

**Unified Subscription & Authorization Management:** Platform admins now have a centralized page to view, sort, and filter all subscriptions with associated groups, models, and priority levels. During creation, users define mandatory token limits and optionally create matching authorization policies (sharing the subscription's name). The "Publish as MaaS" checkbox auto-creates the gateway and model reference in the deployed namespace. We're adding microcopy improvements and policy page links based on UX feedback.

**Comprehensive API Key Administration (Clean Slate for GA):** This is a complete reimagining of API key management. Users can view, filter, and revoke their own keys with admin-controlled expiration times. Admins get system-wide visibility with username filtering and bulk revocation capabilities. Critical detail: old service account tokens are NOT compatible—this is a fresh start for GA using database-backed storage. We're adding date-range filtering for revoked keys and defaulting the view to active keys only to prevent list bloat.

**MaaS Observability Dashboard (Available Next Week):** Real-time usage monitoring is coming to the Usage tab, allowing filtering by user, subscription, and model. Admins can track rate limiting (429 errors) and usage patterns through the MaaS Usage Admin dashboard in the ODH namespace. Feature-flagged as `observability dashboard`, with testing clusters ready next week.

---

## Looking Ahead: Release 3.5 Roadmap

The 3.5 release strategy focuses on three major pillars:

**Multimodal Support:** Full parity with the existing prompt lab, with a major focus on images and audio input/output in collaboration with VLM Omni and PatternFly teams. The Omni team may embed the playground in their product.

**Configuration Persistence:** Save and deploy agent configurations, enabling reusable workflow templates across teams.

**AI Asset Hub Expansion:** Add guardrails and prompts to the catalog, enable frontend vector store creation, and transition the Model Catalog Platform (MCP) from global to namespace-level.

Additional priorities include chat persistence (pending storage solution), model annotations from the AI hub team, source file viewing in chat, and enhanced chat metrics leveraging MLflow data.

---

## Next Steps

Testing cluster access will be available early next week for hands-on exploration of these features. Feature flags will be enabled for prompt management, MaaS observability, and other GA capabilities.

---

*Dashboard Platform Team | Show & Tell: March 27 - April 3, 2026*
