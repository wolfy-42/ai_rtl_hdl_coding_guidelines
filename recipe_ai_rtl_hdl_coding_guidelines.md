# Recipe: RTL/HDL Coding Guidelines

Coding guidelines for SystemVerilog, Verilog and VHDL. The process rules of this project are in `rules.md`.
The rules have hierarchical numbers: `<section>.<rule>.<item>.<sub-item>` (rule 4.2, item 4.2.1). The names in the
examples (`timer_csr`, `video_dma`, `switch`, `system_clk`) are neutral placeholders.

Code supplied by a customer keeps the coding standard of that customer, and a customer requirement overrules these
guidelines.

The simulation rules and information are not in this file. They are kept in these repositories:

- AI recipe for generating and reviewing simulation code (testbenches, test cases, BFMs, scripts):
  <https://github.com/wolfy-42/rules_ai_ssve_simu>
- SIMU simulation framework, source code: <https://github.com/wolfy-42/simu-symphony>
- SIMU documentation (user guide, installation, features): <https://github.com/wolfy-42/simu-documentation>
- SSVE documentation (Simple SystemVerilog Verification Environment): <https://github.com/wolfy-42/ssve-documentation>

Sections 7 and 8 apply to synthesizable RTL only. For simulation code, the linked simulation rules take precedence over
any other guideline that differs.

The rules for reviewing an FPGA project are also kept in their own repository, with a review report template:
<https://github.com/wolfy-42/ai_fpga_review>

Sections:

1. File appearance and header
2. Code commenting
3. Code alignment
4. Modules, ports and interfaces
5. Parameters and variables
6. Instances
7. Flip-flops and combinational logic
8. FSM coding
9. Generate

---

## 1. File appearance and header

1.1. **New RTL is written in SystemVerilog (`.sv`), in a simple synthesizable style.** Verilog and VHDL are for existing
code and IP; the naming, clock and reset rules apply to them as far as the language allows.

1.2. **One module or one interface per file.** The file has the same name as the module or interface it holds, including
the case (`timer_core.sv` holds `timer_core`).
- 1.2.1. A module has at most 1000 lines of code.
- 1.2.2. VHDL: more than one architecture of an entity in the same file is allowed but discouraged.

1.3. **Every file starts with the file header**, between `//---` ruler lines. It has exactly one SPDX license line and
no other copyright or license text:
```systemverilog
//------------------------------------------------------------------------------
// SPDX-License-Identifier: <MIT or Apache-2.0>
// Project     : <project>
// Author      : <author>
// Created     : <yyyy-mm-dd>
// Description : <description>
// Updated     : <yyyy-mm-dd> / <author> - <change>
//------------------------------------------------------------------------------
```
- 1.3.1. License: `MIT` or `Apache-2.0`. The user decides which one; until then the line is marked TBD (rule 2.5):
  `// SPDX-License-Identifier: TBD (MIT or Apache-2.0, to be chosen by the user)`.
- 1.3.2. **All dates in the header have the format `yyyy-mm-dd`** (`2026-03-09`), never another order or a month name.
- 1.3.3. `Updated` has one line per change, `<yyyy-mm-dd> / <author> - <change>`. It names the functions that were
  changed.

1.4. **Every Verilog/SystemVerilog file with a module has `` `default_nettype none `` directly after the header and
`` `default_nettype wire `` as its last line.** `none` turns an undeclared name (for example a typo in a port
connection) into a compile error instead of a silent 1-bit wire. `wire` at the end restores the default, because the
directive carries over to every file compiled afterwards, and some vendor IP and legacy Verilog rely on implicit nets.
Files with only an interface or a package do not need it.

