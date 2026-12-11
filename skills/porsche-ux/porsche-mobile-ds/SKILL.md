---
name: porsche-mobile-ds
description: "Rules and lookup routine for designing or reviewing mobile app screens with the Porsche App Design System (Figma-only library, not the web PDS). Use for any Porsche mobile/app UI work in Figma. Triggers: 'mobile design system', 'Porsche App Design System', 'app screen', 'iOS/Android screen', 'App Design System Komponenten', 'mobile Screen designen'."
---

# Porsche Mobile Design System

How to use the **Porsche App Design System** (Figma library) correctly through the Figma MCP.

> **This skill vs. web PDS:** The web Porsche Design System (PDS) has code components. The App Design System exists **only in Figma**: there is no Code Connect mapping, so components are identified by library search, names and descriptions. Never apply PDS web component names or tokens to mobile screens.

## When To Use

- Designing, extending, or reviewing a mobile app screen or flow.
- Any Figma MCP task whose target file uses the Porsche App Design System.
- Unsure whether a task is web or mobile: ask, then follow this skill for mobile and PDS for web.

## Source Of Truth

- **Figma file:** https://www.figma.com/design/rowTMNjv7ikwlpac1URw6L/Porsche-App-Design-System (file key `rowTMNjv7ikwlpac1URw6L`)
- **Libraries** (always scope `search_design_system` to these via `includeLibraryKeys`; never use the Apple or Material community kits):
  - Porsche App Design System: `lk-80a59bb77b1bc5e0341763d8982254ea7f283cb94b5fd7f40932da6efe1948b872a69528035ab9a3b2dd89a71f3edb90f8ebe647ad150d8a76a81cf208bdd5ea`
  - Porsche Paint Colors: `lk-890ee167b0af57f1b75c101a282f0c27f54b0c8cd26f0e7cad5e405f5682dc57f2ef15cffc573ebd7cd4856ead81d444c7943464528a2a1e48c3912c2932914a`
- If the file or library changes, re-run `get_libraries` and update this section.

## Hard Rules (from the library's "How to use" page)

1. **Instances only.** Build with library component instances; never detach and never redraw components with loose shapes.
2. **Variables only.** Bind color, spacing and radius to variables (Space Variables); no hardcoded values.
3. **Themes via variable modes.** Light/dark switching uses the library's theme modes, not duplicated frames with manual colors.
4. **Fluid text styles.** Use the library's fluid text styles for all type.
5. **Nothing from 🚫 Deprecated.** If a component only exists there, flag it and look for its replacement (check *New components*).
6. **200% text zoom.** Layouts must survive 200% text size; check this in reviews.
7. **Standard screen sizes.** Use the screen sizes defined in the library; test the smallest supported device.
8. **Missing component?** Do not invent one. Report it as a gap and suggest a change request via the library's feedback flow.

## Page Map

| Need | Page |
|------|------|
| Library rules, screen sizes, theme switching | How to use this library |
| Patterns and guidance | Design patterns |
| Colors, type, spacing, icons | Style elements, Icons |
| Base building blocks | App Essentials |
| Tabs, nav bars, filters | Navigation & Filtering |
| Toasts, banners, dialogs | Alerts & Notifications |
| Lists, cards | List items & Card Lists |
| Inputs, forms, controls | User input |
| Maps | Map items |
| Full-screen reference compositions | MPA Keyscreens |
| Newest components | New components |

## Procedure

1. **Check the system.** Confirm the target is mobile. If it is web, stop and use PDS.
2. **Start a session.** Call `create_session` once and pass its `sessionId` on every file-tool call.
3. **Find components.** `search_design_system` with the two library keys. Look at *MPA Keyscreens* and *Design patterns* for a similar existing screen before composing.
4. **Inspect.** `get_screenshot` of the closest reference; `get_metadata` for structure. `get_variable_defs` needs a layer **selected by the user** in Figma; ask for it when tokens are needed.
5. **Write (design tasks).** Load the `figma-use` skill, then build with `use_figma`: import components by key, bind variables, apply text styles. Build section by section and screenshot after each.
6. **Keep writes safe.** Edit only in a user-created Figma branch and only approved changes; follow `porsche-ux-figma-edit`.
7. **Review.** Report findings against the Hard Rules above, plus `porsche-di` for brand fit. Reviews are read-only.

## Output

- Design: a screen or flow in the user's branch, built only from library instances and variables, with a short list of any gaps found.
- Review: findings ordered by severity, each tied to a Hard Rule or a library page.

## Common Mistakes

- Searching without `includeLibraryKeys` and picking Apple/Material components.
- Using web PDS tokens or component names for app screens.
- Hardcoding hex/spacing because a variable was hard to find: search again or report a gap.
- Calling `get_variable_defs` without a user selection.
- Editing the main file instead of a branch.
