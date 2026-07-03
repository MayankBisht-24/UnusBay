# UnusBay Homepage UX Blueprint

**Status:** Planning  
**Depends on:** `DESIGN_SYSTEM.md`  
**Applies to:** UnusBay homepage information architecture, interaction design, content strategy, and responsive UX  
**Last reviewed:** 2026-07-03

## Purpose

This document defines the complete UX blueprint for the UnusBay homepage before implementation begins. It translates the design system into a concrete homepage experience while intentionally avoiding implementation details, component code, or framework-specific decisions.

The homepage must introduce UnusBay, help users find or start a tool quickly, communicate privacy and accessibility clearly, and provide enough editorial context for search engines and first-time visitors without becoming a marketing page.

## Homepage Philosophy

The UnusBay homepage is a productive starting point, not a brochure.

It should feel like opening a polished command center for everyday utilities: quiet, fast, searchable, and ready for action. The page should establish trust through usefulness, restraint, and transparency. Users should understand within seconds that UnusBay offers fast online tools, that many workflows prioritize local processing, and that the interface is designed for repeat use.

The homepage should:

- Put tool discovery and task entry above brand storytelling.
- Make search feel like the primary product affordance.
- Make drag and drop feel safe, optional, and contextual.
- Show enough structure to suggest a growing library of tools.
- Communicate privacy without fear-based language.
- Support both first-time discovery and returning-user speed.

The homepage should not:

- Use a generic SaaS landing-page composition.
- Hide tools below a large decorative hero.
- Depend on animation, gradients, or illustration to explain value.
- Promise privacy behavior that individual tools do not support.
- Present empty marketing claims where concrete tool capabilities belong.

## User Journey

### Primary Journey: Find and Use a Tool

1. User lands on the homepage.
2. User sees the UnusBay identity, concise value proposition, and a prominent search entry.
3. User searches for a task, file type, or tool name.
4. Matching tools appear with clear labels, categories, and privacy hints.
5. User selects a tool and navigates to its dedicated page.
6. User completes the task with minimal friction.

### Secondary Journey: Drop a File

1. User arrives with a file-based task in mind.
2. User sees a drag and drop area that explains accepted behavior.
3. User drops a file.
4. Homepage identifies likely tools or explains that no matching tool is available yet.
5. User selects a recommended tool or receives safe guidance.

### Tertiary Journey: Browse by Category

1. User scans featured tools and categories.
2. User chooses a category based on task type.
3. User scans a focused grid of tools.
4. User opens a tool or refines through search.

### Trust Journey: Evaluate the Product

1. User reads short privacy and accessibility statements.
2. User reviews FAQ answers for file handling, cost, browser support, and limitations.
3. User sees editorial context explaining what UnusBay is and how tools work.
4. User gains confidence that the product is practical and trustworthy.

## Navigation Flow

The homepage navigation must support direct action and broad discovery.

### Header Flow

The global header should provide:

- Brand link to the homepage.
- Search trigger.
- Category navigation when categories exist.
- Theme control.
- External repository or project link when appropriate.
- Mobile menu.

The homepage must treat search as a primary navigation pattern. The search trigger should be visible, keyboard accessible, and available on every viewport. The slash key shortcut may be introduced visually only where it does not crowd the layout.

### Page Flow

Recommended page order:

1. Hero with universal search and concise promise.
2. Drag and drop task entry.
3. Featured tools.
4. Categories.
5. Tool grid.
6. Privacy section.
7. Editorial SEO section.
8. FAQ.
9. Footer.

The flow moves from action to discovery to trust. Users who know what they need should not have to pass through explanatory content first.

## Hero Section

The hero is a functional entry area, not a decorative banner.

### Purpose

The hero must answer:

- What is UnusBay?
- What can I do here?
- How do I start?

### Content

The primary heading should name the product or literal category. Recommended direction:

**UnusBay**

Supporting copy should explain the value:

