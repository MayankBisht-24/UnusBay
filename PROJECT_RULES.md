# UnusBay Engineering Handbook

**Status:** Normative  
**Applies to:** All source code, content, infrastructure, automation, documentation, and AI-assisted work in this repository  
**Last reviewed:** 2026-07-03

## Purpose and authority

This document is the engineering constitution for UnusBay. It defines the minimum standard for work that is safe to merge and operate in production. Its goals are consistent user experience, maintainable delivery of 100+ tools, strong privacy, and predictable engineering decisions.

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are normative. A MUST requirement may be bypassed only through the exception process below. When this document conflicts with a tool-specific convention, this document wins. Legal, regulatory, platform-security, and repository-level system instructions take precedence.

### Exception process

An exception requires a documented architecture decision record (ADR) or pull-request decision that states:

- the rule being waived and why;
- alternatives considered;
- security, accessibility, performance, and maintenance effects;
- the owner and expiration or review date; and
- the rollback or migration plan.

Temporary exceptions MUST have an issue and deadline. “Faster” is not sufficient justification by itself.

## 1. Coding standards

- Code MUST optimize for correctness, readability, and deletion—not cleverness.
- Keep functions focused, deterministic where practical, and small enough to understand without hidden context.
- Business logic MUST be separated from rendering, transport, storage, and framework lifecycle code.
- Prefer platform APIs and existing project utilities over new dependencies. Every dependency MUST have a clear owner, maintenance history, acceptable license, and measurable value.
- Do not duplicate domain logic. Extract a shared abstraction only after its contract is understood; avoid speculative generic frameworks.
- Validate data at every trust boundary. Internal types do not make runtime input trustworthy.
- Comments MUST explain intent, constraints, or non-obvious tradeoffs. They MUST NOT narrate syntax or preserve dead code.
- Dead code, commented-out code, debug output, unused exports, and unresolved warnings MUST NOT be merged.
- User-facing behavior MUST have tests proportional to its risk. Bug fixes MUST add a regression test when technically feasible.
- Source files MUST use UTF-8, LF line endings, and a final newline. Formatting MUST be automated.

## 2. Folder structure rules

The project uses a static-first, modular Astro monolith. Top-level source responsibilities are:

```text
src/
  components/   Shared Astro and framework UI components
  content/      Schema-validated editorial content
  layouts/      Page and tool document shells
  lib/          Framework-independent shared services and utilities
  pages/        Astro routes and endpoint entry points only
  styles/       Global styles, design tokens, and narrowly scoped layers
  tools/        Tool registry, contracts, implementations, and tool tests
public/         Immutable public assets that need no build processing
tests/          Cross-feature integration and end-to-end tests
docs/           ADRs, runbooks, and engineering documentation
```

- `src/pages` MUST remain thin. Routes compose layouts and feature modules; they MUST NOT contain substantial business logic.
- Each tool MUST live under `src/tools/<tool-slug>/` and own its implementation, interactive UI, local types, and tests.
- Tool discovery, category pages, related links, and route generation MUST derive from one typed registry. Parallel hard-coded tool lists are prohibited.
- Shared code MUST move to `components` or `lib` only when at least two real consumers need the same stable contract.
- Editorial content belongs in content collections; executable behavior MUST NOT be stored as content.
- Browser-only, server-only, and shared modules MUST have explicit boundaries. Server secrets or privileged modules MUST never be importable from client code.
- Avoid barrel files that obscure dependency direction, create cycles, or increase client bundles.
- New top-level folders require an ADR or maintainer approval.

## 3. Component rules

- Astro components are the default for static rendering. A framework component is permitted only when client-side state or a framework ecosystem provides clear value.
- Client hydration MUST be explicit and use the least eager suitable `client:*` directive. Hydrating an entire page or layout is prohibited.
- Components MUST have one primary responsibility and a typed public interface.
- Shared UI primitives MUST be semantic, accessible, style-token-driven, and independent of tool-specific business logic.
- Tool components MUST use the common tool shell for headings, input, validation, output, actions, help, and related content.
- Do not expose arbitrary styling escape hatches when a defined variant is sufficient.
- Components MUST NOT fetch the same data independently when a parent or server route can provide it once.
- State MUST be local by default. Global state requires demonstrated cross-tree or cross-route need.
- Slots and composition are preferred over large boolean prop matrices.
- Interactive components MUST define loading, empty, success, error, and disabled states where applicable.

