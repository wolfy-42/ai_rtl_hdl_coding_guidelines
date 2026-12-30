# ai_rtl_hdl_coding_guidelines

RTL/HDL coding guidelines for FPGA/ASIC projects (SystemVerilog, Verilog, VHDL), assembled
with an AI assistant.

The guidelines apply to the synthesizable RTL and to the simulation environment
(testbenches, verification components, models).

## Simulation

The simulation rules and information are kept in their own repositories and are only linked here:

| Repository | Contents |
|---|---|
| <https://github.com/wolfy-42/rules_ai_ssve_simu> | AI recipe for generating and reviewing simulation code (testbenches, test cases, BFMs, scripts). |
| <https://github.com/wolfy-42/simu-symphony> | SIMU simulation framework, source code. |
| <https://github.com/wolfy-42/simu-documentation> | SIMU documentation: user guide, installation, features. |
| <https://github.com/wolfy-42/ssve-documentation> | Documentation of SSVE, the Simple SystemVerilog Verification Environment. |

## FPGA project review

The review rules are also kept in their own repository and are only linked here:

| Repository | Contents |
|---|---|
| <https://github.com/wolfy-42/ai_fpga_review> | Rules for AI-driven FPGA project reviews, with a review report template. |

## Files

| File | Contents |
|---|---|
| `recipe_ai_rtl_hdl_coding_guidelines.md` | The coding guidelines: nine sections with hierarchical numbers (section.rule.item). |
| `rules.md` | Process rules for working on this project, and its purpose and scope. |
| `issues.md` | Open questions, conflicts and pending decisions (`ISU.<task>.<group>.<item>`). |
| `current_state.md` | Current status and in-progress work. |
| `CLAUDE.md` | Instructions for the AI assistant. |
