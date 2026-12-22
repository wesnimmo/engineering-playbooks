# Design to Code Playbook

How a design becomes a component without losing information along the way, and how to check that it did.

## Pick the route by how finished the design is

| The design is… | Route | Why |
| --- | --- | --- |
| **Finished**: a frame with bound variables, auto layout, component properties | **Design file → coding agent (via MCP), directly** | The agent reads the real structure and already knows the repo's rules |
| **Rough**: a sketch, or you don't know how to present the data yet | **Generative UI tool (e.g. v0) to explore** | Fast, throwaway variations you can click through |
| **Already built**: a one-line tweak to an existing component | **Coding agent + the frame link** | Nothing new to explore |

Pick the route by how finished the design is, not by habit. A rule you wrote yourself is still a guess until you test it on a real component (see [Git Workflow](./git-workflow.md) for running the comparison).

## Use the highest-fidelity source you have

A screenshot is only a picture. It throws away exactly the parts a design system adds:

| The design file has | It becomes in code | From a screenshot | From the file via MCP |
| --- | --- | --- | --- |
| **Variables** (color, type, spacing) | Tokens | Lost; the tool guesses from pixels | Read by name (`primary`) |
| **Auto layout** | `flex`, `gap`, padding | Lost; spacing estimated | Read exactly |
| **Component properties** | Props | Lost; names invented | Read |

Turning structured data back into pixels so another tool can guess the structure again only loses information. Give the tool the structured source.

## Generative tools bring their own defaults

A generative UI tool doesn't know your repo. It starts from its own stack (v0 defaults to shadcn/ui and Tailwind) and **infers behavior from what it sees**, which is how a static card comes back with a click handler or a fetch nobody asked for.

So its prompt needs **guardrail lines**: "Tailwind only," "no imports except React," "static markup, no `'use client'`," "named export `X`." Each one closes a gap between the tool's defaults and your repo. A coding agent inside the repo already has those rules from `AGENTS.md` and rules files, which is why the direct route needs fewer of them (see [Working with AI Agents](./working-with-agents.md)).

## Shared names: the source of truth does the naming

Design variables are the design version of a ubiquitous language (see [Domain & Glossary](./domain-and-glossary.md)). When a fill is bound to `Surface/default` and the code has a `surface` token, the agent writes `bg-surface` and nothing gets lost. When the fill is a raw hex value, the agent has to guess, and guesses turn into drift (`p-[18px]`, `bg-[#2F5D50]`).

- **One vocabulary, one owner.** Decide which side is the source of truth, and let the other side copy its names. When the design file is the source of truth (a finished design system), **tokens mirror the variable names**: `Surface/default` → `surface`, `Surface/brand` → `surface-brand`. Then a person or agent can go from variable to class name without a lookup table.
- **Don't rename tokens to match an old doc.** If a doc's examples (`bg-primary`) don't match the real tokens, fix the doc.
- Keep the set small: semantic colors, the spacing scale, one radius, the font families.
- **Defined is not bound.** A variable can exist in the file without being applied to the layer. Read the frame: if it reports names instead of hex/px, it's bound.
- Component property names should match the data's field names, or the mapping should be written down.

## Trace every token to its source

After a generated component lands, check that every token it uses has a source. A short table is enough:

| Design variable | Token in code | Utility used |
| --- | --- | --- |
| `Surface/default` | `--color-surface` | `bg-surface` |
| none (status green) | `--color-available` | `text-available` |

Rows with **none** are tokens the agent invented. Each one needs a decision you make, not the agent:

- **A real design value with no variable: fix it at the source.** Create the variable in the design file, bind it, read the frame again, and rename the token to match. If you don't fix it yet, leave a comment on the token ("unbound in Figma") so the gap stays visible.
- **A placeholder (e.g. a gray box standing in for a photo): keep it, comment it, and record when it goes away** ("delete when real avatars arrive"). A temporary token with no removal condition never gets removed.

Read the variables with a read-only request: *"List the variables and styles used in this frame, with name and value. Do not edit any files."*

## Small tweaks: change the design first

For a change to an existing component, **edit the frame first, then ask the agent to make the code match**. If you change the code first, the next mismatch check reports a difference you created yourself, and the design file stops being the source of truth.

