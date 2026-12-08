---
name: iphone-duo-screen-production-in-figma
description: Adapt existing iPhone screens in Figma to iPhone Duo (cover + inner displays) by keeping the phone layout, deciding which screens go side by side, and reporting every change.
---

# iPhone Duo screen production for Figma

Turn existing iPhone screens (Figma frames or wireframes) into iPhone Duo frames, using the team's own components and tokens. Change the phone layout as little as you can. Use the bigger inner display to show one more level of hierarchy, not a stretched phone.

Sources: Apple HIG "Designing for iPhone Duo" (Sep 2026), "Preparing your app for iPhone Duo" (developer docs), the WebKit "Safari 27.1" post, and the "Safe Area Insets and Margins" section of Apple's iOS & iPadOS 27 Figma kit. The numbers in section 1 come from the kit's Duo templates.

---

## 1. Device facts

### Frame sizes: use the full screen, not the Safari viewport
Design frames are the **full display** in points. The sizes in the WebKit post (382×618, 669×902 and so on) are Safari's *web viewport*, the area left after the vertical bar or browser chrome is taken out. Use those only when the screen is a web page.

| Frame (name suffix) | Full frame | Content area | Bars |
|---|---|---|---|
| **Cover P** (default) | **466×678** | 382×678 (x 0–382) | **Vertical bar, 84pt wide, on the trailing edge** |
| Cover L (optional) | 678×466 | 594×466 (x 0–594) | Vertical bar, 84pt, trailing |
| **Inner P** (default) | **669×951** | 669×772 (y 84–856) | **Horizontal**: top toolbar 84pt, bottom tab bar area 95pt. The only state with horizontal bars |
| **Inner L** (default) | **951×669** | 867×669 (x 0–867) | Vertical bar, 84pt, trailing |
| Split window (optional, derived) | ~469×669 per app | ~385 wide | 84pt vertical bar on the window's **outer** edge (left app on the left, right app on the right) |

The Split window row is not in the kit. It is worked out from Safari's 385pt split viewport plus the 84pt bar, and 2×469 is about 951 with the divider. Treat it as approximate and say so in the report.

### Insets and margins (from the kit)
- **Layout margin: 20pt** on the leading edge in every state, and on **both** edges in Inner P. In vertical bar states, content ends at the 84pt bar (the bar is the trailing safe area inset), with no extra trailing margin.
- **Top 84pt toolbar strip** ("Toolbar - Top - iPhone Duo") runs across the top in every state. In bar states it holds only the **title** (text stays horizontal) at x 20, y 37, 22pt tall. In Inner P it also holds a leading slot (48×48, Back), a trailing button group (164×48) and the status bar (104×48) at the top right.
- **Inner P bottom**: 95pt safe area inset holding the floating tab bar ("Tab Bar", 409×95, centered).
- **Reserved regions**, where nothing may go:
  - Cover P: top 84×169 of the bar (camera and status). The outer camera is always visible and grows into the Dynamic Island for Live Activities.
  - Cover L: the camera moves to the **bottom** of the bar (punchout at y 400–442). The top of the bar holds only Overflow.
  - Inner P: top right 151×84 (status bar).
  - Inner L: top 84×119 of the bar.
- **Fold**: the center line of the inner display. It is a division only when the device is partly open, but still keep key controls and text off it. Use an even number of grid columns.
- **Inner camera**: hidden until it is on, and then the UI moves aside. Keep important content clear of where it sits.
- Safe areas are **uneven**. Apply each side separately and never mirror an inset.

### Vertical bar anatomy (84pt column, items 48pt wide at x 12)
From top to bottom:
1. Camera punchout 48×42 (Cover P only)
2. Status bar 48×86 ("Status bar - iPhone Duo")
3. Toolbar button group 48×164: up to 3 symbols, 36pt, on a 54pt pitch. Back or Close goes at the very top, then the main action (Done), then the other groups.
4. A gap
5. Tab bar 48×270 ("Tab Bar - iPhone Duo"), with tabs as symbols only and Search at the bottom.