Fast, private online tools for files, text, images, data, and everyday workflows.

### Hero Elements

The hero should include:

- Product name as the primary heading.
- Short supporting sentence.
- Universal search control.
- Optional secondary action to browse tools.
- Subtle trust indicators such as "No account required", "Built for accessibility", and "Local-first where possible".

### Visual Treatment

The hero should be spacious but not oversized. It should leave a hint of the next section visible on common desktop and mobile viewports. Avoid a split marketing layout. The search surface should be the visual anchor.

### Accessibility

- The primary heading must be the page `h1`.
- Search must have a persistent accessible name.
- Keyboard users should reach search immediately after the header or skip link.
- Trust indicators must be text, not icon-only.

## Universal Search (Command Palette)

Universal Search is the homepage's central interaction. It should feel fast, precise, and keyboard-native.

### Purpose

Search helps users find tools by:

- Tool name.
- Category.
- Task phrase.
- File extension.
- Input type.
- Output type.
- Privacy capability.

### Closed State

The visible search control should resemble a command entry field rather than a standard marketing search bar. It should invite task-oriented queries such as:

- "compress image"
- "pdf to text"
- "format json"
- "remove duplicates"

The placeholder must not be the only accessible label.

### Open State

The command palette should include:

- Search input.
- Suggested tools.
- Recent or popular tools when available.
- Category shortcuts.
- Empty state.
- Keyboard instructions only when subtle and useful.

### Result Anatomy

Each result should show:

- Tool name.
- Short description.
- Category.
- Input or file type badges when relevant.
- Privacy badge when the workflow is local-first.

### Keyboard Behavior

- `/` opens search when focus is not inside an editable field.
- `Escape` closes the palette.
- Arrow keys move through results.
- `Enter` opens the highlighted result.
- Focus returns to the triggering control when closed.

### Search Quality Rules

- Exact tool-name matches rank highest.
- Task phrase and file extension matches should be supported.
- Category matches should group related tools.
- No-result states should suggest browsing categories or requesting a tool later when that feature exists.

## Drag & Drop Experience

Drag and drop should be useful, safe, and honest. It must never imply file upload unless upload is actually required and clearly disclosed.

### Purpose

The drag and drop area helps users who think in files rather than tool names. It should route files to likely tools or explain what is possible.

### Placement

The drop zone should appear near the hero, after or alongside search, so file-based users can start immediately. It should not dominate the page for users without files.

### Default State

The default state should explain:

- What the user can drop.
- That the page will suggest matching tools.
- Whether files stay on the device at this step.

Example direction:

Drop a file to find matching tools. Your file is inspected in your browser when supported.

### Active Drag State

When a file is dragged over the page:

- The drop target becomes visually clear.
- The rest of the page should not become inaccessible.
- Messaging should remain concise.
- The state must work without relying only on color.

### After Drop

After a file is dropped:

- Show the detected filename only if safe and useful.
- Show detected type or extension.
- Recommend matching tools.
- Provide a clear remove/reset action.
- Explain when no local inspection was possible.

### Unsupported Files

Unsupported files should produce a calm error state:

- State that no matching tool is available.
- Preserve user trust by avoiding blame.
- Offer browse/search alternatives.

## Featured Tools

Featured tools should help users start quickly and communicate product breadth.

### Purpose

Featured tools highlight high-value, broadly useful workflows. They should be selected based on user value, not internal preference.

### Selection Criteria

Featured tools should be:

- Commonly needed.
- Fast to understand.
- Representative of major categories.
- Safe and mature enough for prominent placement.
- Useful without account creation.

### Card Anatomy

Each featured tool should include:

- Tool name.
- One-sentence outcome-focused description.
- Category badge.
- Privacy or local-first indicator where accurate.
- Clear affordance that the card opens the tool.

### Layout

