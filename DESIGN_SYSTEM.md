# UnusBay Design System

**Status:** Normative  
**Applies to:** Product design, UI implementation, content presentation, interaction design, and visual QA  
**Last reviewed:** 2026-07-03

## Purpose

This document is the single source of truth for UnusBay product design. It defines the visual language, interaction patterns, accessibility expectations, and responsive behavior that every page and tool must follow.

UnusBay is a static-first collection of fast, private, accessible online tools. The interface must feel calm, precise, trustworthy, and highly usable at scale. The design should borrow the restraint and polish of Apple, the operational clarity of Linear, the deployment-grade minimalism of Vercel, and the keyboard-friendly immediacy of Raycast without copying any one product.

## Brand Philosophy

UnusBay exists to make everyday digital work simpler without making users surrender privacy, attention, or control.

The brand should feel:

- **Quietly capable:** The product is powerful, but it does not perform confidence through visual noise.
- **Private by default:** Interfaces should make local processing, user control, and data boundaries understandable without alarmist language.
- **Fast and focused:** Screens should load quickly, explain themselves quickly, and keep the primary task close.
- **Accessible to everyone:** Accessibility is a product quality standard, not a compliance afterthought.
- **Tool-first:** The interface should foreground user work, not marketing claims or decorative chrome.

The product voice is clear, direct, and useful. Avoid hype, fear, jokes in critical states, and vague claims. Prefer plain language that explains what the user can do and what will happen next.

## Design Principles

1. **Work before decoration**
   Every visual element must support orientation, action, trust, or comprehension. Decorative elements are allowed only when they preserve performance, contrast, and focus.

2. **Static first, interactive when useful**
   Server-rendered content and native controls are preferred. Client-side behavior should be reserved for meaningful interaction, progressive enhancement, or tool workflows.

3. **Clarity over density, density over emptiness**
   Interfaces should be easy to scan while still respecting the fact that users came to complete a task. Avoid oversized marketing sections where a compact tool surface is more useful.

4. **One source of truth**
   Categories, tool metadata, navigation, related links, and SEO content must derive from shared product structures. The design must not depend on duplicate hard-coded lists.

5. **Responsive by content, not device**
   Layouts respond to available space, text length, input complexity, and touch requirements. Breakpoints are used only when the layout benefits from a meaningful structural change.

6. **Accessibility is visible craft**
   Focus states, labels, error messages, contrast, reduced motion, and keyboard flows should feel intentionally designed.

7. **Trust is earned in details**
   File handling, validation, empty states, errors, and privacy notes must be precise. Never imply server upload or persistence behavior that is not true.

## Color Palette

UnusBay uses a semantic color system. Product surfaces must consume semantic tokens such as `surface-page`, `text-secondary`, and `action-primary`, not raw color names, except inside the token definition layer.

### Neutral Scale

The neutral scale provides most of the interface. It should support both quiet pages and dense tools.

- **Slate 50:** Primary light page background.
- **Slate 100:** Subtle surface background.
- **Slate 200:** Subtle borders and separators.
- **Slate 300:** Default borders.
- **Slate 400:** Tertiary text and disabled indicators.
- **Slate 500:** Secondary text.
- **Slate 600:** Strong secondary text.
- **Slate 700:** Dark elevated surfaces.
- **Slate 800:** Dark default surfaces.
- **Slate 900:** Dark inverse surfaces.
- **Slate 950:** Dark page background.

### Brand Accent

The primary brand accent is indigo: precise, technical, and calm.

- Use indigo for primary actions, active navigation, focus-adjacent emphasis, and selected states.
- Do not flood full screens with indigo. The brand should be recognizable through disciplined repetition, not saturation.
- Avoid large purple-blue gradients as default backgrounds.

### Supporting Accents

Supporting colors are functional, not decorative.

- **Cyan:** Focus support, informational highlights, technical affordances.
- **Green:** Success and completed states.
- **Amber:** Warnings, recoverable risk, pending states.
- **Red:** Errors, destructive actions, invalid states.

### Semantic Usage

