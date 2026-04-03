# RHOAI 3.4 Release Highlights: Show & Tell Roundup
**Period:** March 27 - April 3, 2026
**Teams:** Crimson & Zaffre
**Release:** RHOAI 3.4 General Availability

## Executive Summary

The Crimson and Zaffre engineering teams demonstrated exceptional innovation and collaboration in delivering RHOAI 3.4 GA features. This release represents a comprehensive advancement across the GenAI Studio platform, subscription management, and deployment infrastructure—positioning RHOAI as a leader in enterprise AI enablement.

---

## 🎯 Strategic Highlights

### GenAI Studio Evolution (Crimson)
- **Prompt Management:** Complete lifecycle with MLflow version control
- **MaaS Integration:** Subscription-based access with API key management
- **Custom Endpoints:** Seamless external model integration with validation
- **Vector Stores:** External database connectivity for RAG workflows
- **Evaluation Suite:** Multi-tenant benchmark testing with MLflow integration

### Deployment & Infrastructure Excellence (Zaffre)
- **YAML Deployment Wizard:** Manual edit mode for advanced configurations
- **Gateway Discovery:** Automatic detection across namespaces
- **Generative Model Deployment:** Simplified workflow with auto hardware matching
- **Subscriptions & Policies:** Unified authorization management
- **API Key Administration:** Role-based governance with enhanced oversight
- **MaaS Observability:** Usage monitoring and rate limit tracking

---

## 🚀 Feature Deep Dive

## Crimson Team Innovations

### 1. Prompt Management with MLflow Integration
**Presenter:** Danny Pierce | **Status:** Feature Flag (Available Next Week)

Transform how teams collaborate on AI prompts with enterprise-grade version control.

**Capabilities:**
- Save, version, search, and edit prompts in playground
- Automatic version history with tags and commit messages
- Smart editing preserves prompt structure (system, user, assistant separation)
- Pagination and prefix-based search for large libraries
- External MLflow integration for advanced management

**Business Value:**
- Accelerates prompt engineering cycles
- Enables team collaboration with audit trails
- Reduces experimentation time with version rollback
- Supports compliance through change tracking

---

### 2. Model as a Service (MaaS) Subscription System
**Presenters:** Avik Kundu, Tobias Klumpp

Enterprise-grade access control for AI model consumption.

**Features:**
- Mandatory subscription selection for MaaS models
- Priority-based subscription ordering
- API key generation tied to subscriptions
- Tiered access control (basic, premium, etc.)

**Business Value:**
- Enables chargeback and cost allocation models
- Supports multi-tier service offerings
- Provides usage governance and control
- Scales with organizational complexity

---

### 3. Custom Endpoint Integration
**Presenter:** Nick Gagan

Connect external and custom LLMs with enterprise security.

**Capabilities:**
- OpenAI compatibility validation
- Cross-namespace connectivity
- Runtime secret management via BFF
- Seamless playground integration
- Auto-configuration with vector stores

**Business Value:**
- Flexibility to use best-of-breed models
- Leverage existing AI investments
- Maintain security with user-scoped secrets
- Enable hybrid deployment architectures

---

### 4. External Vector Stores Support
**Presenter:** John Haran

Enterprise RAG (Retrieval-Augmented Generation) without data migration.

**Features:**
- Config map-driven integration
- Platform engineer controlled connections
- Auto-binding with embedding models
- Direct playground testing

**Business Value:**
- Preserve existing vector database investments
- Accelerate RAG application deployment
- Maintain data governance and locality
- Reduce infrastructure duplication

---

### 5. Multi-Tenant Evaluation Framework
**Presenter:** Emmanuel Ikeola

Systematic model evaluation with industry benchmarks.

**Major Advancement:**
- Single service serves all namespaces (multi-tenancy)
- Eliminates CR proliferation
- Benchmark suite UI selection
- MLflow experiment integration
- Real-time status tracking with detailed results