In Cover L, the bar is shorter: Overflow (…) at the top, then the tab bar, then the camera at the bottom. Toolbar items that don't fit go into Overflow.

### Sheets (from the kit)
- Inset **8pt** from the screen edges, with corner radius following the display. The screen behind gets the kit's dimming "Overlay".
- **Cover P**: sheet 450 wide (466 − 16), sitting at the bottom. It has its own **vertical bar, 76pt** (Close, then Share), and a 76pt top strip with the grabber and title. The margin inside the sheet is 16pt.
- **Inner P**: sheet 653 wide (669 − 16) at the bottom. **Horizontal** toolbar, 76pt: Close or Button leading, title, Share trailing. 16pt margins on both sides.
- **Inner L**: sheet 653 wide, **centered on the full 951 width**, at the bottom, with a horizontal toolbar like Inner P. The screen behind keeps its vertical bar.
- Alerts, menus and sheets move away from the fold automatically.

### Behavior rules (Apple HIG)
- Treat the cover screen as compact width and the inner screen as regular width. Don't design separate layouts for every pose.
- Don't redesign the app when it resizes. Let the same layout expand. Keep the same functions and state on both displays.
- On the inner display, add **one** extra level of hierarchy only when the content calls for it. Mail is Apple's example: list or message on the cover screen, list and message side by side on the inner screen.
- Give every toolbar item a symbol **and** a title, because items with text only can't go in the vertical bar. Keep text buttons to a minimum. Put extra actions in the system Overflow (…) menu, and use the ellipsis only for overflow.
- When space runs short: on navigation screens, move toolbar items into Overflow and keep the tab bar. On task screens, shrink the tab bar and keep the toolbar.
- Keep pane controls next to their pane. In a list and detail layout, the list's controls sit in a horizontal bar at the top of the leading pane, and the detail's controls go in the trailing vertical bar.
- Hero and background images can run under the vertical bar. Interactive content stays inside the safe area.
- Immersive screens without bars, such as Calculator, camera or maps, can use the full width as long as they stay clear of the reserved regions.

---

## 2. Inputs to collect

1. **Source screens**: Figma URLs or node IDs, or attached wireframes.
2. **Design system**: the library or file with the team's components and variables.
3. **Duo reference file**: a file the user can **edit** that contains the kit's "Safe Area Insets and Margins" section, with the components `iPhone Duo/Vertical Bar/*` and `iPhone Duo/Sheets/*`. The Figma MCP can't read community files, so if the link is the community original, ask the user to duplicate it to their drafts or copy the section into their own file.
4. Optional: which extra frames they want (Cover L, Split window, partly folded check, keyboard-open versions), and whether to add bezel mockups.

If screens are missing, ask. If only the reference file is missing, use the numbers in section 1 and say so in the report.

---

## 3. Workflow

### Step 1: Set up
- Call `create_session` on the target file. Load the `figma-use` skill before any `use_figma` call. Also load `figma-generate-design`, since it discovers components and tokens.
- Run `get_metadata` on the reference section. Check that its templates still match section 1: frame sizes, the 84pt bar, the 20pt margin, the 84 top and 95 bottom insets, and the reserved regions. If the kit has changed, **the kit wins**. Use its numbers and note the difference in the report.
- Find the kit's system components to reuse as instances: `Toolbar - Top - iPhone Duo`, `Status bar - iPhone Duo`, `Tab Bar - iPhone Duo` (vertical), `Tab Bar` (horizontal, Inner P), `Button Group`, `Overflow`, `Back`, `Close`, `Share`, `Outer Display Lens`, and the `iPhone Duo` bezel. Also find the guide components: `Layout Margin: 20pt`, `Safe Area Inset`, `Reserved Region`.
- Search the design system (`search_design_system`, `get_variable_defs`) for the team's components, spacing and color tokens. Tab icons and toolbar symbols come from the team's icon set. The bar shells come from the kit, because they are system components, not new styles.

