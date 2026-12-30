# Project Rules

All process rules for ai_rtl_hdl_coding_guidelines, as one list with hierarchical numbers. The RTL/HDL coding
guidelines themselves are in `recipe_ai_rtl_hdl_coding_guidelines.md`.

## 1. General

1.1. **Before changing any file, read its current contents first, and keep a copy of the old revision before applying changes.** Never edit blind or overwrite without a backup of what was there. For a git-tracked file, a committed state already serves as that backup; for anything else (uncommitted work, generated/scratch files), save a copy of the old version before modifying it.

1.2. **All process rules for this project are stored in `rules.md` as a numbered list; the RTL/HDL coding guidelines are stored in `recipe_ai_rtl_hdl_coding_guidelines.md` as their own numbered list.** Do not put rules elsewhere (README.md, CLAUDE.md, comments, etc.) — add new ones to the matching file, keep each file's numbering sequential. Both files use hierarchical numbers, `<section>.<rule>.<item>.<sub-item>` (1.1.1.1).

1.3. **Every conflict, open question, pending decision, or missing piece of information is tracked in `issues.md`**, numbered `ISU.<task>.<group>.<item>` as defined at the top of that file. When an issue is resolved, delete its entry entirely — do not just mark it done.

1.4. **Before a release of the guidelines (tag, push of a new version), ask the user to confirm `issues.md` has no remaining open issues.** Do not go ahead while issues are outstanding without explicit user confirmation to proceed anyway.

1.5. **Always re-read a file right before changing it, never rely on an earlier in-conversation read.** The user may edit files directly outside the AI interface (IDE, other tools) between turns; a stale in-context copy can silently overwrite those edits. This is in addition to rule 1.1 — re-read for freshness even if the file was already read earlier in the session.

1.6. **Save the current state to `current_state.md` whenever the interface has been idle for 15 minutes.** Do not wait for the next significant action: record the status, in-progress work, and notes for the next session so nothing is lost if the session ends or the context resets. Following rule 1.5, re-read `current_state.md` before updating it.

1.7. **Use as few Bash commands as possible.** Prefer the dedicated Read, Edit, Write and search tools for reading, changing and finding files. Use Bash only when no dedicated tool can do the job, and combine related steps into one command instead of running many small ones.

1.8. **Never assume — always ask.** When anything is unclear, ambiguous or not specified (intent, scope, names, paths, values, versions, behaviour, which option to pick), ask the user before acting instead of choosing a default. This includes details that go beyond what was literally asked. If the question cannot be answered right away, record it in `issues.md` (rule 1.3) and do not act on a guess.

1.9. **Git identity: use the project identity only for the commit, restore the original before the push.** Before every `git commit` (also `--amend`, rebase, tag and history rewrites), set the repo-local identity: `git config --local user.name "<project identity>"` and `git config --local user.email "<project identity>"`. The value of `<project identity>` is in `git_identity.local.md`, a local file that is never committed (it is in `.gitignore`). Right after the commit, and in any case before every `git push`, restore the original by removing the local override (`git config --local --unset user.name` and `git config --local --unset user.email`), so the global git identity applies again; the push is done with the original identity. Only the repo-local config is changed, never the global one. Never write the original name or email into a project file.

1.10. **Use a sub-agent for any task expected to take longer than about 10 seconds.** Hand it the goal, the files to look at and the constraints (these rules apply to its work too); the main session keeps the conversation with the user, makes no decision on the user's behalf and reports the sub-agent's result. Only actions that take less than about 10 seconds are done directly in the main session.

## 2. Project purpose and scope

2.1. **This project assembles the RTL/HDL coding guidelines in `recipe_ai_rtl_hdl_coding_guidelines.md`** (SystemVerilog, Verilog, VHDL), to be used by FPGA/ASIC design projects.

2.2. **The guidelines apply to the synthesizable RTL and also to the simulation environment** (testbenches, verification components, models), unless a guideline explicitly says it is for one of them only.

2.3. **Simulation rules and FPGA project review rules are not merged into this project; it only links to them.** The simulation framework, its AI recipe and the review rules are kept in their own files, given by the user. The files of this project only say where they are: each link with one line on what it covers. The five repository links in `README.md` and `recipe_ai_rtl_hdl_coding_guidelines.md` are approved by the user although their addresses contain a personal handle (rule 3.1); any other link with such a name needs a new approval. Do not copy, summarize or rewrite these rules here, and do not change existing guidelines because of them on a guess; record any question in `issues.md`.

## 3. Names

3.1. **No project, customer, company or personal names in the files of this project.** Guidelines, examples and all other files use neutral names (`timer_csr`, `video_dma`, `system_clk`) and placeholders (`<project>`, `<author>`). It is a rule for this project's own files only, not a coding guideline: it does not apply to the code that is generated or reviewed with the guidelines.