**Business Value:**
- Support AI governance and quality assurance
- Enable standardized model comparison
- Reduce infrastructure overhead
- Provide audit-ready evaluation records

---

## Zaffre Team Innovations

### 6. YAML Deployment Wizard with Manual Override
**Presenter:** Ashley McEntee | **Status:** Feature Flag (LLMD)

Power user capabilities for edge cases and custom configurations.

**Features:**
- View complete YAML for LLMD deployments
- Manual edit mode as "escape hatch"
- One-way transition prevents form return
- Planned expansion to all components

**Business Value:**
- Handles complex deployment scenarios
- Empowers advanced users
- Reduces support escalations
- Maintains flexibility without compromising UX

---

### 7. Intelligent Gateway Discovery
**Presenter:** Emily Samoylov

Automated infrastructure detection for faster deployment.

**Features:**
- Lists gateways across all namespaces
- Backend model serving API integration
- Automatic configuration option
- No manual gateway selection required

**Business Value:**
- Reduces deployment time and complexity
- Minimizes configuration errors
- Improves developer productivity
- Scales effortlessly with infrastructure growth

---

### 8. Generative Model Deployment (Technology Preview)
**Presenter:** Emily Samoylov

Next-generation deployment workflow with intelligent automation.

**Features:**
- LLM inference service config deployment
- Automatic hardware profile matching
- Parallel configuration deployment
- Automatic cleanup on service deletion

**Business Value:**
- Optimizes resource utilization
- Reduces deployment errors
- Accelerates time-to-value
- Simplifies operational overhead

---

### 9. Unified Subscription & Authorization Management
**Presenter:** Griffin Sullivan

Centralized control for access policies and resource allocation.

**Features:**
- View, sort, filter all subscriptions
- Mandatory token limits with optional policies
- "Publish as MaaS" workflow integration
- Associated groups, models, and priority display

**Planned UX Enhancements:**
- Enhanced rate limit visibility
- Policy page linking after creation
- Group-focused permissions

**Business Value:**
- Simplifies access governance
- Enables resource quota management
- Supports organizational hierarchies
- Provides clear audit trails

---

### 10. Comprehensive API Key Administration
**Presenter:** Katelynn Perry

Robust API key lifecycle with role-based controls.

**User Capabilities:**
- View, filter, revoke personal keys
- Self-service with admin-controlled expiration

**Admin Capabilities:**
- View all users' keys system-wide
- Filter by username
- Bulk or individual key revocation

**Important Note:**
- Clean slate for GA: old service account tokens incompatible
- Fresh start ensures security and modern architecture

**Future Enhancements:**
- Date-range filtering for revoked keys
- Default view shows only active keys
- Customer cleanup job documentation

**Business Value:**
- Enhances security posture
- Reduces administrative burden
- Provides comprehensive oversight
- Supports compliance requirements

---

### 11. MaaS Observability Dashboard
**Presenter:** Griffin Sullivan | **Status:** Feature Flag (Available Next Week)

Real-time usage monitoring for proactive resource management.

**Features:**
- Filter by user, subscription, model
- Rate limiting visibility (429 errors)
- MaaS Usage Admin dashboard integration
- Usage pattern analytics

**Business Value:**
- Enables capacity planning
- Identifies optimization opportunities
- Supports cost allocation
- Provides operational insights

---

## 🎓 Technical Architecture Excellence

### Multi-Tenancy Advancements
- Evaluation service: central namespace serving all tenants
- Reduced infrastructure footprint
- Scalable service model

### Security & Secrets Management
- Runtime secret fetching (custom endpoints)
- Config map-based secret references
- User-scoped secret architecture (future)
- Clean slate API key system for GA

### Integration & Interoperability
- MLflow deeply integrated (prompts, experiments, evaluations)
- OpenAI compatibility validation
- Cross-namespace service connectivity
- Gateway auto-discovery via backend API