Use a responsive grid with stable card dimensions. On mobile, featured tools should stack or use a single-column grid. Avoid horizontal scrolling for primary discovery.

## Categories

Categories help users browse by mental model.

### Category Strategy

Categories should be stable, user-centered, and derived from the central tool registry. They should not be invented separately for the homepage.

Potential category directions:

- Files.
- Images.
- Text.
- Data.
- PDFs.
- Developer.
- Productivity.

Final categories should reflect actual published tools.

### Category Anatomy

Each category entry should include:

- Category name.
- Short description.
- Tool count when available.
- Optional representative icon.

### Interaction

Selecting a category should either:

- Filter the homepage tool grid in place.
- Navigate to a category page when category pages exist.

The chosen behavior must be consistent and accessible.

## Tool Grid

The tool grid is the homepage's durable discovery surface.

### Purpose

The grid shows the breadth of available tools and supports scanning, filtering, and navigation.

### Tool Item Anatomy

Each tool item should include:

- Tool name.
- Short description.
- Category.
- Input/output hints where useful.
- Capability badges such as "Local", "Batch", or "Offline" only when accurate.

### Sorting

Default sorting should prioritize:

1. Featured or popular tools.
2. Recently added tools only if recency matters.
3. Alphabetical fallback.

Sorting rules must be deterministic and derived from registry data.

### Filtering

Filtering may include:

- Category.
- Input type.
- Output type.
- Local-first capability.

Filters should not be implemented until there is enough tool volume to justify them. Search remains the primary discovery mechanism.

## Privacy Section

The privacy section should establish trust through concrete behavior.

### Purpose

Explain UnusBay's privacy posture without overpromising.

### Content Direction

The section should communicate:

- Many tools are designed for local browser processing.
- File handling depends on the specific tool.
- The interface should clearly disclose when upload or server processing is required.
- No account should be required for baseline public tools unless a future tool explicitly needs one.
- Sensitive content should be handled carefully by the user.

### Tone

Use precise, calm language. Avoid fear-based language, vague "military-grade" claims, or absolute statements that may become untrue.

### Visual Treatment

Use a structured, readable section with short claims and supporting detail. It may use badges or small proof points, but should not become a decorative brand block.

## FAQ

The FAQ should answer practical questions that block trust or task completion.

### Recommended Questions

- What is UnusBay?
- Do files leave my device?
- Do I need an account?
- Are the tools free?
- Which browsers are supported?
- Can I use UnusBay on mobile?
- How are tools selected or added?
- What happens when a tool cannot process my file?

### FAQ Rules

- Answers must be short and specific.
- Privacy answers must avoid universal claims unless guaranteed across all tools.
- FAQ content should match visible product behavior.
- FAQ structured data may be considered only when the content is visible and eligible.

## Editorial SEO Section

The editorial SEO section provides meaningful indexable context without creating a thin or spammy page.

### Purpose

Help search engines and new users understand:

- What UnusBay offers.
- Which tasks it supports.
- Why local-first tools matter.
- How accessibility and performance shape the product.

### Content Direction

The section should use plain editorial copy with real product substance. It should mention tool categories only when those categories exist or are clearly part of the roadmap presented as such.

### Structure

Recommended structure:

- Short heading.
- Two to four concise paragraphs.
- Optional list of supported workflow types.
- Link path into the tool grid or categories.

### SEO Rules

- Do not keyword stuff.
- Do not list tools that do not exist as if they are available.
- Ensure the homepage has a unique title, description, canonical URL, and meaningful body content.
- Structured data must reflect visible page content.

## Footer

The footer should provide trust, closure, and durable secondary navigation.

### Content

The homepage footer should include:

- UnusBay brand.
- Short product statement.
- Product links.
- Category links when stable.
- Privacy or accessibility references.
- Repository link if appropriate.
- Copyright.

### Behavior

The footer should not distract from tool discovery. It should remain compact, readable, and consistent across the site.

## Mobile UX

