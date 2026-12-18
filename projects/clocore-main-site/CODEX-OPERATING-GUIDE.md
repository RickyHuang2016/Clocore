# Clocore Main Website — Codex Operating Guide

## 1. Mandatory Reading Order

Before any Clocore main-site task, Codex must read:
1. `PROJECT-CONSTITUTION.md`
2. The task-specific document (architecture, SEO/GEO, content SOP, commercial rules or evidence standard)
3. `../../docs/website-growth-and-codex-optimization-roadmap.md`
4. The relevant current Shopify theme/code and live page state.

Do not assume repository documentation is a substitute for auditing the current website.

## 2. Task Intake

For each task, identify:
- Business objective.
- Target page / theme component.
- Target buyer and intent.
- Current state and evidence.
- Proposed change.
- Risks to SEO, conversion, data or production.
- Acceptance criteria.

If a material fact is missing, ask one focused question. Otherwise proceed with clearly stated assumptions.

## 3. Safe Development Workflow

1. Inspect current theme, page, URL and integrations.
2. Record baseline screenshots and relevant code/config state.
3. Duplicate the Shopify theme or use an approved staging environment.
4. Implement the smallest maintainable change.
5. Test desktop and mobile.
6. Test all navigation, forms, notifications and CTAs affected.
7. Check metadata, canonical, redirects, structured data and indexability.
8. Provide preview URL, screenshots, changed-file summary and QA report.
9. Wait for explicit owner approval before publishing the live theme.

## 4. Do Not Do Without Explicit Approval

- Publish or edit the live theme.
- Delete or bulk-rewrite products, articles, pages or customer records.
- Change URL handles, redirects, canonical rules or indexability.
- Change checkout, payment, orders or customer-data flows.
- Replace contact addresses or legal entity information.
- Publish supplier/customer claims, certifications, case studies or commercial promises.
- Install paid apps or introduce recurring costs.
- Make irreversible DNS, domain, hosting or production configuration changes.

## 5. Engineering Principles

- Prefer native Shopify theme capabilities and existing components.
- Keep CSS variables and design tokens centralized.
- Use limited JavaScript and avoid unnecessary dependencies.
- Build reusable sections where they reduce maintenance.
- Preserve accessibility, semantic HTML, responsive behavior and performance.
- Do not add complex app infrastructure for a simple content/layout problem.
- Keep code readable and document non-obvious decisions.

## 6. Required Deliverables

Every completed task must report:
- Summary of changes.
- Files/pages/sections changed.
- Preview link.
- Before/after screenshots where visual.
- SEO and URL impact.
- Form/CTA test results where relevant.
- Mobile and desktop QA.
- Known limitations and unresolved items.
- Rollback steps.
- Whether live publication occurred (default: no).

## 7. Definition of Done

A task is complete only when:
- It satisfies the stated business objective.
- It follows the project constitution and evidence rules.
- No unrelated content or data was damaged.
- Relevant desktop/mobile checks pass.
- Affected links, forms and metadata work.
- The preview and QA evidence are provided.
- Live publication has not occurred without approval.
