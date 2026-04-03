# Crimson Team Show & Tell - Release 3.4 GA
**Date:** March 27, 2026
**Team:** Crimson
**Presenters:** Danny Pierce, Avik Kundu, Tobias Klumpp, Nick Gagan, John Haran, Emmanuel Ikeola, Peter Double

## Overview
The Crimson team demonstrated comprehensive 3.4 General Availability features focused on GenAI Studio capabilities, including prompt management, Model as a Service enhancements, custom endpoints, vector stores, and evaluation tools. These features represent significant progress in multi-tenancy support and enterprise AI workflows.

---

## Key Features Demonstrated

### 1. Prompt Management (Feature Flag - Available Next Week)
**Presenter:** Danny Pierce

Complete prompt lifecycle management integrated with MLflow for versioning and collaboration.

**Core Capabilities:**
- Save, version, search, and edit prompts directly in the playground
- Unsaved changes trigger confirmation pop-ups
- Version history with tags and commit messages
- Pagination support for large prompt libraries
- Search by prompt name prefix

**Workflow:**
1. Input and save prompts from the playground
2. Modal pre-fills timestamp and content
3. Add commit message before saving to MLflow
4. Load saved prompts and view older versions
5. Edit creates new version while preserving structure

**Smart Editing:**
- Updates to multi-part prompts (system, user, assistant) only modify system prompt
- Preserves user and assistant level prompts automatically

**Name Validation:**
- Prevents duplicate prompt names
- Displays inline error for conflicts
- Indicates unsaved state with save/revert options

**External Management:**
- Integrated MLflow page for advanced operations
- Add tags, delete versions, manage entire prompt collections

**Known Issues (Being Addressed):**
- Page reload causes default prompt loading
- Pagination count accuracy
- Chat comparison functionality

**Value:** Enables teams to build, share, and iterate on prompts collaboratively with full version control and audit trails.

---

### 2. Model as a Service (MaaS) Subscription Updates
**Presenters:** Avik Kundu, Tobias Klumpp

Enhanced MaaS model integration with subscription-based access control.

**What's New:**
- Mandatory subscription selection when using MaaS models in playground
- Subscriptions tied to API keys for inference
- Priority-based subscription ordering from MaaS subscription CR
- API key generation integrated into AI asset endpoints menu

**User Flow:**
1. Select MaaS model in playground
2. Choose subscription (basic, premium, etc.)
3. System retrieves API key based on selection
4. API key passed to VLM for inference

**Value:** Provides granular usage control and enables tiered access models for enterprise deployments.

---

### 3. Custom Endpoint Creation and Validation
**Presenter:** Nick Gagan

Complete workflow for connecting external and custom model endpoints (formerly "external models").

**Requirements:**
- Feature flag: `AI asset custom endpoints`
- Additional flags control external provider access
- Define accepted internal cluster domains

**Creation Process:**
- Specify unique model ID
- Add display name and URL
- Optional authentication token
- Verification step tests OpenAI compatibility and active status

**Validation:**
- Small chat completions request validates endpoint
- Confirms active status and compatibility
- Listed alongside deployed MaaS models with status indicator

**Playground Integration:**
- "Add to playground" feature pre-selects embedding type and dimension
- Multi-step process when vector store features enabled
- Auto-selection of associated embedding model with vector store

**Runtime Secret Handling:**
- API key NOT mounted to LlamaStack pod
- Secret reference stored in config map
- BFF fetches secret at runtime for inference requests
- Architecture supports future user-scoped secrets

**Inter-Namespace Connectivity:**
- Connect to LLM inference service in different namespace
- Token optional when RBAC sidecar not running

**Value:** Enables seamless integration of external LLMs and custom deployments with enterprise security controls.

---

### 4. UX Updates: Settings and Compare Mode
**Improvements:**
- Settings icon moved next to "new chat" button
- Side-panel rendering in compare chat mode
- Chat picker for viewing/editing configurations in compare mode
- Visual highlighting indicates active chat

**Value:** Streamlines user experience and improves clarity when comparing multiple chat configurations.

---

### 5. External Vector Stores Integration
**Presenter:** John Haran

Connect external vector databases for RAG (Retrieval-Augmented Generation) workflows.

**Current Implementation:**
- Enabled by development flag
- Config map as source of truth (uploaded by platform engineer)
- Specifies connection details and custom GenAI fields for secrets

**Playground Integration:**
- Try registered vector store directly in playground
- Selecting vector store auto-selects associated embedding model
- Seamless configuration when embedding model registered as AI asset endpoint

**Value:** Enables enterprise RAG applications with existing vector database investments without data migration.

---

### 6. Evaluation (Evals) Feature - Multi-Tenancy Support
**Presenter:** Emmanuel Ikeola