Mobile users must be able to search, browse, drop or select files, and open tools without losing capability.

### Mobile Priorities

1. Search.
2. Featured tools.
3. Categories.
4. Tool grid.
5. Privacy and FAQ.

### Mobile Rules

- The hero should not consume the entire first viewport.
- Search should be large enough to tap comfortably.
- The command palette should feel like a focused sheet or dialog.
- Drag and drop should degrade to file selection where native drag is unavailable.
- Tool cards should be single-column or two-column only when text remains readable.
- Filters should collapse into a disclosure or sheet when they exist.
- Sticky controls must respect safe-area insets.

## Empty States

Empty states must be useful and honest.

### No Tools Published

If no tools exist yet:

- Explain that tools will appear here when published.
- Keep search available but show a clear no-results message.
- Avoid fake placeholders that imply working tools.

### No Search Results

No-results state should:

- Repeat the query when useful.
- Suggest broader terms.
- Offer category browsing.
- Avoid blaming the user.

### Empty Category

Empty categories should not appear in primary navigation unless there is a clear reason. If shown, they must explain that tools are coming and avoid indexable thin pages.

### Empty Drag Result

If a dropped file has no matching tool:

- State that no matching tool is available.
- Provide detected type when safe.
- Offer search and browse alternatives.

## Loading States

The homepage should be mostly static. Loading states should appear only for enhanced interactions.

### Search Loading

Search should feel instant for local registry data. If results load asynchronously:

- Preserve the input.
- Show a compact progress state.
- Avoid blocking keyboard input.
- Announce meaningful loading state only when delay is noticeable.

### Drag and Drop Loading

When inspecting a file:

- Show that inspection is in progress.
- Avoid implying upload unless upload is happening.
- Keep the cancel/reset action available when possible.

### Grid Loading

Tool grid loading should use stable dimensions to avoid layout shift. Prefer server-rendering the initial grid whenever possible.

## Error States

Errors should protect trust and preserve user progress.

### Search Errors

If search fails:

- Keep the query visible.
- Explain that search is unavailable.
- Offer browsing tools as fallback.

### File Inspection Errors

If file inspection fails:

- State that the file could not be inspected.
- Explain likely next steps.
- Do not expose raw exception details.
- Do not log or display sensitive file content.

### Navigation Errors

Broken or unavailable tool links should be prevented through registry validation. If a tool is unavailable, the UI should identify it as unavailable before navigation.

### Error Tone

Use calm, actionable language:

- What happened.
- What was preserved.
- What the user can do next.

Avoid blame, stack traces, internal paths, provider details, and raw exception messages.

## Animation Principles

Animation should make the homepage feel responsive, not theatrical.

### Principles

- Motion should confirm state changes.
- Motion should be brief and subtle.
- Motion should not be required to understand the interface.
- Motion should respect reduced-motion preferences.

### Recommended Motion

- Search palette opens with a short opacity and scale transition.
- Menus fade or slide subtly.
- Tool cards may lift slightly on hover where pointer precision exists.
- Drag target can clarify with border and background transition.
- Results can appear with a fast fade when filtering.

### Avoid

- Parallax.
- Large hero motion.
- Background blobs or decorative orbs.
- Repeated attention-seeking animation.
- Animations that delay input, navigation, or task completion.

## Implementation Readiness Checklist

Before writing the homepage, confirm:

- Tool registry shape is defined or placeholder states are intentionally designed.
- Homepage content does not claim unavailable tools exist.
- Search behavior is specified for empty, loading, and no-result states.
- Drag and drop privacy language matches actual behavior.
- Metadata and canonical strategy are known.
- Mobile layout preserves all primary actions.
- Accessibility behavior for search, dialogs, file handling, and cards is defined.
- Dark mode behavior follows `DESIGN_SYSTEM.md`.

This blueprint should be updated before implementation if product scope, registry structure, or privacy behavior changes.