### Step 2: Classify every screen before building
Take a screenshot of each source screen and give it one pattern from the decision table (section 4). Write a plan table: screen, pattern, side-by-side pair (if any), frames to build, expected changes. If the user is around and there are more than about 6 screens, or any pairing is unclear, show the plan and wait for an OK. Otherwise build and list the choices in the report.

### Step 3: Build
For each screen, add a Figma **Section** named after the screen. Inside it, add one frame per state, named `<Screen> / Duo / Cover P 466×678`, `<Screen> / Duo / Inner P 669×951`, `<Screen> / Duo / Inner L 951×669`, plus optional frames.

Best starting point: **create an instance of the matching kit template** (`iPhone Duo/Vertical Bar/Outer - Portrait`, `Inner - Portrait`, `Inner - Landscape`, `Outer - Landscape`). Detach it only as far as needed to fill in your content, or rebuild its structure with the same kit sub-components, and hide the guide layers before handoff.

Build rules:
- **Copy, don't redraw.** Duplicate the phone frame's content into the content area. Keep instances, variants, text styles and variables. Don't detach the team's instances, and don't add new colors, type styles or effects.
- **Cover P / Cover L**: keep the phone layout as is, in the 382pt (or 594pt) content column starting at the 20pt leading margin. Move the phone's nav bar and tab bar into the vertical bar following the anatomy in section 1. The title goes in the top 84pt strip. Lists show more rows. Nothing stretches.
- **Inner P**: use the top 84 toolbar (Back leading, title, actions trailing) and the bottom 95 tab bar. Apply the section 4 pattern. Never let one text column or form run across the full width.
- **Inner L**: use the trailing vertical bar and the top title strip. Apply the section 4 pattern. In a two-pane layout, the leading pane keeps its own horizontal controls at the top of that pane.
- **Sheets**: rebuild them with the kit's sheet structure from section 1 (8pt inset, 16pt margins, vertical bar on Cover P, horizontal toolbar on inner frames, centered on Inner L). Never stretch a sheet across the full width without the inset.
- Use auto layout with **max width** on the content containers, centered in the content area, so frames resize the way the app will.
- Grids: use an even number of columns (2, 4, 6) on inner frames so nothing straddles the center.
- **Keyboard**: the kit section has no Duo keyboard. For screens with text fields, add a keyboard-open version using the team's or kit's iOS keyboard component at the frame width. The primary CTA must be fully visible above it. Mark the keyboard height as approximate in the report.

### Step 4: Check (every frame)
- [ ] Frame sizes are the full-screen sizes (466×678, 669×951, 951×669), not Safari viewport sizes.
- [ ] Only the team's components and tokens, plus kit system components. No new styles. No detached team instances unless reported.
- [ ] Bars match section 1 for that state. Cover L has the camera at the **bottom** of the bar.
- [ ] Nothing sits in a reserved region. The 20pt leading margin is respected, and Inner P has 20pt on both sides.
- [ ] Every toolbar item in a vertical bar has a symbol.
- [ ] Text and forms on inner frames stay within their max width (about 400pt for forms, about 600–680pt for long text).
- [ ] No key control or text line on the center line of inner frames. Grids have an even number of columns.
- [ ] Same functions on every frame: no action missing on the cover screen. Overflow is fine.
- [ ] The CTA can be reached with the keyboard open.
- [ ] Guide layers are hidden. Take a screenshot of each Section and compare it with the source phone screen. The layout should be recognizably the same.

### Step 5: Report back
Write a short table in chat with one row per screen: pattern, frames built, **what changed and why** (for example: "nav and tab bar moved to the 84pt trailing bar (cover)", "list and detail side by side (inner L)", "form capped at 400pt", "two panes: brand and form (inner L)", "3 toolbar items moved to Overflow (Cover L)"). Then list any missing components, values that differ from the kit, and pairings that need the user's decision. Link to each Section.

