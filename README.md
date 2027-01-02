# AI-Only Company Blueprint

A design for a reusable system that lets a human supply a niche and a product or service idea, while AI agents handle everything else: setup, building, marketing, support, and operations, all inside hard guardrails.

The core idea is a "company factory." Most of what an AI-only business needs (org structure, autonomy rules, independent QA, spend controls, compliance baselines, release gates, and memory rules) is the same for nearly every business. That part is built once and reused. Only a small business seed is specific to each launch, and the human supplies just a 5-item intake (the Human Seed). Agents draft the rest for the owner to approve.

## Read the blueprint

**[BLUEPRINT.md](BLUEPRINT.md)** is the full document.

## Contents

- **Executive Summary: What's Reusable vs. Business-Specific**: the three layers (99% boilerplate, parameterized templates, hyper-specific business seed) and the core architectural rules, including the 4-tier file classes.
- **Part 1: Context & Operating Manual**: the 10 context buckets every AI-only company must define:
  1. Identity & Strategy
  2. Governance, Org Chart & Decision Rights (reversibility tiers, earned autonomy, role charters, cross-model challenger auditor, execution hardening rules)
  3. Financial & Risk Guardrails
  4. Legal, Compliance & Trust (including the mechanical Proof Vault)
  5. Brand, Voice & Customer Communication
  6. Product, Engineering & Delivery
  7. Go-To-Market & Growth
  8. Operating Cadence, Metrics & Institutional Memory
  9. Security, Trust Boundaries & AI Safety
  10. Customer Lifecycle, Retention & Reputation
- **The Human Seed**: the minimal 5-minute founder intake, and what agents draft from it.
- **Context Architecture & Bloat Management Across Roles**: Layer 0 (Always-On Constitution), Layer 1 (role-scoped context matrix), and Layer 2 (institutional memory and retrieval discipline).
- **Part 2: Tooling & Infrastructure**: requirements captured so far.
- **Implementation Method: Standing Up Parts 1 & 2**: how to define every Part 1 item for a company, then map Part 2 tools and agents to those items, before execution starts.
- **Appendix**: initial landscape and hard-wall notes.
- **Appendix B**: reference builds and verified research on validation token usage and cross-model challengers.

## Status

| Part | Status |
| :--- | :--- |
| Part 1: Context & Operating Manual | Complete and hardened (reference builds reviewed Dec 19, 2026; execution hardening, policy engine, and runtime bounds added Dec 20, 2026) |
| Part 2: Tooling & Infrastructure | Requirements captured; design is next up |

Part 2 will include a guided onboarding wizard that completes the hyper-specific and parameterized items as fast as possible, with smart suggestions based on answers already given.
