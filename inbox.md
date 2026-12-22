# Inbox

Raw notes waiting to be folded into the playbooks. Jot here after each lesson; fold every 2–3 lessons **or when the course changes subject**, whichever comes first. Then clear what's been folded.

**Filter before folding:**

- **Principle**: true on any stack → goes in a playbook.
- **Mechanism**: how my stack does it (Postgres, Supabase, Next.js) → goes in a playbook's "specifics" section.
- **Project detail**: only true for one app → stays in that project's docs. Don't fold.

**Entry format:** `- [Lesson N] (principle | mechanism) The idea, in one or two sentences.`

---

## Waiting to fold

<!-- Lesson 14 notes go here. -->

## Folded

- **Lessons 12–13** (folded after Lesson 13):
  - `design-to-code.md`: **corrected** naming rule (the source of truth names things; tokens mirror Figma variable names), trace every token to its source, fix unbound values at the source, placeholder tokens need a removal condition, small tweaks change the design first, leftovers stay out of the PR, Tailwind v4 token mechanics (`--color-*` namespace, `globals.css` is the list, fixed values ignore the theme), `get_design_context` / `get_variable_defs`, remote server needs the frame link.
  - `working-with-agents.md`: scope limits on every generation, one correcting line per broken rule, never edit an ADR (fix the living file), a wrong doc is worse than none, state the rule and point to the list.
  - `git-workflow.md`: one PR, one change (`docs:` / `chore:` / `fix:` kept separate).
  - `README.md`: updated descriptions.

- **Lessons 9–11** (folded after Lesson 11):
  - `design-to-code.md` (new): route by how finished the design is, highest-fidelity source, generative-tool defaults and guardrail lines, design variables follow code tokens (corrected in the Lessons 12–13 fold), defined vs. bound, silent token gaps, generate then verify in a fresh chat, design-tool code as reference, interactions and a11y don't carry over, one source of truth, presentation components take props, Figma + Cursor specifics.
  - `git-workflow.md`: scope check with `diff --stat`, commit story, experiment branches from `main`, draft PRs as records, `git restore --source` to land a winner cleanly, closing superseded PRs with `#N`, `-D` for unmerged experiments, `ls-remote` and remote delete, Vercel previews per branch, "pull" vocabulary.
  - `working-with-agents.md`: guardrail vs. task lines, separate generating from verifying, measure before deciding, adopt tools via ADR (shadcn), MCP as new autonomy.
  - `README.md`: Design to Code row; updated descriptions.
- **Lessons 7–8** (folded after Lesson 8):
  - `data-layer-security.md`: app vs. owner, login vs. profile, impersonation and negative-case testing, advisor as smoke alarm, dashboard settings, test data vs. schema, GRANT vs. RLS gates, `using` / `with check`, `(select auth.uid())`, definer views and functions (revoke from `public, anon, authenticated`), signup trigger, `search_path`, anonymous sign-ins, types only on shape changes.
  - `git-workflow.md`: branch for every change, merge-method policy, never squash `test:`/`feat:` pairs, branch protection and required checks, stuck-CI status page.
  - `working-with-agents.md`: autonomy line, platform enforcement, skills without standing permission, `prepare-pr` pattern, handovers vs. living files.
  - `project-startup.md`: branch protection at scaffold time; login vs. profile with a signup trigger.