1.5. **Constants are parameters, not `` `define ``s.** This holds for the RTL and for the simulation code. `` `define ``
and the related directives (`` `ifdef ``) are discouraged and are used only to:
- 1.5.1. select the FPGA variant in a common code base;
- 1.5.2. switch debug functions or debug values on and off temporarily.

## 2. Code commenting

2.1. **Every port of every module has a comment.** It gives:
- 2.1.1. Function: what the port does and which clock domain it is in.
- 2.1.2. Values: the meaning of its values (active level, one-hot, one clock pulse, units, range, reset value, the fixed
  value of a tied-off port).
- 2.1.3. Size: the width as a calculation with the current parameter values (`16 x 12 = 192 bit`), or `1 bit`.

2.2. **An interface port gets one comment for the whole interface.** It starts with `manager:` or `subordinate:` and
gives the interface type and its parameter values. The signals are described in the interface file.

2.3. **Every declaration of a signal, a constant or a parameter has a trailing comment** that gives its purpose.

2.4. **Every group and every block has a heading comment** of at least one line, directly above it, that gives its
purpose:
- 2.4.1. Every group of ports and every group of declarations (rules 4.2 and 5.4). The heading of a port group also
  gives the clock domain.
- 2.4.2. Every `always` block (VHDL: process) and every block of combinational logic.
- 2.4.3. Every module: the `Description` of the file header (rule 1.3) is its heading comment.

2.5. **Anything undefined is marked TBD, never invented.** Leave a clearly marked placeholder comment that names what is
missing and where it will be defined, and ask for the definition:
```systemverilog
// TBD: meaning of the user bits, to be defined in the module specification
```

2.6. **Comments are written with `//`**, not as `/* */` blocks (VHDL: `--`). Add one wherever it helps to understand the
purpose or points out a critical issue. Code that is commented out has a comment that gives the reason.

2.7. **The `end` of a long block has the comment `// End <block>`** (`end // End fsm_counters`). When similar blocks are
nested, the comment includes the starting condition (`end // End for lane`).

## 3. Code alignment

3.1. **Indent with 4 spaces per level, never with tabs.** The body of every `if`, `for`, `while` and `case` is indented
one level, and so are the statements of each `case` branch.

3.2. **Align in columns within a group:** types, widths, names, initial values, port connections and trailing comments.

3.3. **A line of code has at most 120 characters.** A longer statement continues on the next line, aligned with the
matching condition or parameter of the line above:
```systemverilog
if ((current_state == sRECEIVE) &&
    ((beat_cnt <= pFIRST_BEAT) || (beat_cnt >= pLAST_BEAT)))
    beat_marked_pls <= 1'b1;
```

3.4. **One statement and one declaration per line.**

3.5. **`begin` is on its own line**, at the indent of the statement it opens (`if`, `else`, `for`, `always_ff`,
`always_comb`), never at the end of the statement line.

3.6. **`else` starts on its own line**, never `end else` on one line.

3.7. **No `begin` / `end` around a single statement.** Write the statement on the next line, indented. This also holds
when the single statement is itself an `if` or a `for` with one statement:
```systemverilog
// Comparison of every pixel with every level
always_comb
    for (int lane = 0; lane < pLANES_NUM; lane++)
        for (int level = 0; level < pLEVELS_NUM; level++)
            below_c[lane][level] = (pixels[lane] < levels[level]);
```
There are two exceptions, which always have `begin : <label>` and `end`, even around a single statement or instance:
- 3.7.1. Generate blocks (rules 9.1 and 9.2). Without a label the tool picks a name itself, and hierarchical paths
  become unclear.
- 3.7.2. The `always` blocks of an FSM (rule 8.3).

3.8. **Spaces and parentheses:**
- 3.8.1. One space before and after every operator (`count + 1'b1`, `a && b`), except in ranges and indexes
  (`[pCOUNT_WIDTH-1:0]`, `[instances+1]`).
- 3.8.2. No spaces on the inside of parentheses: `if (event_en)`, not `if ( event_en )`.
- 3.8.3. In a combined condition every comparison has its own parentheses: `if (event_en && (event_cnt >= pCOUNT_MAX))`.

## 4. Modules, ports and interfaces

### Modules

4.1. **Module, interface and file names** are lowercase words separated by underscores.
- 4.1.1. All modules, interfaces and files that belong to one general module start with its name as a common prefix
  (`timer_core`, `timer_csr`, `timer_csr_if`).
- 4.1.2. A module name does not contain the word `module`.

### Port order

4.2. **Ports are grouped by function, in this order**, each group with a heading comment that names the group and its
clock domain. A group with ports in several clock domains gets one heading per domain.
- 4.2.1. Clocks and resets
- 4.2.2. CSR / CPU interfaces
- 4.2.3. Subordinate data interfaces
- 4.2.4. Manager data interfaces
- 4.2.5. Plain inputs
- 4.2.6. Plain outputs
- 4.2.7. Bidirectional ports (`inout`)

```systemverilog
module timer_core #(
    parameter int pCOUNTER_WIDTH = 32                         // width of the counter value, in bits
) (
    // Clocks and resets: system_clk domain
    input  wire                       i_system_clk,           // clock of the module, rising edge used, 1 bit
    input  wire                       i_system_reset,         // synchronous to system_clk, active high, 1 bit

    // CSR / CPU interfaces: system_clk domain
    timer_csr_if.subordinate          s_timer_csr_if,         // subordinate: timer_csr_if, no parameters

    // Manager data interfaces: system_clk domain
    axis_if.manager                   m_timer_axis_if,        // manager: axis_if, pDATA_WIDTH = 32

    // Plain inputs: system_clk domain
    input  wire                       i_tick_pls,             // count enable, system_clk, one clock pulse, 1 bit

    // Plain outputs: system_clk domain
    output logic [pCOUNTER_WIDTH-1:0] o_timer_cnt             // counter value, system_clk, 0 after reset, 32 bit
);
```

### Port names

4.3. **Every input port starts with `i_`, every output port with `o_` and every bidirectional (`inout`) port with
`io_`** (`i_valid_pls`, `o_write_dat`, `io_i2c_sda`), including clocks and resets (`i_system_clk`, `i_system_reset`).
The only exceptions are interface ports, which start with `m_` / `s_` (rule 4.5), and AXI and vendor ports, which keep
their own names (rule 4.8). The prefixes are for ports only: an internal signal has none of them.

4.4. **Inputs are declared `input wire`** (`input wire [7:0] i_dat`), not `input logic`. Under
`` `default_nettype none ``, `input logic` can fail in synthesis because the net type is not given.

4.5. **Interface ports are named `<m|s>_<manager IP name>[_<to_cpu|from_cpu>][_<axi|axil|axis>][_csr]_if`.** The parts
in brackets are used only when they are relevant.
- 4.5.1. `m_` / `s_`: the module is the manager (drives the bus) or the subordinate (receives it).
- 4.5.2. Manager IP name: the IP or module that drives the bus. It is always present and is the same on both ends of the
  bus.
- 4.5.3. `from_cpu` / `to_cpu`: direction relative to the CPU, for a bus that carries CPU requests (`from_cpu`) or goes
  toward the CPU (`to_cpu`).
- 4.5.4. `axi` / `axil` / `axis`: AXI4 full, AXI4-Lite or AXI4-Stream.
- 4.5.5. `csr`: the bus or bundle belongs to a register block.
- 4.5.6. `_if`: always present.

Never use single-letter or role-only names (`s00`, `m`, `s_axil`).

| Port | Meaning |
| --- | --- |
| `m_video_dma_axis_if` | AXI4-Stream driven by the video DMA, on the DMA itself |
| `m_video_dma_axi_if` | AXI4 full bus driven by the video DMA, on the DMA itself |
| `s_switch_from_cpu_axil_if` | AXI4-Lite bus with CPU requests, driven by the switch |
| `s_switch_from_cpu_axil_csr_if` | the same, on a register block |
| `m_timer_csr_if` | CSR hardware bundle, on the register block side (rule 4.12) |

4.6. **Clocks are named `<name>_clk`**, lowercase. `<name>` is the function of the clock (`system_clk`). Only a generic
clock with no clear function is named by its frequency, with the prefix `freq_`, because an identifier cannot start with
a digit (`freq_100mhz_clk`). A clock port adds the prefix of rule 4.3 (`i_system_clk`).
- 4.6.1. In a frequency that is not a whole number of MHz, a small `p` stands for the decimal point: 148.5 MHz is
  `freq_148p5mhz_clk`.

4.7. **Resets are named `<name>_reset`**, lowercase and active high, with no polarity suffix. `<name>` is the same as in
the clock the reset is synchronous to (`system_clk` -> `system_reset`, `freq_100mhz_clk` -> `freq_100mhz_reset`).
- 4.7.1. A clock can have a second, separate reset for interconnect IP, released before the peripheral reset. It is
  named `<name>_interconnect_reset` (`system_interconnect_reset`); the plain `<name>_reset` is the peripheral reset.
- 4.7.2. A reset port adds the prefix of rule 4.3 (`i_system_reset`).

4.8. **AXI and vendor names take precedence on their own ports.** The clock and reset ports of an AXI bus keep the AXI
names (`aclk` / `aresetn`, `s_axil_aclk` / `s_axil_aresetn`). Ports of vendor IP, block designs, generated blocks and
existing modules keep the names they define, and so do the ports from whose names a block design tool infers the
interface. The design's own clock and reset nets always follow rules 4.6 and 4.7, even when an IP port drives them.

### Interfaces

4.9. **Every bus is grouped into a SystemVerilog interface wherever possible** (AXI4, AXI4-Lite, AXI4-Stream, memory
ports, parallel buses, stage-to-stage buses). Clocks and resets stay single signals on the module ports.

4.10. **An interface holds only signals and modports.** It has no clocking blocks, tasks, functions or modules.
- 4.10.1. The type name ends in `_if`. The AXI types are `axi_if` (AXI4 full), `axil_if` (AXI4-Lite) and `axis_if`
  (AXI4-Stream).
- 4.10.2. The modports are `manager` and `subordinate`, never `master` / `slave`.

4.11. **AXI signal names.**
- 4.11.1. Inside an interface: the AXI names in lowercase, with no prefix (`awaddr`, `wvalid`, `rready`).
- 4.11.2. Flat AXI ports (vendor IP, generated register blocks): `<s|m>_<axil|axi|axis>_<signal>` (`s_axil_awaddr`).
- 4.11.3. Internal signals that belong to an AXI bus also keep the AXI name, with the kind suffix of rule 5.2.3
  (register `tdata`, combinational `tready_c`), not the short suffixes of rule 5.2.2.

4.12. **CSR hardware signals are bundled in an interface.** Example: the wrapper `timer_csr` around a generated register
block.
- 4.12.1. **Name:** the interface type and its instance are both `<CSR wrapper module>_if`
  (`timer_csr_if timer_csr_if ();`). The port is `m_timer_csr_if` on the register block side and `s_timer_csr_if` on the
  hardware side.
- 4.12.2. **File:** `<CSR wrapper module>_if.sv`, in the same folder as the wrapper.
- 4.12.3. **Contents:** only two bundles: `to_cpu` (hardware -> registers, the generated `hwif_in`) and `from_cpu`
  (registers -> hardware, the generated `hwif_out`). Each is a packed struct typedef written in the interface,
  `<CSR wrapper module>_to_cpu_t` and `<CSR wrapper module>_from_cpu_t`.
- 4.12.4. **Fields:** one field per hardware signal of the register block, so that every register signal is visible in
  the interface file. The name is `<REGISTER>_<FIELD>_<property>`, with the register and field names spelled as in the
  register description (`hwif_out.CTRL.ENABLE.value` -> `CTRL_ENABLE_value`). When the field has the same name as the
  register, or the signal belongs to the register itself, the name is written once (`hwif_in.IRQ_RAW.IRQ_RAW.next` ->
  `IRQ_RAW_next`, `hwif_out.IRQ_PENDING.intr` -> `IRQ_PENDING_intr`).
- 4.12.5. **Modports:** `manager` is the CPU side, the register block; `subordinate` is the hardware side.
- 4.12.6. **Wrapper:** declares the generated structs as `hwif_in` / `hwif_out` and maps the bundle fields to them with
  one `assign` per signal. It has no hardware logic of its own.
- 4.12.7. **Parent:** instantiates the interface and holds the hardware logic that drives `to_cpu` and uses `from_cpu`,
  through intermediate signals assigned to or taken from the bundle fields.
- 4.12.8. Update the interface and the wrapper mapping whenever the hardware signals of the register description change.

```systemverilog
interface timer_csr_if;

    // Types
    typedef struct packed {
        logic UPTIME_incr;                    // increments the UPTIME register, one clock pulse, 1 bit
    } timer_csr_to_cpu_t;

    typedef struct packed {
        logic CTRL_ENABLE_value;              // timer enable, 1 = enabled, 0 after reset, 1 bit
    } timer_csr_from_cpu_t;

    // Signals
    timer_csr_to_cpu_t   to_cpu;              // hardware -> registers
    timer_csr_from_cpu_t from_cpu;            // registers -> hardware

    // Modports
    modport manager     (input  to_cpu, output from_cpu);    // register block side
    modport subordinate (output to_cpu, input  from_cpu);    // hardware side

endinterface
```

In the parent:
```systemverilog
// CSR hardware signals
assign timer_csr_if.to_cpu.UPTIME_incr = tick_pls;
assign timer_en_w                      = timer_csr_if.from_cpu.CTRL_ENABLE_value;
```

## 5. Parameters and variables

5.1. **Every parameter and `localparam` is a small `p` followed by the name in capital letters** with underscores
(`pPIXELS_NUM`, `pCOUNTER_WIDTH`). The `p` is never left out, also not on a parameter that is only passed down. Derived
constants are `localparam`s. In VHDL a constant starts with a small `c` and a generic with a small `g` (`cCLOCK_PERIOD`,
`gCOUNTER_WIDTH`).

5.2. **Variable names and block labels are lowercase words separated by underscores.** They have no hyphens and do not
start with a digit. Capital letters are used only in parameters (rule 5.1), FSM state names (rule 8.1), CSR bundle
fields (rule 4.12) and the names of functions and tasks (rule 5.3).
- 5.2.1. Write the words out (`pPIXEL_WIDTH`, not `pPIX_W`; `increment_c`, not `inc_c`). Only common short forms are
  used, such as `clk`, `axis`, `csr`, `sof`, `eof`, `err`, and the short suffixes below.
- 5.2.2. **Short suffixes.** When the last word of a name is one of these, it is always written in its short form. The
  other words stay written out (`write_dat`, `fifo_read_en`).

| Word | Suffix | Example |
| --- | --- | --- |
| Enable | `_en` | `timer_en` |
| Ready | `_rdy` | `sink_rdy` |
| Counter | `_cnt` | `beat_cnt` |
| Data | `_dat` | `write_dat` |
| Address | `_adr` | `write_adr` |
| Read | `_rd` | `fifo_rd` |
| Write | `_wr` | `fifo_wr` |
| Shift register | `_sh` | `serial_sh` |

- 5.2.3. **Kind suffixes.** They show the kind of signal:

| Kind | Suffix | Example |
| --- | --- | --- |
| Register | none (a shift register has `_sh`) | `write_dat` |
| Local combinational logic (gates, mux, adder, comparator) | `_c` | `write_dat_c` |
| Local wire (a plain copy, an instance output) | `_w` | `timer_en_w` |
| One-clock pulse | `_pls` or `_strb`, only one of them in a project (5.2.8) | `done_pls` or `done_strb` |
| Differential pair, positive / negative signal | `_p` / `_n` | `serial_dat_p` / `serial_dat_n` |
| Active-low signal | `_n` | `chip_select_n` |
| Delayed copy, by the number of clocks, also for one clock | `_dly1`, `_dly2`, ... | `valid_dly1` |
| Signal synchronized into another clock domain | `_sync` | `link_up_sync` |
| PLL lock | `_lock` | `system_pll_lock` |
| Type (`typedef`) | `_t` | `state_t` |

- 5.2.4. `_n` is the negative signal of a differential pair only when there is a matching `_p` signal; otherwise it
  marks an active-low signal. The design's own resets are active high and have no `_n` (rule 4.7).
- 5.2.5. When suffixes are combined, the short suffix comes first (`serial_dat_p`, `output_en_n`), and `_c` or `_w`
  comes last (`done_pls_c`, `chip_select_n_w`). The delay suffix comes after the suffixes of the original signal
  (`done_pls_dly1`).
- 5.2.6. The short suffixes do not apply to parameters, CSR bundle fields, and AXI and vendor names (`pCOUNT_MAX`,
  `CTRL_ENABLE_value`, `tready`).
- 5.2.7. A design can add further suffixes if they are documented and used consistently in the whole design.
- 5.2.8. **A one-clock pulse ends in `_pls` or in `_strb`. One project uses only one of the two, in all its files.** The
  choice is made once, at the start of the project; existing code keeps the suffix it already uses. The examples in
  this file use `_pls`. AXI names such as `wstrb` are byte strobes and are not affected (rule 4.8).
- 5.2.9. **The name of an error signal always starts with `err_`** (`err_watchdog_pls`, `err_overflow`). On a port it
  comes directly after the port prefix (`o_err_watchdog_pls`). AXI, vendor and CSR bundle names are not affected.
- 5.2.10. **Prefixes.** These are all the prefixes in use:

| Prefix | Kind of name | Example | Rule |
| --- | --- | --- | --- |
| `i_` / `o_` / `io_` | Input / output / bidirectional port | `i_valid_pls`, `o_write_dat`, `io_i2c_sda` | 4.3 |
| `m_` / `s_` | Interface port, manager / subordinate | `m_video_dma_axis_if` | 4.5 |
| `err_` | Error signal | `err_watchdog_pls` | 5.2.9 |
| `p` | Parameter and `localparam` (VHDL: `c` constant, `g` generic) | `pPIXELS_NUM` | 5.1 |
| `f` / `t` | Function / task | `fCalculateParity`, `tSendPacket` | 5.3 |
| `s` | FSM state | `sIDLE` | 8.1 |
| `generate_` | Label of a generate block | `generate_processing_instances` | 9.2 |

The port prefix always comes first (`o_err_watchdog_pls`).

5.3. **Function and task names are written in CamelCase, with a small `f` for a function and a small `t` for a task**
(`fCalculateParity`, `tSendPacket`), so that they cannot be confused with signals. They have no underscores where
CamelCase is enough, and no hyphens. A VHDL procedure also starts with `t`.

5.4. **Declarations are grouped by kind at the top of the module, in this order**, each group with a heading comment:
- 5.4.1. Localparams
- 5.4.2. Types (enum, struct)
- 5.4.3. Internal interfaces
- 5.4.4. Registers
- 5.4.5. Combinational signals (`_c`)
- 5.4.6. Wires (`_w`)
- 5.4.7. Functions and tasks

Inside a group the declarations are ordered by function or by the order in which the code uses them. The one exception
to the place: a signal that is used only inside a generate block is declared at the top of that block, so that every
copy has its own signal.

5.5. **Every signal declared in a module gets the initial value 0 on its declaration line**, so that registers without
reset also start at 0. The exception is a signal driven by a continuous `assign` or by an instance output, including
interface signals, which cannot have one.

```systemverilog
// Localparams
localparam int pCOUNT_WIDTH = $clog2(pCOUNT_MAX + 1);  // width of the event counter, in bits

// Internal interfaces
axil_if switch_from_cpu_axil_if ();                    // CPU requests from the switch to the registers

// Registers
logic [pCOUNT_WIDTH-1:0] event_cnt    = '0;            // number of events, 0 to pCOUNT_MAX
logic                    event_valid  = '0;            // event_cnt is valid, active high

// Combinational signals
logic [pCOUNT_WIDTH-1:0] count_sum_c  = '0;            // sum of the event counts

// Wires
logic                    timer_en_w;                   // timer enable from the CSR, active high
```

## 6. Instances

6.1. **A module instance is named after its module with the suffix `_inst<number>`**, counting from 1
(`timer_core_inst1`, `timer_core_inst2`). The number is also used when there is only one instance.
- 6.1.1. Instances of the same module that do different jobs also get a label with their purpose, before the suffix:
  `<module>_<purpose>_inst<number>` (`timer_core_data_inst1`, `timer_core_ctrl_inst1`).
- 6.1.2. Only a number distinguishes instances that are functional duplicates of each other.

6.2. **An internal interface instance has the same name as the port (rule 4.5), without `m_` / `s_`**
(`switch_from_cpu_axil_if`, `video_dma_axis_if`). It has no `_inst<number>` suffix. An array of buses is an array of
instances (`switch_from_cpu_axil_if[4]`).
```systemverilog
axis_if video_dma_axis_if ();  // pixel stream from the video DMA to the scaler

video_dma video_dma_inst1 (
    .i_system_clk        (system_clk),
    .i_system_reset      (system_reset),
    .m_video_dma_axis_if (video_dma_axis_if)
);

video_scaler video_scaler_inst1 (
    .i_system_clk        (system_clk),
    .i_system_reset      (system_reset),
    .s_video_dma_axis_if (video_dma_axis_if)
);
```

6.3. **Vendor library first.** Memories use the vendor macro library, and an AXI4 full subordinate uses a vendor IP;
neither is written by hand. Macros and IP have plain ports, so the module that instantiates them connects the interface
signals to those ports.

## 7. Flip-flops and combinational logic

7.1. **Registers are written in `always_ff`, one block per register group; combinational logic is written in
`always_comb`.** `initial` blocks are not used.
- 7.1.1. An `always` block holds one functional group only. All internal counters and signals of an FSM count as
  one group and stay together in block 3 (rule 8.3). The outputs of an FSM also count as one group (rule 8.6).
- 7.1.2. Clocked and combinational logic are never mixed in one block.

7.2. **Every register is clocked on the rising edge** (`always_ff @(posedge i_system_clk)`), never on the falling edge
or on both edges.

7.3. **The design does not generate, divide or gate clocks.** The clocks come in on the ports.

7.4. **Resets are synchronous and active high:** a register is reset on the clock edge while its reset is 1. There are
no asynchronous resets. Flip-flop set/reset pins are active high in common FPGA devices, so an active-low reset can cost
an inverter and prevent register packing into DSP and memory blocks.
- 7.4.1. AXI resets are active low by the standard (`aresetn`). They and other active-low vendor resets are inverted
  once, where they enter the design, into an active-high synchronous reset.

7.5. **Control registers are reset; pure datapath registers are not.**
- 7.5.1. Reset: FSM states and every other register not listed below.
- 7.5.2. Not reset: the registers of a datapath pipeline (data and the marks that travel with it) and registers that are
  always loaded or restarted before they are used. They start at 0 through their initial value (rule 5.5).

7.6. **The reset `if` stands alone; all functional logic goes inside its `else`.** Never chain `else if` onto the reset
branch. This is the only place where `else` is used.

7.7. **Avoid nested `if` and use no `else` chains in functional logic; the last assignment wins.** Write the default
assignment first (in a register, "keep the value" needs none), then separate `if` statements from the lowest to the
highest priority:
```systemverilog
// Event counter: counts from 0 to pCOUNT_MAX, then starts again
always_ff @(posedge i_system_clk)
    if (i_system_reset)
        event_cnt <= '0;
    else
    begin
        if (event_en)
            event_cnt <= event_cnt + 1'b1;
        if (event_en && (event_cnt >= pCOUNT_MAX))
            event_cnt <= '0;
    end
```
- 7.7.1. A nested `if` is to be avoided but is not forbidden: use it only where separate `if` statements would be less
  clear.
- 7.7.2. One level of `if` inside a `case` branch is normal and does not count as nested. Deeper levels, and a `case`
  inside a `case`, are to be avoided but are not forbidden. Several conditions in one branch are separate `if`
  statements, where the last one wins, with no `else`.
- 7.7.3. Reason, for FSMs: the TerosHDL plugin for VS Code does not generate a proper FSM diagram from nested `case` or
  nested `if` statements, so avoid them whenever possible.

7.8. **A counter is compared with `<`, `>`, `<=` or `>=`, alone or combined, but never with `==`.** If a counter ever
passes its limit, for example after a bit error or because the limit has changed, `==` misses it, and the logic waits
until the counter wraps around. The other comparisons still work.
- 7.8.1. The counter has reached its limit: `if (event_cnt >= pCOUNT_MAX)`.
- 7.8.2. The counter is still within its limit: `if (event_cnt <= pCOUNT_MAX)`, or below it:
  `if (event_cnt < pCOUNT_MAX)`.
- 7.8.3. The counter is in a range: `if ((event_cnt >= pWINDOW_START) && (event_cnt < pWINDOW_END))`.

## 8. FSM coding

8.1. **The states are a `typedef enum logic` type**, with the state signals `current_state` and `next_state`.
`next_state` is combinational but keeps its name without `_c`.
- 8.1.1. A state name is a small `s` followed by the name in capital letters with underscores (`sIDLE`, `sWAIT_READY`).

8.2. **A file has at most one FSM**, as a recommendation.

8.3. **An FSM is written as three or more separate `always` blocks, in this order:**

| Block | Type | Contents |
| --- | --- | --- |
| 0, only if needed | `always_comb` for pure combinational paths | One or a few blocks that condition the input signals, for example the `tready` propagation of an AXI4-Stream, or pass a whole stream through |
| 1 | `always_ff` | State register: `current_state <= next_state`, with reset |
| 2 | `always_comb` | Main `case` with the state transitions |
| 3 | `always_ff` | Internal counters and other internal signals only, no outputs |
| 4 and up | `always_ff` by default (rule 8.6) | Output products, preferably in one block or a few |

Every one of these blocks has `begin : <label>` and `end`, with a label that names its function and is unique in the
module (`fsm_state_register`, `fsm_next_state`).

8.4. **Block 2 holds state transitions only:** no counters, no other internal signals and no outputs.
- 8.4.1. The line `next_state = current_state;` always comes first, before the `case`. `next_state` is the only signal
  assigned in this block, so this line guarantees that there are no latches.
- 8.4.2. The `case` is a plain `case` and always has a `default` branch that goes to `sRESET`, so that unused state
  codes are covered.
- 8.4.3. High-priority transitions are coded after the `case` as separate `if` statements, so they win.
- 8.4.4. Avoid nested `case` and nested `if` statements, so that the FSM diagram is generated properly (rule 7.7).

8.5. **Block 3 holds internal signals only:** counters and other registers that are used only inside the module.
- 8.5.1. A signal that leaves the module is an output and is generated in the output blocks (rule 8.6), also when it is
  a counter.
- 8.5.2. Use as few counters as possible.

8.6. **Outputs are generated in their own blocks (4 and up), preferably all in one block**, or in a few blocks
but not many. They are normally written with `if` conditions; avoid `case` where possible.
- 8.6.1. Outputs are registered (`always_ff`) by default. A combinational output (`always_comb`) is used only where a
  protocol needs it in the same clock, for example `tready`, or where a stream is passed through without extra clocks
  (block 0).
- 8.6.2. Datapath outputs without reset (rule 7.5) have their own block, separate from the outputs with reset.
- 8.6.3. Inside an output block the signals are split into groups by function, for example stream, status and reset.
  Each group has a heading comment, and an empty line separates it from the next one. The reset branch lists the
  signals in the same order.

8.7. **Every FSM has a watchdog wherever possible**, so that it cannot hang in a state.
- 8.7.1. The watchdog counter is in the counters block (block 3). It is cleared on every state transition and while the
  FSM is in `sIDLE`; otherwise it counts.
- 8.7.2. It triggers when the FSM is not in `sIDLE` and has made no transition for 1 second. The count is calculated
  from a parameter with the clock frequency.
- 8.7.3. The trigger is a high-priority transition (rule 8.4) to the state `sERR_WATCHDOG`. It is coded last, so it wins
  over all other transitions.
- 8.7.4. From `sERR_WATCHDOG` the FSM goes to `sRESET` on the next clock, so that it recovers through the full reset
  sequence (rule 8.8). The error is reported by a registered one-clock output pulse (`o_err_watchdog_pls`), which the
  parent can store in a status or interrupt register.

8.8. **Every FSM starts with the reset states `sRESET` and `sRESET_POST`, 16 clocks each.** The macros of the AMD XPM
library need 16 clocks with the reset asserted and 16 clocks after it is deasserted before they can be used.
- 8.8.1. `sRESET` is the state after a reset, after `sERR_WATCHDOG` (rule 8.7) and after an abort that leaves broken
  data behind. The reset of the macros is asserted for 16 clocks.
- 8.8.2. `sRESET_POST` follows: the reset is deasserted and the macros are not used for 16 clocks. Then the FSM goes to
  `sIDLE`.
- 8.8.3. High-priority transitions such as an abort must not cut these two states short.
- 8.8.4. The 16 clocks can be counted with the watchdog counter, which is cleared on every transition (rule 8.5.2).

8.9. **Example of a complete FSM:** after the reset states it passes a fixed number of AXI4-Stream beats from its
subordinate to its manager interface, gives a done pulse, and drives the reset of the FIFO behind it. The stream goes
through combinational logic in both directions: `tdata`, `tvalid` and `tlast` forward, `tready` backward.
```systemverilog
//------------------------------------------------------------------------------
// SPDX-License-Identifier: <MIT or Apache-2.0>
// Project     : <project>
// Author      : <author>
// Created     : <yyyy-mm-dd>
// Description : <description>
// Updated     : <yyyy-mm-dd> / <author> - <change>
//------------------------------------------------------------------------------
`default_nettype none

module video_receiver #(
    parameter int pBEATS_NUM               = 16,          // number of beats to receive, 1 or more
    parameter int pSYSTEM_CLK_FREQUENCY_HZ = 100_000_000  // frequency of system_clk, in Hz, more than 16
) (
    // Clocks and resets: system_clk domain
    input  wire         i_system_clk,                 // clock of the module, rising edge used, 1 bit
    input  wire         i_system_reset,               // synchronous to system_clk, active high, 1 bit

    // Subordinate data interfaces: system_clk domain
    axis_if.subordinate s_video_dma_axis_if,          // subordinate: axis_if, pDATA_WIDTH = 32

    // Manager data interfaces: system_clk domain
    axis_if.manager     m_video_receiver_axis_if,     // manager: axis_if, pDATA_WIDTH = 32

    // Plain inputs: system_clk domain
    input  wire         i_start_pls,                  // starts a transfer, system_clk, one clock pulse, 1 bit
    input  wire         i_abort_pls,                  // aborts the transfer, system_clk, one clock pulse, 1 bit

    // Plain outputs: system_clk domain
    output logic        o_done_pls,                   // all beats received, system_clk, one clock pulse, 1 bit
    output logic        o_err_watchdog_pls,           // watchdog has triggered, system_clk, one clock pulse, 1 bit
    output logic        o_sink_reset                  // reset of the next stage FIFO, system_clk, active high, 1 bit
);

    // Localparams
    localparam int pBEAT_COUNT_WIDTH     = $clog2(pBEATS_NUM + 1);           // width of beat_cnt, in bits
    localparam int pRESET_COUNT_MAX      = 16 - 1;                           // 16 clocks
    localparam int pWATCHDOG_COUNT_MAX   = pSYSTEM_CLK_FREQUENCY_HZ - 1;     // 1 second
    localparam int pWATCHDOG_COUNT_WIDTH = $clog2(pWATCHDOG_COUNT_MAX + 1);  // width of watchdog_cnt, in bits

    // Types
    typedef enum logic [2:0] {  // FSM states
        sRESET,                 // reset of the next stage FIFO asserted, 16 clocks
        sRESET_POST,            // reset deasserted, FIFO not used, 16 clocks
        sIDLE,                  // waits for the start pulse
        sRECEIVE,               // receives the beats
        sDONE,                  // all beats received
        sERR_WATCHDOG           // no transition for 1 second
    } state_t;

    // Registers
    state_t                           current_state    = sRESET;  // current state of the FSM
    logic [pBEAT_COUNT_WIDTH-1:0]     beat_cnt         = '0;      // number of received beats
    logic [pWATCHDOG_COUNT_WIDTH-1:0] watchdog_cnt     = '0;      // clocks since the last transition
    logic                             done_pls         = '0;      // all beats received, one clock pulse
    logic                             err_watchdog_pls = '0;      // watchdog has triggered, one clock pulse
    logic                             sink_reset       = '0;      // reset of the next stage FIFO, active high

    // Combinational signals
    state_t                           next_state       = sRESET;  // next state of the FSM
    logic                             accepted_beat_c  = '0;      // a beat is accepted, active high

    // Block 0: the stream passes through while the FSM is in sRECEIVE
    always_comb
    begin : fsm_stream_pass_through
        // Forward: subordinate to manager
        m_video_receiver_axis_if.tdata  = s_video_dma_axis_if.tdata;
        m_video_receiver_axis_if.tlast  = s_video_dma_axis_if.tlast;
        m_video_receiver_axis_if.tvalid = (current_state == sRECEIVE) && s_video_dma_axis_if.tvalid;

        // Backward: manager to subordinate
        s_video_dma_axis_if.tready = (current_state == sRECEIVE) && m_video_receiver_axis_if.tready;

        // Accepted beat
        accepted_beat_c = (current_state == sRECEIVE) && s_video_dma_axis_if.tvalid && m_video_receiver_axis_if.tready;
    end

    // Block 1: state register
    always_ff @(posedge i_system_clk)
    begin : fsm_state_register
        if (i_system_reset)
            current_state <= sRESET;
        else
            current_state <= next_state;
    end

    // Block 2: state transitions only
    always_comb
    begin : fsm_next_state
        next_state = current_state;
        case (current_state)
            sRESET:
                if (watchdog_cnt >= pRESET_COUNT_MAX)
                    next_state = sRESET_POST;
            sRESET_POST:
                if (watchdog_cnt >= pRESET_COUNT_MAX)
                    next_state = sIDLE;
            sIDLE:
                if (i_start_pls)
                    next_state = sRECEIVE;
            sRECEIVE:
                if (accepted_beat_c && (beat_cnt >= pBEATS_NUM - 1))
                    next_state = sDONE;
            sDONE:
                next_state = sIDLE;
            sERR_WATCHDOG:
                next_state = sRESET;
            default:
                next_state = sRESET;
        endcase
        // High-priority transitions: an abort goes to sRESET, so the FIFO is reset and the broken packet is discarded
        if (i_abort_pls && (current_state == sRECEIVE))
            next_state = sRESET;
        if (watchdog_cnt >= pWATCHDOG_COUNT_MAX)
            next_state = sERR_WATCHDOG;
    end // End fsm_next_state

    // Block 3: internal-only counters and internal-only signals, no outputs
    always_ff @(posedge i_system_clk)
    begin : fsm_counters
        if (i_system_reset)
        begin
            beat_cnt     <= '0;
            watchdog_cnt <= '0;
        end
        else
        begin
            // Beat counter
            if (accepted_beat_c)
                beat_cnt <= beat_cnt + 1'b1;
            if (current_state == sIDLE)
                beat_cnt <= '0;
            // Watchdog counter: cleared in sIDLE and on every state transition, also counts the reset states
            watchdog_cnt <= watchdog_cnt + 1'b1;
            if ((current_state == sIDLE) || (next_state != current_state))
                watchdog_cnt <= '0;
        end
    end // End fsm_counters

    // Block 4: outputs
    always_ff @(posedge i_system_clk)
    begin : fsm_outputs
        if (i_system_reset)
        begin
            done_pls         <= 1'b0;
            err_watchdog_pls <= 1'b0;
            sink_reset       <= 1'b1;
        end
        else
        begin
            // Status: done pulse and watchdog error pulse
            done_pls <= 1'b0;
            if (current_state == sDONE)
                done_pls <= 1'b1;
            err_watchdog_pls <= 1'b0;
            if (current_state == sERR_WATCHDOG)
                err_watchdog_pls <= 1'b1;

            // Reset: FIFO reset, high for the whole of sRESET
            sink_reset <= 1'b0;
            if (next_state == sRESET)
                sink_reset <= 1'b1;
        end
    end // End fsm_outputs

    // Output ports
    assign o_done_pls         = done_pls;
    assign o_err_watchdog_pls = err_watchdog_pls;
    assign o_sink_reset       = sink_reset;

endmodule

`default_nettype wire
```

## 9. Generate

9.1. **Repeated stages are built with a `generate` loop**, never with hand-copied instances. The number of stages comes
from a parameter or from a `localparam` derived from it:
```systemverilog
// Localparams
localparam int pINSTANCES_NUM = pLEVELS_NUM / pLEVELS_PER_INSTANCE;  // number of instances

// Internal interfaces
axis_if processing_instance_axis_if [pINSTANCES_NUM+1] ();           // bus k: input of instance k, output of k - 1

// Chain of the processing instances
generate
    for (genvar instances = 0; instances < pINSTANCES_NUM; instances++)
    begin : generate_processing_instances
        processing_instance processing_instance_inst1 (
            .i_system_clk                  (system_clk),
            .i_system_reset                (system_reset),
            .s_processing_instance_axis_if (processing_instance_axis_if[instances]),
            .m_processing_instance_axis_if (processing_instance_axis_if[instances+1])
        );
    end
endgenerate
```
The loop variable (`genvar`) is declared inside the `for`, so it exists only in that loop. It is named after what it
counts (`instances`, `lane`), not `i` or `j`.

9.2. **Every generate block has a label that starts with `generate_`**, followed by a short name of the function it
implements (`generate_processing_instances`, `generate_output_register`). This applies to loops and to
conditional generate blocks.
