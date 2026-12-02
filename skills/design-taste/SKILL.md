---
name: design-taste
description: Flavius's UI taste and design workflow. Use for ANY UI work - mock-ups, prototypes, dashboards, app screens, artifacts/pages, restyles, "make it look better/professional", design reviews. Overrides generic aesthetic defaults (including artifact-design's) where they conflict.
---

# Design taste

Rules he set by correcting me. Treat **Hard rules** as non-negotiable defaults. He notices violations from one screenshot.

## Workflow

1. **Start from what exists.** Read the current designs, notes and agreed rules first. Improve them; don't start from scratch. Keep the real content.
2. **Use real data, honestly labelled.** Compute figures the way the source does, so the numbers match. Label anything made up where it appears.
3. **Fit the project.** Use its stack, component library and design system. With none, pick what suits the task. Deliver in a form the audience can open with no setup, and say which file to share.
4. **Verify by rendering.** Screenshot every screen at desktop and phone width, then click through the real tasks. Fix what you see before reporting.
5. **Get an outside view on big calls.** Use blind reviews and parallel research, merged into one ranked list.
6. **Recommend, don't survey.** Give 2 options at most, mark one "recommended", and show them visually.
7. **Document the change.** Keep a short before/after, what's real vs illustrative, and what's still open.
8. **Generalise every fix.** One complaint about one element means fixing every element of that type, while keeping the design so far.

## Hard rules: visual

| Topic | Rule |
|---|---|
| Borders | **None.** No card or panel borders, no row lines. The only exception: a thin edge (≥3:1, WCAG 1.4.11) on things you type into or tick, such as fields, checkboxes and radios. |
| Shadows | **None.** |
| Layering | Separate layers with colour and space only: **white panels on a light-grey canvas**, so each panel reads as an upper layer. |
| Rounding | **Everything rounded**: cards, the sidebar, sticky action bars, side sheets, table rows, menus, chips. No square edge anywhere. |
| Sidebar | A rounded white panel floating with a small gap from the screen edge. Its counts and markers stay blue. |
| Top bar | **None.** Move any info that must stay (data source, role switch) to the bottom of the sidebar. |
| Colour | **Blue is the only accent. Never black as the primary colour.** Don't add new hues (yellow or orange pills were rejected). Amber and red only mean warnings, always with words. |
| Emphasis | Only a few things highlighted at once. **One solid-blue button per view**, for the next step. Everything else is quiet. |
| Selection | A **neutral dark-grey mark, not a blue fill**: an underline under the active tab, a short bar beside the current nav item, a filled current step number, a radio dot or a tick. Pale-blue selected fills were rejected as indistinguishable. |
| Focus | A dark-grey outline with a gap, clearly different from the primary blue. No focus ring on search fields. |
| Controls | **One size everywhere**: 36 px high, 14 px text, same padding. Tabs and chips are separate pills, 8 px apart. Buttons never crowd each other. |
| Consistency | Same component type, same design. Section cards use 16 px padding, and tables, strips and option cards inside sit on that same 16 px line. Menus get 6 px inner padding and 36 px options. |
| Tables | Tables sit *inside* their white card. Rows are white strips on a grey band, so they don't blend into the background. Left and right insets match, and the scrollbar must not eat the right side (use `scrollbar-gutter: stable` inside the band). |
| Scrollbars | A thin rounded grey pill: no arrows, no track, darker on hover. |
| Overlays | **No blur** (backdrop-filter hurts performance). Dim with a plain dark tint at 55% or more; he asked for it darker. |
| Cursor | `pointer` on everything clickable; `not-allowed` on disabled controls. |
| Flows | No faint arrows between cards. Show a sequence as a **process rail with numbered stops**. |
| Chat/agent | A round bubble in the bottom-right corner: white with a blue icon, so it doesn't compete with the main button. Visible close ✕; Esc returns focus to the bubble. |
| AI tells | No sparkles ✨, gradients, glow, glassmorphism, emoji, centred hero, badge-above-heading or identical KPI-card grids. Recommendations are a plain label ("Suggestion: …") plus the reason. |
| Phone | Everything works at 390 px. Tables turn into inline rows; a table that must stay wide scrolls inside its own panel with the key column pinned. The menu closes after navigation. |

## Hard rules: content and UX

- **Action-first home**: what the user has to do or decide now, grouped by urgency, with an open-count. Don't open on a page of KPIs.
- **Every number shows its source and calculation** (an ⓘ popover). State the scope precisely and always give the unit.
- **Recommended option + alternatives.** Overriding the recommendation **requires a reason**. Log every decision (who, when, what, why) with undo.
- **Side panels, not modals.** The page you came from stays visible.
- **Drill down to the lowest useful level.**
- **Button labels say what happens** ("Send 12 reminders", not "Open" or "Details"). Show the consequence before acting.
- **Never approve a mixed batch in one click.** Risky items get checked one by one. Irreversible actions get a short, stoppable delay, then an honest sent / failed state with retry. Undo disappears once something is irreversible.
- **Read-only roles stay read-only everywhere**, the chat included.
- **No filler copy.** Cut descriptions that repeat what the screen already shows. A counter must say what it counts and why it matters; a bare "0 of 4" is random.
- **Locale done right**: the user's language and diacritics, a correct `lang`, local number parsing, and the value shown as the app read it. Colour and words ("under"/"over") follow the actual sign.

## Tokens (light; OKLCH)

```
canvas oklch(.972 .006 255)   surface #fff            ink oklch(.21 .015 262)
supporting-text oklch(.50 .018 260)                   field-edge oklch(.60 .02 258)
primary oklch(.49 .155 257)   on-primary oklch(.99 0 0)
selection-mark oklch(.43 .018 258)  selection-neutral oklch(.925 .009 258)
segment-track oklch(.935 .008 258)  row-hover oklch(.95 .006 255)
focus-ring oklch(.47 .025 258) 2px, offset 2px        radius .6rem base
success oklch(.52 .12 155)  warning oklch(.56 .12 70)  danger oklch(.55 .18 27)
```

## Before calling it done

- [ ] Screenshot at 1440 and 390: no borders, no shadows, nothing square, no black primary, one blue button per view.
- [ ] Could a non-technical user name the current page, the chosen option and the next action within 5 seconds?
- [ ] Every number traceable; every made-up value labelled.
- [ ] Every clickable element has the pointer cursor; no blur; no sideways page scroll.
- [ ] Change documented; the reply names what to share.