Optional: if the user asks for presentation mockups, put the finished frames into the kit's `iPhone Duo` bezel component on a separate "Presentation" page. In the templates, the bezel sits at offset −29/−27 for outer frames and −40/−40 for inner frames. Never put bezels in the working frames.

---

## 4. Deciding what goes side by side

The goal is the fewest changes. Check each screen against these rows in order and use the first match.

| # | The screen is… | Cover (382pt content) | Inner P (669 wide, 629 inside margins) | Inner L (867pt content) |
|---|---|---|---|---|
| 1 | **A list whose item opens a detail screen the user moves back and forth to** (inbox→message, chats→thread, contacts→contact, orders→order, settings→category, search results→item) | Phone layout, single pane | Single pane, capped width by default. List and detail side by side only if the list works at about 280–300pt and the detail at about 320pt or more | **List and detail side by side.** List ~320–360pt on the leading side, detail fills the rest up to the bar. The first item is selected, or the detail shows an empty state such as "Select a message" |
| 2 | **The detail screen of a pair from row 1** | Phone layout | Don't build it separately; it shows in the row 1 frame. Build it alone only if the app can open it directly, such as from a deep link | Same as Inner P |
| 3 | **A form or task**: login, sign-up, checkout, edit profile, create item | Phone layout. CTA above the keyboard | One column, **form capped at ~400pt and centered**, CTA right below the form | Same capped form, centered in the 867pt content area. For auth or onboarding **only**, two panes are allowed: existing brand image or illustration on the leading side, form on the trailing side. Use existing assets only |
| 4 | **Reading content**: article, detail page, terms | Phone layout | Text column capped at ~600–680pt, centered. Images can run wider, up to the full content width | Same cap. Hero image can run under the vertical bar |
| 5 | **A feed, grid or catalog** | Phone layout | Add columns (even number) rather than widening cards. Keep card size close to the phone size | Even number of columns. More rows and columns, same card size |
| 6 | **A dashboard or home made of cards** | Phone layout | Reflow cards into 2 columns | 2 or 4 columns. Keep the card order the same, reading left to right |
| 7 | **Immersive or visual**: camera, map, player, game, canvas | Full bleed, staying clear of the reserved regions | Full bleed. Floating controls stay off the center | Full bleed. Controls panel overlays one side (overlay arrangement) |
| 8 | **A modal or sheet** | Kit sheet: 450 wide, vertical bar 76 | Kit sheet: 653 wide, horizontal toolbar | Kit sheet: 653 wide, centered |
| 9 | **Onboarding or empty state** | Phone layout | Centered, capped at ~400–480pt | Same, or a row 3 style two-pane layout if a picture already exists |

Rules for pairing:
- Pair two screens only if the phone app already links them as parent and child. Never invent a new relationship or a new third pane.
- Pair one level at a time: list and detail. Never show three columns on Duo.
- When unsure (for example, the detail is a full task flow like checkout), **don't pair**. Use row 3 or 4 and list it under "needs decision".
- A tab bar is not a sidebar. Keep the tab bar. Only suggest a sidebar tab placement on the inner display if the user asks.

---

## 5. Prompt users can reuse

```
Adapt these screens to iPhone Duo using the iphone-duo-screen-production-in-figma skill.
Source: <Figma link(s)>   Design system: <library/file>   Duo reference: <editable file with the kit's Safe Area Insets and Margins section>
For each screen create: Cover P 466×678, Inner P 669×951, Inner L 951×669
(+ optional: Cover L 678×466, Split window, keyboard-open variants).
Reuse our components and tokens; use the kit's bar and sheet components for system chrome.
Keep the phone layout; pick side-by-side pairs with the decision table.
Cap forms ~400pt; keep the CTA above the keyboard.
End with a table of every screen whose layout changed, and why.
```
