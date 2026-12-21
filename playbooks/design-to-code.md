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

## Shared names: design variables follow code tokens

Design variables are the design version of a ubiquitous language (see [Domain & Glossary](./domain-and-glossary.md)). When a fill is bound to `primary` and the code has a `primary` token, the agent writes `bg-primary` and nothing gets lost. When the fill is a raw hex value, the agent has to guess, and guesses turn into drift (`p-[18px]`, `bg-[#2F5D50]`).

- **Code tokens come first; design variables copy their names.** The code is what ships.
- Keep the set small: semantic colors (`background`, `foreground`, `primary`, `muted`, `border`), the spacing scale, one radius.
- **Defined is not bound.** A variable can exist in the file without being applied to the layer. Read the frame: if it reports names instead of hex/px, it's bound.
- Component property names should match the data's field names, or the mapping should be written down.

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

## Specifics: Figma + Cursor

- **Install:** the remote Figma MCP server via the Cursor plugin (`/add-plugin figma`, then Connect → Allow access). No desktop app needed.
- **After installing any plugin, run `git status`.** Plugins can add rules or config files under `.cursor/`. Read them before you commit; a rule you didn't write still steers the agent.
- **Link one layer, not the file.** Select the frame → right-click → **Copy link to selection** (`Cmd L`). The `node-id` in the URL scopes the read to that layer.
- **Pick the most complete variant** for a first read, so you can check every field.
- **First read is read-only:** ask the agent to describe the frame and write no files. If the description matches, the connection works.
- **Create variables:** with nothing selected, open **Local variables** → create a collection → add Color / Number variables. Bind them from the variable icon next to a fill, or from the padding/gap fields in auto layout.
- Never paste access tokens or private links into chats or docs.
