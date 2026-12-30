# Current State

Update this file after every significant interaction so the next session can
pick up context without re-deriving it. Read it first at the start of a
session.

## Last updated
2026-12-29

## Branch
Local git repository, no remote. Nothing has been pushed.

## Status
- `recipe_ai_rtl_hdl_coding_guidelines.md`: 59 guidelines in nine sections.
- Decisions by the user:
  - 1.3: one SPDX line in the header (MIT or Apache-2.0, chosen by the user), no other
    copyright or license text.
  - 3.3: 120 characters per line. 3.8: no spaces inside parentheses.
  - 4.3: no `v_` prefix for vectors.
  - 4.12: CSR bundle fields keep their capitals.
  - 5.2: registers have no suffix, except `_sh`; short suffixes `_en`, `_rdy`, `_cnt`, `_dat`,
    `_adr`, `_rd`, `_wr` are required; delays are `_dly1`, `_dly2`.
  - 5.3: functions `fCamelCase`, tasks `tCamelCase`.
  - 5.4: declarations by kind, then by function or order of use; signals used only in a generate
    block are declared in it; functions and tasks come last.
  - 6.1: `<module>[_<purpose>]_inst<number>`.
  - 8.4, 8.7: the watchdog stays the only FSM recovery mechanism.
- Earlier decisions that are easy to question again: 7.5 (datapath pipeline registers, valid bits
  included, have no reset), 7.7 (nested `if` / `case` avoided, not forbidden), 8.8 (fixed 16 + 16
  reset clocks, no waiting for the FIFO busy signals).
- The git identity value moved from `rules.md` rule 1.9 to `git_identity.local.md` (not committed).

## In-progress work
- Simulation and FPGA project review rules are only linked, never merged (`rules.md` rule 2.3). The five links are in
  `README.md` and in the introduction of the recipe. The user approved them although they contain
  the git handle, but rejected a general exception to rule 3.1: ask before adding any other link
  that contains such a name.
- `issues.md` has no open issues.
- Decided: in the FSM example an abort goes to `sRESET`, which discards the broken packet (8.8.1).
- Decided: FSM outputs are preferably in one block, or a few, split into groups by function (8.6).
- Decided: counters are compared with `<`, `>`, `<=`, `>=`, never with `==` (7.8).
- Decided: signals of an AXI bus keep the AXI names also inside a module (4.11.3); the FSM example has
  one AXI4-Stream subordinate and one manager, passed through combinationally in block 0.
- Decided: error signals start with `err_`, after the port prefix (5.2.9).
- Decided: clocks `<name>_clk` and resets `<name>_reset` (4.6, 4.7). The form `clk_<name>` / `reset_<name>` was tried
  and the user switched back.
- Decided: a one-clock pulse ends in `_pls` or `_strb`, only one of them in a project (5.2.8).
- Decided: hierarchical numbers (section.rule.item.sub-item) in the recipe and in `rules.md`; the
  old running numbers 1-58 and 1-15 are gone.
- Decided: all dates in the file header are `yyyy-mm-dd` (guideline 1.3).
- Decided: all internal counters and signals of an FSM stay in one block, block 3; counters that leave the
  module belong to the output blocks (7.1, 8.5).
- Decided: sections 7 and 8 of the recipe are for synthesizable RTL only, and the linked simulation
  rules take precedence for simulation code (recipe introduction).

## Notes for next session
- When new input conflicts with the guidelines, the guidelines take precedence, but the user
  confirms every conflict one by one.
- Never change older rule files in other projects.
- The SystemVerilog examples have not been compiled; the user decided to skip that check.