- **Page background:** calm, low-contrast base.
- **Default surface:** tool panels, forms, and repeated content.
- **Subtle surface:** hover states, secondary panels, disabled fields.
- **Raised surface:** menus, dialogs, popovers.
- **Primary text:** body copy and important labels.
- **Secondary text:** descriptions, helper text, metadata.
- **Tertiary text:** placeholders, timestamps, low-emphasis hints.
- **Border subtle:** dividers and quiet containers.
- **Border default:** inputs and controls.
- **Focus ring:** high-contrast and clearly visible in both themes.

Color must never be the only carrier of meaning. Pair status color with text, icons, or structural treatment.

## Typography

The default typeface is a modern system sans stack, with Inter preferred when available. Monospace text uses a native developer-friendly stack.

### Font Families

- **Sans:** Inter, system UI, Apple system fonts, Segoe UI, sans-serif.
- **Mono:** SFMono-Regular, Consolas, Liberation Mono, Menlo, monospace.

### Type Scale

Use a restrained scale that works for tools, documentation, and navigation.

- **12px:** Fine metadata, badges, compact labels.
- **14px:** Secondary UI text, helper text, compact controls.
- **16px:** Default body text, form input text.
- **18px:** Lead copy and prominent control text.
- **20px:** Compact section headings.
- **24px:** Standard section headings.
- **32px:** Page headings.
- **40-56px:** Product or landing hero headings only.

Do not use viewport-width font scaling. Use `clamp()` only for carefully defined display sizes where text remains readable and does not cause layout instability.

### Typography Rules

- Every page has exactly one clear primary heading.
- Tool interfaces use concise headings that describe the task.
- Body copy should be plain and specific.
- Line length should generally stay between 60 and 80 characters for prose.
- Letter spacing is normally `0`; use positive tracking only for tiny uppercase labels.
- Do not use negative letter spacing in compact UI controls.
- Monospace is reserved for code, file extensions, formats, IDs, and technical examples.

## 8px Spacing System

UnusBay uses an 8px spacing system, with 4px allowed only for tight optical alignment inside controls.

### Base Scale

- **0:** No spacing.
- **4px:** Icon-text micro gaps, compact borders, internal corrections.
- **8px:** Small gaps between related elements.
- **12px:** Compact padding where 16px is too loose.
- **16px:** Default component padding.
- **24px:** Group spacing and card padding.
- **32px:** Section spacing in dense layouts.
- **40px:** Large group spacing.
- **48px:** Standard page section spacing.
- **64px:** Major section spacing.
- **80px:** Large editorial spacing.
- **96px+:** Rare, only for true hero or campaign layouts.

### Spacing Rules

- Related controls should be closer than unrelated groups.
- Tool input and output regions should maintain consistent vertical rhythm.
- Avoid one-off spacing values unless required for optical alignment or fixed-format UI.
- Mobile layouts should reduce section spacing before reducing control size.
- Touch targets must remain comfortable even when spacing compresses.

## Border Radius Rules

Radius communicates hierarchy. Use it consistently.

- **0px:** Tables, code blocks, or edge-to-edge layouts where sharp structure is clearer.
- **4px:** Tiny elements, keyboard hints, color swatches, small badges.
- **6px:** Compact inputs or dense controls when needed.
- **8px:** Default buttons, inputs, cards, menus, and repeated items.
- **12px:** Dialogs, larger panels, and elevated surfaces.
- **16px:** Rare large surfaces where a softer feel is justified.
- **9999px:** Pills, avatars, and circular icon buttons only.

Cards should generally use 8px radius. Avoid large rounded rectangles for dense operational UI.

## Shadows

Shadows are used for layering, not decoration.

- **Extra small:** Subtle control separation on light backgrounds.
- **Small:** Default cards and low-elevation controls.
- **Medium:** Sticky navigation, active panels, and hover elevation.
- **Large:** Menus and popovers.
- **Extra large:** Dialogs and modal surfaces.

Rules:

- Prefer borders over shadows for static structure.
- Use shadows sparingly in dark mode; elevation should rely more on contrast and borders.
- Hover shadows must not cause layout shift.
- Do not stack multiple floating surfaces without a clear interaction model.

## Grid System

The grid system is content-led and mobile-first.

### Layout Grid

- Pages use a centered container with responsive gutters.
- Dense tool pages may use two-column layouts when input and output benefit from being visible together.
- Editorial content should use narrower line lengths.
- Repeated tool cards may use auto-fit grids with stable minimum widths.

### Grid Rules