Keep the tweak small and scoped: one visual change, one file. Name the file in the prompt and add a scope limit ("Only edit `X`. If anything else should change, tell me and don't change it"). The mismatch check afterward should show your change resolved and nothing new. Older mismatches that remain are **leftovers**: note them and fix them in their own PR (see [Git Workflow](./git-workflow.md), "One PR, one change").

## Missing tokens fail silently

If generated code uses a class the project never defined (e.g. `font-display` with no display font configured), Tailwind just ignores it. The build passes, lint passes, type-check passes, and the component quietly looks different from the design. **Green checks don't cover design-token gaps.** Only a comparison against the frame catches them.

## Generate, then verify separately

Generating and verifying are separate jobs, even when the same tool can do both.

1. Build the component.
2. In a **fresh chat**, ask for a mismatch list against the frame: *"Compare `<file>` to this frame. Do not edit any files. List only spacing, type size, and color mismatches. Also flag hex values and arbitrary-value classes."*
3. **You** decide which mismatches to fix. Some are fine.

The fresh chat matters: the agent that wrote the file remembers its choices and will defend them. An agent that rewrites the file when you only asked for a list has skipped the check.

## Treat design-tool code output as a reference

The MCP connector can return code, often with absolute positioning and literal values. Use it as the **spec**, not the final file: repo conventions and tokens win.

Two things don't carry over and have to be asked for on purpose:

- **Interactions** (hover tooltips, prototype flows): mostly not in the static read. Link the hover state as its own frame or variant when you build it.
- **Accessibility**: keyboard access, focus, and ARIA for interactive pieces are code work. This is where a primitives library (e.g. Radix, via shadcn) earns its place.

## Keep one source of truth

- **Don't copy a frame into a new file to share it.** A copy goes stale the moment the original changes. Link the specific layer instead.
- **When an exploration in a generative tool wins, put it back into the design file before building it.** Otherwise the design lives in two places. Tiny tweaks can skip this; write that exception down.

## Presentation components take props

A component that only draws (a card, a badge) gets its data as **props** and makes no data calls. Sample values come from the parent while the markup settles; wiring real data is a separate step after the markup is stable. A path-scoped rule (e.g. one applying to `components/ui/**`) can enforce this.

## Specifics: tokens in Tailwind v4

- A **design token** is a named design value used by name instead of by number. In Figma it's a variable; in a Tailwind v4 repo it's a theme variable inside `@theme` in `app/globals.css`.
- **The namespace creates the utilities.** `--color-surface-brand: #4e12be` is the whole reason `bg-surface-brand`, `text-surface-brand`, and `border-surface-brand` work. Any name inside `--color-*` is allowed. Fonts use `--font-*` (`--font-display` → `font-display`).
- **`globals.css` is the list.** Don't copy the token list into `AGENTS.md`; state the rule and the naming convention there and point to the file.
- **Fixed values don't follow the theme.** A token with a literal value stays the same in light and dark mode. If the design has light and dark versions, that's a job for design-file modes plus mode-aware tokens.

## Specifics: Figma + Cursor

- **Install:** the remote Figma MCP server via the Cursor plugin (`/add-plugin figma`, then Connect → Allow access). No desktop app needed.
- **After installing any plugin, run `git status`.** Plugins can add rules or config files under `.cursor/`. Read them before you commit; a rule you didn't write still steers the agent.
- **Link one layer, not the file.** Select the frame → right-click → **Copy link to selection** (`Cmd L`). The `node-id` in the URL scopes the read to that layer.
- **Pick the most complete variant** for a first read, so you can check every field.
- **First read is read-only:** ask the agent to describe the frame and write no files. If the description matches, the connection works.
- **The remote server needs the link in the prompt.** Prompting from "my current selection" only works with the desktop server.
- **Two tools to know:** `get_design_context` is the main design-to-code read; `get_variable_defs` lists the variables (color, spacing, type) a selection uses, which is how you fill the trace table.
- **Selecting a layer inside a group:** keep clicking into the group (or double-click) until the layer itself is selected before you change its size.
- **Create variables:** with nothing selected, open **Local variables** → create a collection → add Color / Number variables. Bind them from the variable icon next to a fill, or from the padding/gap fields in auto layout.
- Never paste access tokens or private links into chats or docs.