## 4. Naming conventions

- Routes, folders, public assets, content slugs, and tool identifiers: `kebab-case`.
- Astro and framework component files: `PascalCase`.
- TypeScript utility/module files: `kebab-case.ts`; tests mirror the subject name with `.test.ts` or `.spec.ts`.
- Variables and functions: `camelCase`. Classes, types, interfaces, and enums: `PascalCase`. True constants: `UPPER_SNAKE_CASE`.
- Boolean names MUST read as predicates: `isReady`, `hasOutput`, `canDownload`, `shouldRetry`.
- Event handlers use `handle<Event>` internally and `on<Event>` for callback props.
- Names MUST describe domain meaning. Avoid vague names such as `data`, `item`, `helper`, `manager`, and `utils` when a specific name exists.
- Abbreviations are permitted only when broadly understood in the domain. Use one spelling consistently.
- URLs are permanent product interfaces. Changing a published slug requires redirects, canonical review, and analytics validation.

## 5. Accessibility standards (WCAG)

- All public experiences MUST conform to WCAG 2.2 Level AA. Where Level AAA is practical, it SHOULD be adopted.
- Use semantic HTML before ARIA. ARIA MUST NOT replace a correct native element.
- Every function MUST be usable with keyboard alone, with visible focus and logical focus order. No keyboard trap is permitted.
- Text and meaningful graphics MUST meet required contrast ratios. Information MUST NOT rely on color alone.
- Form controls MUST have persistent accessible names, instructions, error association, and programmatic state. Placeholder text is not a label.
- Validation errors MUST identify the field, explain correction, preserve user input, and be announced appropriately to assistive technology.
- Images require appropriate alternative text; decorative images MUST use empty alternatives. Uploaded-image previews require a meaningful accessible name.
- Headings MUST form a logical hierarchy. Every page MUST have one clear primary heading.
- Dynamic status updates MUST be announced without unexpectedly moving focus. Focus MUST be deliberately managed after dialogs and major state transitions.
- Touch targets MUST meet WCAG 2.2 sizing requirements, with larger targets preferred for primary actions.
- Animation MUST respect `prefers-reduced-motion`; flashing and unnecessary vestibular motion are prohibited.
- Zoom to 200%, text spacing overrides, reflow at 320 CSS pixels, high contrast, and screen-reader use MUST not block core tasks.
- Automated accessibility checks are required in CI, but critical flows MUST also receive keyboard and manual assistive-technology review.

Reference: [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/).

## 6. SEO standards

- Every indexable page MUST have a unique, accurate title, meta description, canonical URL, primary heading, and meaningful body content.
- A shared SEO component MUST own metadata generation, Open Graph, social cards, canonical tags, robots directives, and applicable structured data.
- Tool pages MUST contain useful explanatory content, instructions, limitations, and examples. Thin programmatic pages MUST NOT be indexed.
- Structured data MUST reflect visible page content and use eligible schema types. Misleading review, FAQ, or software markup is prohibited.
- The site MUST publish valid `sitemap.xml` and `robots.txt`. Noncanonical, private, temporary, or low-value routes MUST be excluded intentionally.
- Redirects MUST be server-side and permanent where appropriate. Broken internal links and redirect chains MUST fail quality checks.
- URLs MUST be lowercase, human-readable, stable, and free of implementation details.
- Pagination, localization, and faceted navigation require an explicit canonical/indexation design before launch.
- Important content MUST be available in server-rendered HTML; core meaning MUST NOT depend on client execution.
- SEO changes MUST prioritize user value and comply with search-engine policies. Keyword stuffing, cloaking, doorway pages, and mass low-value generation are prohibited.

## 7. Performance standards

