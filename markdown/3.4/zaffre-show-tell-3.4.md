# Zaffre Team Show & Tell - Release 3.4
**Date:** April 3, 2026
**Team:** Zaffre
**Presenters:** Ashley McEntee, Emily Samoylov, Griffin Sullivan, Katelynn Perry

## Overview
The Zaffre team showcased major enhancements to the RHOAI 3.4 release, focusing on improved deployment workflows, gateway discovery, subscription management, and API key administration. These features enhance both developer productivity and administrative control.

---

## Key Features Demonstrated

### 1. YAML Deployment Wizard with Manual Edit Mode
**Presenter:** Ashley McEntee

The new YAML viewer and manual edit mode provide an "escape hatch" for advanced users working with Large Language Model Deployments (LLMD).

**What's New:**
- View complete YAML configuration for LLMD deployments
- Switch to manual edit mode for custom configurations
- One-way transition: manual mode prevents return to form view
- Currently feature-flagged for LLMD, with plans to extend to all components

**Value:** Empowers users to handle edge cases and custom configurations that the standard form cannot accommodate, addressing a highly requested capability from project managers.

---

### 2. LLMD Gateway Discovery
**Presenter:** Emily Samoylov

Gateway Discovery simplifies the deployment process by automatically detecting available gateways across namespaces.

**What's New:**
- Lists all available gateways when LLMD is selected
- Backend model serving API retrieves gateways beyond current namespace
- Automatic configuration option when no gateway is selected
- Potential UX enhancement to add explicit "no gateway" default option

**Value:** Reduces configuration complexity and enables faster model deployment by automatically discovering infrastructure resources.

---

### 3. Generative Model Deployment (Technology Preview)
**Presenter:** Emily Samoylov

New deployment method for generative models using LLM inference service configs as an alternative to legacy processes.

**What's New:**
- Deploy using LLM inference service config instead of legacy method
- Automatic hardware profile selection for compatibility
- Parallel deployment of configurations
- Automatic cleanup: deleting the service also removes the configuration
- Shipping as Technology Preview (feature-flagged)

**Value:** Streamlines deployment workflow and ensures optimal hardware matching for model performance.

---

### 4. Subscriptions Page with Authorization Policies
**Presenter:** Griffin Sullivan

Comprehensive subscription management with integrated authorization policy creation.

**What's New:**
- View, sort, and filter all subscriptions
- Display associated groups, models, and priority levels
- Mandatory token limit definition during creation
- Optional authorization policy creation (shares subscription name)
- "Publish as MaaS" checkbox creates MaaS gateway and model reference

**UX Improvements Planned:**
- Enhanced visibility for mandatory rate limit requirements
- Microcopy/alerts to guide users to dedicated policies page (coming next week)
- Group-focused permissions to avoid namespace scope confusion

**Value:** Centralizes subscription management and simplifies access control through integrated policy creation.

---

### 5. API Keys Management for Users and Admins
**Presenter:** Katelynn Perry

New dedicated screen for API key lifecycle management with role-based capabilities.

**User Features:**
- View, filter, and revoke personal API keys
- Maximum key expiration controlled by admin settings
- Clean slate: old service account tokens not compatible (fresh start for GA)

**Admin Features:**
- View all users' keys across the system
- Filter by username
- Revoke specific keys or all keys for individual users
- Enhanced oversight and security controls

**Important Note:** Previous service account tokens from Technology Preview will NOT be compatible—this is a complete fresh start for General Availability.

**Cleanup Consideration:** Revoked keys accumulate indefinitely; planned improvements include:
- API filter for date-ranged revoked keys
- Default view showing only active keys
- Customer documentation for cleanup jobs on non-ephemeral keys

**Value:** Provides robust API key governance while maintaining user self-service capabilities.

---

### 6. MaaS Observability Dashboard (Coming in 3.4)
**Presenter:** Griffin Sullivan

New usage monitoring dashboard for MaaS under the 'Usage' tab.

**What's New:**
- Filter by user, subscription, and model
- View usage data including rate limiting (429 errors)
- Controlled by MaaS Usage Admin dashboard in open data hub namespace
- Feature-flagged as `observability dashboard`
- Available for testing clusters next week

**Value:** Enables administrators to monitor usage patterns, identify rate limiting issues, and optimize resource allocation.

---

## Next Steps and Action Items

**UX & Design Improvements:**
- Gateway selection UX enhancement (default or "no gateway" option)
- Rate limit microcopy improvements for subscription creation
- Policy page link after subscription creation
- API key status badges updated to outlined variants

**Documentation & Testing:**
- Cleanup documentation for revoked API keys
- Bug report if active keys don't default on page load
- Test cluster setup for sign-off testing

**Marketing Materials:**
- 30-60 second highlight videos for leadership (YAML viewer, Subscriptions, API keys)

---

## Business Impact Summary

**For Development Teams:**
- Faster model deployment with gateway discovery
- Flexibility for custom configurations via YAML manual mode
- Self-service API key management reduces admin overhead

**For Platform Administrators:**
- Centralized subscription and authorization management
- Enhanced security with comprehensive API key oversight
- Usage observability enables proactive resource management

**For Enterprise Adoption:**
- Technology Preview features demonstrate forward-thinking innovation
- Clean slate for GA transition ensures security and stability
- Group-based permissions align with enterprise governance models

---

## Technical Highlights

- **Backend Integration:** LLMD gateway discovery leverages model serving API for cross-namespace visibility
- **Configuration Management:** Automatic hardware profile matching in generative model deployment
- **Data Architecture:** New API key storage in database (breaking change from service account tokens)
- **Feature Flags:** Controlled rollout via `deployment wizard` and `observability dashboard` flags
- **Namespace Scoping:** Careful permission handling prioritizes groups over individual users

---

**Release:** RHOAI 3.4
**Status:** Features shipping with various maturity levels (GA and Technology Preview)
**Next Show & Tell:** TBD