- Use CSS Grid for page and card collections.
- Use Flexbox for one-dimensional alignment such as nav bars and button groups.
- Avoid fixed-width text containers.
- Avoid horizontal page scrolling.
- Preserve source order so keyboard and screen-reader flows remain logical.

## Container Widths

Containers define reading comfort and tool ergonomics.

- **Narrow container:** 42rem, for prose, legal text, documentation, and focused forms.
- **Content container:** 72rem, for standard pages, lists, and balanced content.
- **Wide container:** 90rem, for tool workspaces, dashboards, and multi-column layouts.
- **Full width:** Reserved for true application canvases, tables with accessible overflow, or immersive media.

Default page gutters should be fluid, with a minimum of 16px and a comfortable maximum around 32px.

## Icons

Icons clarify controls and improve scanning. They must not replace accessible text unless the control has a strong accessible name.

### Icon Style

- Use one approved icon system across the product.
- Icons should use consistent stroke width, optical size, and corner treatment.
- Default icon size is 20px for controls and 16px for dense metadata.
- Icons should align optically with text, not mathematically at the expense of perceived balance.

### Icon Rules

- Use familiar symbols for common actions: search, upload, download, copy, clear, settings, undo, redo, close.
- Icon-only buttons require accessible labels and visible focus states.
- Decorative icons must be hidden from assistive technology.
- Do not mix filled, outlined, and custom icons without a documented reason.

## Buttons

Buttons represent actions. Links represent navigation. Do not visually disguise one as the other unless the semantic element remains correct.

### Variants

- **Primary:** The main action on a surface. Use at most one primary action per decision area.
- **Secondary:** Alternative or supporting action.
- **Ghost:** Low-emphasis actions in toolbars and navigation.
- **Danger:** Destructive or high-risk actions.
- **Icon:** Compact tool actions with accessible names and tooltips where needed.

### Sizes

- **Small:** 40px minimum height for dense toolbars.
- **Medium:** 44px default height.
- **Large:** 52px for primary page-level actions.

### Button Rules

- Minimum touch target is 44px by 44px.
- Button text uses clear verbs: Convert, Copy, Download, Reset.
- Disabled buttons must communicate why the action is unavailable when the reason is not obvious.
- Loading buttons must preserve width to avoid layout shift.
- Destructive actions require clear labels and confirmation when irreversible.

## Inputs

Forms must be usable, forgiving, and explicit.

### Input Anatomy

Every form field should support:

- Persistent label.
- Optional helper text.
- Validation message.
- Programmatic error association.
- Disabled and read-only states where applicable.
- Clear focus state.

### Input Rules

- Placeholder text is not a label.
- Preserve user input after validation errors.
- Validate as close to the input as practical without interrupting typing.
- Use native input types and mobile keyboard hints when appropriate.
- File inputs must clearly state whether processing is local or requires upload before file selection.
- Long text inputs should resize or provide enough vertical space for expected content.

## Cards

Cards group related information or repeated items. They are not a default page layout primitive.

### Card Usage

Use cards for:

- Tool previews.
- Repeated result items.
- Isolated settings groups.
- Dialog-like contained tasks.
- Comparison or summary panels.

Avoid cards for:

- Entire page sections.
- Nested surfaces.
- Pure decoration.
- Layout that would be clearer as a full-width band or simple stack.

### Card Rules

- Default radius is 8px.
- Cards need a clear heading or accessible name when interactive.
- Interactive cards must have keyboard focus styles.
- Do not nest cards inside cards.
- Cards with actions should keep actions visually connected to their content.

## Badges

Badges communicate compact metadata, status, or categorization.

### Badge Types

- **Status:** Success, warning, danger, info.
- **Category:** Tool family or content group.
- **Capability:** Local, offline, batch, beta.
- **Metadata:** File type, size, count, duration.

### Badge Rules

- Badges should be short, generally one to three words.
- Status badges must not rely only on color.
- Avoid using badges as primary calls to action.
- Beta or experimental badges require truthful product meaning and maintenance ownership.

## Navigation

Navigation should make the product feel broad without making the user feel lost.

### Global Navigation

The header contains:

- Brand link to home.
- Primary navigation.
- Category access when tools exist.
- Search entry point.
- Theme control.
- External project link when appropriate.
- Mobile menu trigger.

### Navigation Rules