- The default architecture is static output with zero client JavaScript unless interaction requires it.
- At the 75th percentile of real-user traffic, pages SHOULD meet Core Web Vitals targets: LCP ≤ 2.5 s, INP ≤ 200 ms, and CLS ≤ 0.1.
- A standard content page SHOULD ship no client JavaScript. A tool page MUST define and justify its JavaScript, WASM, worker, font, and image budgets during review.
- Route-level client JavaScript SHOULD remain under 100 KiB compressed unless an approved tool-specific budget explains why it cannot.
- Heavy processors MUST be lazy-loaded after intent and SHOULD run in a Web Worker when they could block interaction.
- Images MUST have explicit dimensions, appropriate formats, responsive sources, and lazy loading below the fold. The primary visual MUST NOT be unintentionally lazy-loaded.
- Fonts MUST be minimized, subset when practical, locally hosted when licensing permits, and loaded without blocking content.
- Prevent avoidable network waterfalls. Cache immutable assets with content hashes and long lifetimes.
- Performance MUST be measured on representative mobile hardware and constrained networks, not inferred from desktop development.
- Material regressions in bundle size or Core Web Vitals require explicit approval and a remediation plan.

## 8. Security rules

- Treat all user input, URLs, headers, cookies, files, external API responses, and persisted content as untrusted.
- Validate and normalize input on the server whenever server processing exists. Client validation is only a usability layer.
- Output MUST be escaped for its destination context. Raw HTML injection is prohibited unless sanitized with a reviewed, maintained sanitizer.
- Secrets MUST remain in environment or managed secret storage, never source, logs, client bundles, fixtures, or screenshots.
- Apply least privilege to credentials, services, filesystem access, CORS, and deployment roles. Production credentials MUST be isolated and rotatable.
- State-changing server actions MUST use appropriate authentication, authorization, origin/CSRF protection, and replay controls.
- Security headers MUST be configured at deployment, including a restrictive Content Security Policy, MIME sniffing protection, referrer policy, frame restrictions, and appropriate permissions policy.
- Cookies containing sensitive state MUST use `Secure`, `HttpOnly`, and an appropriate `SameSite` policy.
- Rate limits, request-size limits, timeouts, and resource quotas MUST protect public endpoints and expensive operations.
- Dependencies MUST be pinned through the lockfile, reviewed, and routinely scanned. Critical exploitable findings block release.
- Sensitive values and user content MUST NOT appear in analytics, telemetry, exception messages, or routine logs.
- Authentication, billing, cryptography, and authorization MUST use mature maintained systems; custom security protocols are prohibited.
- Suspected vulnerabilities MUST be reported privately, triaged promptly, and handled under an incident process.

Reference: [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/).

## 9. Git commit convention