### Data Persistence & Versioning
- Prompt version control with MLflow
- Configuration persistence roadmap (3.5)
- Database-backed API keys
- Chat history planning (3.5)

---

## 📊 Business Impact Across Personas

### For Data Scientists & AI Engineers
✅ Streamlined prompt development and experimentation
✅ Flexible model deployment (MaaS, custom, external)
✅ Rigorous evaluation with industry benchmarks
✅ RAG workflow support with external vector stores
✅ Faster deployment with gateway auto-discovery

### For Platform Engineers & Administrators
✅ Multi-tenancy reduces infrastructure overhead
✅ Comprehensive API key and subscription governance
✅ Config map patterns for external integrations
✅ Observability for proactive management
✅ Runtime secret management for enhanced security

### For Enterprise Leadership
✅ Subscription models enable chargeback and tiering
✅ Evaluation framework supports AI governance
✅ Security enhancements (clean slate API keys)
✅ MaaS positioned as flagship product
✅ Cost optimization through usage monitoring

---

## 🔮 Looking Ahead: 3.5 Strategic Roadmap

### Priority 1: Multimodal Support (Crimson)
- Parity with existing prompt lab
- Image and audio input/output
- Collaboration with VLM Omni and PatternFly teams
- Embedded playground for Omni product

### Priority 2: Configuration Persistence (Crimson)
- Save and deploy agent configurations
- Reusable workflow templates
- Settings preservation

### Priority 3: AI Asset Hub Expansion (Crimson)
- Guardrails integration
- Prompt catalog
- Frontend vector store creation
- Enhanced asset discovery

### Priority 4: Multi-Tenancy Evolution (Crimson)
- Vector store collection multi-tenancy
- MCP namespace-level transition
- Registry integration

### Additional 3.5 Objectives:
- Chat persistence with history
- Model annotations from AI hub
- Source file viewing in chat
- Chat metrics and observability
- Continuous MaaS improvements

---

## 🏆 Team Collaboration Recognition

Both teams demonstrated exceptional cross-functional collaboration under pressure:
- **UX Teams:** Consistent design language and user experience
- **PM Teams:** Clear prioritization and stakeholder alignment
- **VLM & Omni Teams:** Deep technical integration
- **Evals Team:** Benchmark framework collaboration
- **PatternFly Team:** Component library coordination
- **AI Hub Team:** Asset annotation and catalog work

---

## 📅 Next Steps

### Immediate (Next 2 Weeks)
- Testing cluster availability (early next week)
- Feature flag enablement for GA features
- Technical debt reduction focus
- Stakeholder feedback integration
- Quality assurance sprint

### Near-Term (3.5 Planning)
- Multimodal support design and implementation
- Configuration persistence architecture
- Multi-tenancy expansion planning
- MaaS engineering flow documentation

---

## 🎬 Key Takeaways

**RHOAI 3.4 GA represents a milestone in enterprise AI platform maturity:**

1. **Comprehensive GenAI Capabilities:** From prompt management to evaluation, the platform supports the full AI development lifecycle

2. **Enterprise-Grade Governance:** Subscription management, API key controls, and observability enable organizational-scale deployments

3. **Deployment Flexibility:** Support for MaaS, custom endpoints, and external integrations provides architectural choice

4. **Multi-Tenancy Foundation:** Efficient resource sharing while maintaining isolation and security

5. **Continuous Innovation:** 3.5 roadmap signals continued investment in cutting-edge capabilities (multimodal, persistence, expanded asset hub)

**MaaS as Flagship:** Both teams reinforced MaaS as the central, flagship product—demonstrating organizational commitment to this strategic offering.

---

**Release:** RHOAI 3.4 General Availability
**Testing Access:** Early next week
**Documentation:** Feature flag guides and migration docs forthcoming
**Support:** Contact your team leads or #help-rh-code-assist

---

*Prepared by: RHOAI Dashboard Platform Team*
*Show & Tell Series: March 27 - April 3, 2026*