Comprehensive model evaluation capabilities with benchmark suite support.

**Major Updates:**
- Multi-tenancy support: single service in central namespace serves all namespaces
- Eliminates need for multiple CRs
- Benchmark suites selectable from UI with descriptions
- MLflow experiment integration

**Evaluation Workflow:**
1. Create evaluation tied to MLflow experiment
2. Select from experiment drop-down (populated from upstream MLflow)
3. Add optional description and API key
4. Choose inference endpoint
5. Select benchmark collection

**Status Tracking:**
- Real-time status: pending, in progress, completed
- Results integration from Evals client API and MLflow
- Score displayed as percentage with detailed metrics

**Results Dashboard:**
- Evaluation scores and metrics
- Access to model metrics via MLflow integration
- Trace viewing for debugging

**Known Improvements Needed:**
- Error handling to provide failure feedback
- Resource constraints preventing full benchmark testing
- General error feedback consistency across GenAI Studio

**Value:** Enables systematic model evaluation with industry-standard benchmarks, supporting enterprise AI governance and quality assurance.

---

## Future Strategy: Release 3.5 Roadmap
**Presenter:** Peter Double

### Priority 1: Multimodal Support
- **Goal:** Parity with existing prompt lab
- **Focus:** Images and audio input/output
- **Collaboration:** VLM Omni and PatternFly teams
- **Integration:** Omni team may embed playground in their product

### Priority 2: Configuration Persistence
- Save configurations (agents, settings)
- Deploy saved configurations
- Enable reusable workflow templates

### Priority 3: AI Asset Hub Expansion
- Add guardrails to hub
- Include prompts in catalog
- Frontend creation and registration of vector stores
- Move guardrails feature to 3.5

### Priority 4: Multi-Tenancy Evolution
- Explore multi-tenancy for AI asset vector store collections
- Transition Model Catalog Platform (MCP) from global to namespace-level
- Leverage registry in 3.5

### Additional Objectives:
- **Chat Persistence:** Chat history (pending storage solution determination)
- **Model Annotations:** Utilize AI hub team annotations in BFF and frontend
- **Source File Viewing:** Display referenced files in chat
- **Chat Metrics & Observability:** Leverage MLflow data for insights
- **MaaS Enhancements:** Continuous improvement focus as flagship product

---

## Technical Architecture Highlights

**Prompt Management:**
- MLflow backend integration for version control
- Prefix-based search with pagination
- Partial update logic for multi-part prompts

**MaaS Integration:**
- Subscription CR priority ordering
- API key retrieval tied to subscription selection
- VLM inference integration

**Custom Endpoints:**
- Runtime secret fetching via BFF
- Config map-based secret references
- OpenAI compatibility validation
- Cross-namespace service connectivity

**Evals Multi-Tenancy:**
- Central service namespace model
- Eliminates CR proliferation
- MLflow experiment binding
- Benchmark suite UI integration

**Vector Stores:**
- Platform engineer config map pattern
- Auto-binding with embedding models
- GenAI field customization for secrets

---

## Business Impact Summary

**For Data Scientists & AI Engineers:**
- Streamlined prompt development with version control
- Flexible model deployment options (MaaS, custom, external)
- Rigorous evaluation capabilities with industry benchmarks
- RAG workflow support with external vector stores

**For Platform Engineers:**
- Multi-tenancy reduces infrastructure overhead
- Config map-driven vector store integration
- Runtime secret management for enhanced security
- Cross-namespace connectivity for flexible architectures

**For Enterprise Leadership:**
- Subscription-based usage control enables chargeback models
- Comprehensive evaluation supports AI governance
- Multimodal roadmap aligns with industry trends
- MaaS positioning as flagship product drives competitive advantage

---

## Action Items for GA Release

**Critical Fixes:**
- Prompt pagination item count accuracy
- Chat comparison functionality
- Verification error surfacing in UI
- Evaluation error handling improvements

**Content & Documentation:**
- Endpoint provider view content tweaks
- MaaS engineering flow documentation for 3.5
- Model annotations RF rework for BFF/frontend focus

---

## Collaboration Highlights

The 3.4 GA release represents exceptional cross-team collaboration under pressure:
- UX and PM teams
- VLM Omni and PatternFly teams
- Evals engineering team
- AI Hub team
- Multiple stakeholder groups

**Next Focus Areas:**
- Technical debt reduction
- Quality assurance
- Stakeholder feedback integration
- Testing cluster availability (early next week)

---

**Release:** RHOAI 3.4 GA
**Testing Cluster URL:** Available early next week
**Next Show & Tell:** TBD
**3.5 Release Focus:** Multimodal support, configuration persistence, multi-tenancy expansion