- Commits MUST follow Conventional Commits: `<type>(optional-scope): <imperative summary>`.
- Allowed primary types are `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `style`, and `revert`.
- Breaking changes MUST use `!` and/or a `BREAKING CHANGE:` footer.
- Subject lines MUST be concise, imperative, lowercase after the colon, and omit a trailing period.
- Each commit SHOULD be cohesive, independently understandable, and safe to review. Do not mix unrelated formatting or refactors with behavior changes.
- Commit bodies SHOULD explain motivation and tradeoffs when the diff cannot. Reference issues and ADRs in footers.
- Generated artifacts, secrets, local configuration, editor noise, and debug files MUST NOT be committed.
- History MUST NOT be rewritten on shared protected branches. Merge strategy is determined by repository policy.

Reference: [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).

## 10. File upload security

- Prefer local browser processing. Files MUST NOT leave the device unless the interface clearly states that upload is required before selection or submission.
- Collect the minimum file data required and define retention, deletion, residency, and access policies before enabling server uploads.
- Use an allowlist of necessary extensions, MIME types, and decoded file signatures. Client-provided names and `Content-Type` values are not trusted.
- Filenames MUST be generated by the system. Original filenames may be stored only as sanitized metadata and MUST never determine a storage path.
- Enforce per-file, per-request, decompressed, pixel/dimension, and account/rate limits. Archive nesting, compression ratio, and parser complexity require limits.
- Store uploads outside executable and public web roots in isolated object storage with private access by default.
- Uploaded content MUST never execute with application privileges. Processing SHOULD occur in a sandboxed, resource-limited worker.
- Apply malware scanning and content disarm/reconstruction where risk and file type justify them. Parsers and codecs MUST be maintained and patched.
- Downloads MUST use safe content disposition and MIME headers. Active content such as SVG, HTML, and office documents requires explicit threat review.
- Reject ambiguous, polyglot, malformed, encrypted, or unsupported files when they cannot be safely inspected.
- Temporary files MUST have deterministic expiration and deletion. Failed jobs MUST not leave orphaned data.
- Logs MUST record operational identifiers, not file contents or sensitive filenames. Authorization MUST be checked on every upload and retrieval operation.

Reference: [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html).

## 11. Tailwind CSS rules

- Tailwind is the default styling mechanism. Global CSS is reserved for design tokens, resets, typography foundations, and rules that cannot be expressed clearly as utilities.
- Design values MUST come from approved tokens. Arbitrary values are exceptions for genuinely one-off geometry, not a substitute for extending the design system.
- Repeated visual patterns MUST become components or documented variants; they MUST NOT become large copied class strings across files.
- Class composition MUST use the project-approved utility when conditional variants become nontrivial. String concatenation that Tailwind cannot statically detect is prohibited.
- Avoid `@apply` except for third-party or content styling where component extraction is impossible and documented.
- Do not use `!important` or specificity escalation to conceal ownership problems.
- Responsive and state variants MUST follow mobile-first ordering and remain readable. Formatting tools SHOULD enforce deterministic class order.
- Dark mode, forced colors, reduced motion, hover capability, and focus visibility MUST be handled through system-aware variants where relevant.
- User-generated values MUST NOT be interpolated into class names. Map them to an allowlisted variant.
- A new token or global rule requires a reusable semantic need and design-system review.

## 12. TypeScript rules

- Strict TypeScript MUST remain enabled. Weakening compiler options requires an ADR.
- `any` is prohibited in application code. Use `unknown`, validate it, and narrow explicitly. A third-party typing escape requires a localized comment and issue when remediation is possible.
- Public functions, shared components, registry entries, API boundaries, and exported values MUST have explicit stable types.
- Runtime schemas MUST validate external data. Type assertions and non-null assertions MUST NOT replace validation.
- Prefer discriminated unions for state and result modeling. Impossible UI states SHOULD be impossible to represent.
- Prefer `type` for unions and composition; use `interface` when declaration merging or an explicitly extendable object contract is intended.
- Avoid enums unless interoperability requires them; prefer literal unions and `as const` maps.
- Functions MUST return consistent shapes. Expected failures SHOULD use typed results rather than thrown exceptions.
- Keep browser and server types separate. Environment variables MUST be accessed through a typed, validated configuration module.
- Exhaustive branches MUST be checked with `never` where domain variants may grow.
- Suppression directives require the narrowest scope and an explanation. `@ts-ignore` is prohibited when `@ts-expect-error` can express the intent.

## 13. Code review checklist

The author and reviewer MUST confirm:

- [ ] The change solves the stated problem and its scope is no larger than necessary.
- [ ] Architecture boundaries and the central tool registry remain coherent.
- [ ] Types and runtime validation cover every changed trust boundary.
- [ ] Tests cover normal, boundary, failure, and regression cases proportionate to risk.
- [ ] Keyboard, focus, semantics, labels, contrast, announcements, and reduced motion were considered.
- [ ] Metadata, canonical behavior, structured data, redirects, and indexability are correct where affected.
- [ ] Client JavaScript, assets, network requests, and processing costs stay within budget.
- [ ] Secrets, authorization, injection, uploads, privacy, logging, and dependency risks were assessed.
- [ ] Loading, empty, error, retry, offline, and partial-success states are handled where relevant.
- [ ] Mobile, touch, zoom, narrow widths, long content, and localization expansion were considered.
- [ ] Documentation, ADRs, changelog/release notes, and operational runbooks are updated where needed.
- [ ] No unrelated changes, dead code, debug output, generated noise, or unexplained suppressions remain.
- [ ] CI checks pass, and the author has performed the necessary manual verification.

High-risk changes require review by the relevant owner. Authors MUST NOT approve their own pull requests when branch protections require independent review.

## 14. Documentation rules

- Documentation is part of the change. A feature is incomplete if its public behavior, maintenance needs, or operational impact is undocumented.
- The root README MUST explain purpose, prerequisites, setup, approved commands, testing, building, and deployment at a newcomer-usable level.
- Each tool SHOULD document its purpose, algorithm or service boundary, accepted inputs, limits, privacy behavior, and known failure modes.
- Non-obvious architectural decisions MUST be recorded as ADRs with context, decision, alternatives, and consequences.
- Public functions and complex algorithms require concise documentation of contracts and invariants, not line-by-line narration.
- Operational features require runbooks for deployment, rollback, alerts, incidents, data cleanup, and credential rotation as applicable.
- Documentation examples MUST be executable or tested where practical. Links and commands MUST be kept current.
- Use plain, inclusive language and define domain-specific terms. Dates use ISO 8601 when ambiguity is possible.
- TODO comments MUST reference an owned issue and explain why work is deferred.

## 15. Architecture principles

- **Static first:** Pre-render pages by default. Add server rendering only for requirements that cannot be met statically.
- **Progressive enhancement:** Core content and safe baseline actions work without unnecessary client JavaScript.
- **Modular monolith:** Keep one deployable product while enforcing feature and dependency boundaries. Split services only for demonstrated scaling, isolation, or ownership needs.
- **Registry driven:** One typed tool registry is the source of truth for routing, navigation, categories, SEO metadata, and capabilities.
- **Local-first processing:** Perform transformations on-device when safe and practical; server processing is an explicit capability with privacy implications.
- **Stable contracts:** URLs, tool contracts, stored data, and public APIs require deliberate versioning and migrations.
- **Dependency direction:** Routes depend on tools and shared primitives; tools may depend on shared libraries; shared libraries MUST NOT depend on routes or concrete tools.
- **Composition over flags:** Build small capabilities and compose them instead of creating universal components with sprawling configuration.
- **Observability by design:** Production operations must be diagnosable without collecting sensitive user content.
- **Reversible decisions:** Prefer choices that can be changed cheaply until evidence supports stronger commitment.
- **No speculative infrastructure:** Scale architecture in response to measured constraints, not projected vanity traffic.

## 16. Error handling rules

- Expected domain failures MUST be modeled explicitly and presented as actionable user guidance. Unexpected failures MUST be captured, correlated, and handled safely.
- Never expose stack traces, secrets, internal paths, provider details, or raw exception messages to users.
- User messages MUST explain what happened, what was preserved, and what the user can do next without assigning blame.
- Validation MUST occur as close to input as practical while preserving entered data and avoiding disruptive premature errors.
- Async operations MUST define timeout, cancellation, retry, and idempotency behavior. Retries require bounded attempts with backoff and jitter and MUST NOT repeat unsafe operations blindly.
- Partial failure MUST not masquerade as success. Multi-step actions MUST define rollback, compensation, or resumability.
- Error boundaries MUST isolate interactive tools so one failure does not destroy the page shell or user input unnecessarily.
- Logs MUST use structured event names, safe metadata, severity, and correlation identifiers. Do not log user files, secrets, tokens, or sensitive input.
- Monitoring MUST distinguish user errors, dependency failures, programmer defects, and resource exhaustion.
- Empty `catch` blocks and silently ignored promises are prohibited.

## 17. Responsive design rules

- Design and implement mobile-first from a minimum viewport width of 320 CSS pixels through large desktop widths.
- Layouts MUST respond to available space and content, not named devices. Add breakpoints only when the design demonstrably breaks.
- Core functionality and content MUST remain available at every supported viewport; responsive design MUST NOT hide essential actions.
- Avoid fixed widths and heights for text-bearing containers. Components MUST tolerate zoom, long labels, validation messages, and translated content.
- Horizontal scrolling is prohibited for page layout; it is permitted only for intrinsically wide content with an accessible containment strategy.
- Touch interactions MUST not depend on hover. Hover enhancements require equivalent keyboard and touch behavior.
- Inputs MUST use suitable types and mobile keyboard hints without preventing valid international input.
- Test representative narrow phone, wide phone, tablet, laptop, and large desktop sizes in portrait and landscape where relevant.
- Respect safe-area insets, dynamic viewport units, and on-screen keyboards for fixed or sticky controls.

## 18. Design system rules

- Design tokens are the source of truth for color, typography, spacing, radii, shadows, motion, layering, and breakpoints.
- Tokens MUST use semantic names such as `surface`, `text-muted`, and `danger`, not names tied to a single color value or page.
- Shared primitives MUST support documented states: default, hover, focus, active, disabled, loading, invalid, and destructive where relevant.
- Components MUST meet accessibility requirements by default. Consumers MUST not need custom fixes to obtain correct labels, focus, contrast, or keyboard behavior.
- Variants MUST be finite, typed, documented, and visually tested. One-off variants require evidence they should not be composed from existing primitives.
- Icons MUST come from one approved system, use consistent sizing and stroke treatment, and include accessible naming only when meaningful.
- Motion MUST communicate state or spatial relationship, remain brief, and have a reduced-motion alternative.
- Z-index values, overlays, dialogs, toasts, and focus restoration MUST use a defined layering and interaction model.
- Changes to foundational tokens or primitives require visual regression review across all affected tools.
- Design consistency MUST not override usability; evidence-backed accessibility and task-completion needs take priority.

## 19. AI development rules

- AI output is untrusted until reviewed and verified by a human or by the designated accountable agent under the same quality gates as human code.
- An AI MUST inspect relevant repository context and current instructions before proposing or making changes. It MUST NOT invent project state, APIs, test results, or citations.
- AI-generated changes MUST be minimal, scoped to the request, and preserve unrelated user work and dirty-worktree changes.
- An AI MUST NOT add dependencies, change architecture, modify public contracts, weaken checks, or access external systems without explicit task authority and justification.
- Secrets, private code, user data, credentials, and proprietary content MUST NOT be sent to unapproved external models, services, prompts, or logs.
- AI-generated code MUST satisfy formatting, type checking, tests, accessibility, security, performance, and documentation requirements before completion is claimed.
- An AI MUST state assumptions and uncertainty where they affect correctness. It MUST stop and request direction when a missing decision would materially change product behavior or risk.
- Generated licenses, copied code, and third-party snippets require provenance and license compatibility review.
- AI MUST favor maintainable conventional solutions over novelty and MUST not create abstractions merely to appear comprehensive.
- AI assistance does not transfer accountability. The author and reviewer remain responsible for the merged result.

## 20. Rules every future AI agent must follow

Before acting, every AI agent working in this repository MUST:

1. Read `AGENTS.md`, this document, relevant local instructions, and the files directly involved in the task.
2. Respect instruction precedence and remain within the user-approved scope. Analysis does not authorize implementation; implementation does not authorize deployment.
3. Check repository status before editing. Preserve unrelated changes and never discard, overwrite, reset, or reformat user work without explicit approval.
4. Use the documented Astro background-server commands. Do not start unmanaged foreground development servers.
5. Consult the official Astro guide specified in `AGENTS.md` before changing related routing, components, framework integration, content, styling, or internationalization behavior.
6. Prefer established project patterns, the typed tool contract, shared design primitives, and existing dependencies.
7. Make the smallest coherent change. Do not perform opportunistic refactors or create unrelated files.
8. Never expose secrets or sensitive content. Do not print environment files, credentials, tokens, or uploaded file contents into prompts, terminals, logs, diffs, or responses.
9. Do not run destructive commands, rewrite shared history, publish packages, deploy, message users, or mutate external systems without explicit authorization.
10. Use safe, non-destructive inspection first. Explain material assumptions, tradeoffs, migrations, and irreversible effects before proceeding.
11. Validate all changed behavior with proportionate checks. Never claim a command, test, build, audit, or visual review passed unless it was actually run and its result inspected.
12. Review the final diff for scope, correctness, accessibility, security, SEO, performance, responsive behavior, tests, and documentation.
13. Report exactly what changed, what was verified, what was not verified, and any remaining risks or decisions. Do not conceal failures or weaken standards to obtain a green result.
14. Stop and ask for approval when instructions conflict, required access is absent, user data may be at risk, or the next action materially expands scope.

An AI agent MUST NOT modify this constitution unless the user explicitly requests that change. Following these rules is a condition of contributing to UnusBay.

## Maintenance

This handbook MUST evolve through deliberate review. Proposed changes should strengthen enforceability, remove ambiguity, or reflect a recorded architectural decision. Every substantive revision requires a clear commit message and review from a project owner.