- The brand must always link to the homepage.
- Current location should be visually and semantically identifiable.
- Menus must be keyboard accessible and dismissible with Escape.
- Mobile navigation must preserve all essential destinations.
- Search should become progressively richer as the tool registry grows.
- Navigation labels should be stable, short, and user-centered.

## Footer

The footer provides closure, trust signals, and durable secondary links.

### Footer Content

The footer may include:

- Brand identity and short product promise.
- Product links.
- Documentation or support links.
- Accessibility and privacy references.
- Repository or source links.
- Copyright.

### Footer Rules

- Footer links must not duplicate the entire header without purpose.
- External links open safely and indicate when they open a new tab for assistive technology.
- Footer text should stay compact and factual.
- Avoid turning the footer into a marketing sitemap until the product has enough content to justify it.

## Motion System

Motion should communicate state, direction, and continuity. It must never block task completion.

### Durations

- **Instant:** 80ms for tiny state acknowledgements.
- **Fast:** 140ms for hover and focus transitions.
- **Normal:** 220ms for menus, small panels, and opacity changes.
- **Slow:** 360ms for larger layout transitions.

### Easing

Use calm, responsive easing. Default motion should feel quick and precise, not elastic or playful.

### Motion Rules

- Respect `prefers-reduced-motion`.
- Avoid parallax, large zooms, unnecessary blur animation, and flashing.
- Loading indicators should be subtle and paired with text when the wait may exceed one second.
- Skeletons should match final layout dimensions to prevent shift.
- Hover motion must have keyboard and touch equivalents where it conveys meaning.

## Accessibility Rules

UnusBay targets WCAG 2.2 Level AA for all public experiences.

### Required Standards

- Use semantic HTML before ARIA.
- Every interactive element must be reachable and usable by keyboard.
- Focus order must match visual and task order.
- Visible focus states are required.
- Text contrast must meet WCAG AA.
- Form controls require accessible names and associated errors.
- Dynamic status changes must be announced when they affect task completion.
- Dialogs must manage focus, support Escape, and restore focus on close.
- Images require appropriate alternative text.
- Touch targets must meet minimum sizing requirements.
- Layouts must work at 320 CSS pixels and 200% zoom.
- Motion must respect reduced-motion preferences.

Accessibility is part of design review, implementation review, and QA. Automated checks are required but not sufficient.

## Responsive Breakpoints

Breakpoints are shared language, not device assumptions.

- **Small, 30rem / 480px:** Wide phones and compact layout enhancements.
- **Medium, 48rem / 768px:** Tablet and two-column opportunities.
- **Large, 64rem / 1024px:** Desktop navigation and multi-panel tools.
- **Extra large, 80rem / 1280px:** Wide workspaces.
- **2x large, 96rem / 1536px:** Large desktop optimization.

### Responsive Rules

- Design from 320px upward.
- Use content needs to decide when layouts change.
- Essential actions must not disappear on smaller screens.
- Text-bearing elements must avoid fixed heights.
- Tables and intrinsically wide outputs require accessible overflow regions.
- Toolbars may wrap, collapse into menus, or use icon buttons when labels would overflow.

## Dark Mode Strategy

Dark mode is a first-class theme, not an inversion filter.

### Strategy

- Default to system preference unless the user chooses a theme.
- Store the user preference locally when possible.
- Define dark mode through semantic tokens.
- Preserve brand identity while reducing glare.
- Use borders and surface contrast instead of heavy shadows.

### Dark Mode Rules

- All components must be designed and reviewed in both light and dark themes.
- Status colors must remain distinguishable and accessible.
- Focus rings must be highly visible.
- Transparent overlays must maintain readable foreground contrast.
- Do not rely on pure black for all dark surfaces; use layered neutrals.
- User-generated content areas must remain readable and predictable.

## Governance

Changes to this design system must strengthen consistency, usability, accessibility, or maintainability. New components, tokens, or variants require a demonstrated reusable need.

Before introducing a new pattern, teams must confirm:

- An existing pattern cannot reasonably solve the problem.
- The pattern works in light mode, dark mode, mobile, desktop, keyboard use, and reduced motion.
- The pattern has a clear owner and documentation.
- The implementation can be maintained without duplicating logic or style decisions.

This document should evolve deliberately as UnusBay grows from foundation to a large collection of production tools.
