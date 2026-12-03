<h1 align="center">rtlq</h1>

<p align="center">
  <b>Critical-path estimation for RTL in seconds, without synthesis</b><br>
  Early timing-quality check for LLM-generated RTL, built on ASIC standard-cell models, STA and an LLM reasoning layer
</p>

<p align="center">
  <a href="https://github.com/mrDonf/RTL_Quality/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/mrDonf/RTL_Quality/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="Python" src="https://img.shields.io/badge/python-3.9%2B-blue">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey">
  <img alt="Target" src="https://img.shields.io/badge/target-ASIC%20standard%20cells-success">
</p>

---

## Contents

1. [Overview](#1-overview)
2. [Features](#2-features)
3. [How it works](#3-how-it-works)
4. [Installation](#4-installation)
5. [Quick start](#5-quick-start)
6. [Usage](#6-usage)
7. [Measured accuracy](#7-measured-accuracy)
8. [Limitations](#8-limitations)
9. [Source layout](#9-source-layout)
10. [Development and testing](#10-development-and-testing)
11. [References](#11-references)

A step-by-step description of the flow, with diagrams, is in **[docs/flow.md](docs/flow.md)**.

---

## 1. Overview

LLMs write RTL quickly. Finding out **what clock frequency that RTL can reach** usually means
synthesising it against a cell library and running STA. That step takes minutes to hours per
candidate, which is too slow when you want to compare dozens of LLM-generated alternatives.

`rtlq` answers the question **before synthesis**:

* **which timing path is the longest** (startpoint → endpoint, operator by operator, with
  `file:line` locations in the RTL);
* **how long it is**: minimum clock period, Fmax, slack, and WNS/TNS against a clock constraint;
* **which RTL lines sit on the critical path**: slack is annotated on every source line.

A small design takes under a second. A DDR4 controller of more than 460 thousand cells takes
about 30 seconds.

The tool combines two parts:

| Part | Role |
|---|---|
| **Deterministic engine** (software and scripts) | A Yosys front-end that only parses and elaborates the RTL, with **no** mapping onto a cell library. A bit-accurate timing graph. Operator delay models built from the **ASIC standard-cell delays** of a technology you supply. A complete STA. The engine computes every number. |
| **LLM reasoning layer** (Claude) | Reads the RTL and the critical paths and adds what structural analysis cannot know: functional false and multicycle paths, places where the model is likely to be wrong, optimisation ideas, and RTL quality issues. The LLM's claims are **checked, quantified and kept advisory**: vague ones are rejected, the others are measured by a what-if STA run, and none of them changes the estimate until a human accepts it. Rewrites proposed by the LLM are accepted only after an **equivalence proof** ("the LLM proposes, the tool checks"). |

> **ASIC models only.** The engine and the LLM prompts reason exclusively with standard cells (INV,
> NAND/NOR, AOI/OAI, XOR, MUX, full adder, DFF) and with arithmetic architectures built from them
> (parallel-prefix adders, Booth/Wallace multipliers). LUTs, carry chains, DSP blocks and other FPGA
> structures are never used as a reference for timing, for reasoning or for logic synthesis.

## 2. Features

* **Input:** Verilog-2005 and full SystemVerilog (packages, structs, interfaces, `unique case`, ...)
  through yosys-slang; simulator-style file lists (`-f`/`-F`, `-v`, `-y`, `+incdir+`, `+define+`,
  `$VAR`); multi-file, multi-module designs; undefined modules as black boxes.
* **Timing:** minimum period and Fmax, top-K paths (one per endpoint), WNS/TNS, multiple clocks
  with their own periods (gated / inverted / divided clocks traced to their root clock) and a CDC
  path report, black-box (macro / SRAM / IP) boundaries, combinational-loop detection, input/output
  delay constraints.
* **Timing exceptions:** false paths, multicycle paths, and disabling timing through cells or through
  a `file:line`, given on the command line or in a YAML file; bit-accurate signal patterns
  (`acc[3]`, `acc[15:8]`, `{a,b}`), all rules applied together as in SDC.
* **Technologies:** NanGate45 and Sky130 HD built in (extracted from Liberty), plus `unit`
  (FO4-normalised). `rtlq techgen` builds a technology file from any `.lib`, and every cell delay can
  be overridden.
* **Calibration:** `rtlq calibrate` fits 6 physically meaningful factors to your own synthesis
  results and reports the leave-one-out error.
* **Reports:** text, JSON (for scripts and pipelines), and HTML with the source coloured by slack.
* **Batch ranking:** `rtlq batch` analyses many RTL candidates in parallel and ranks them (timing pass@k).
* **LLM:** a review whose exception claims are checked and kept advisory (`analyze --llm`), an RTL
  optimisation loop that accepts a rewrite only with a formal (SAT) equivalence proof (`optimize`),
  and prompt/context export for any LLM or agent (`context`).
* **Resources:** uses **at most 4 CPUs** by default (affinity mask, inherited by Yosys and the workers).
* **Easy to install:** only Python is needed. Yosys and the SystemVerilog front-end ship as a
  WebAssembly wheel that behaves the same on Linux, macOS and Windows.

## 3. How it works

### 3.1 Pipeline

<p align="center"><img src="docs/img/overview.svg" alt="rtlq flow: RTL sources, Yosys front-end, WORD and SOG netlists, timing graph, STA, calibration and ensemble, reports, quality gate and LLM layer" width="760"></p>

One Yosys run reads and elaborates the RTL (no mapping onto a cell library) and produces two
netlists: **WORD** (word-level operators) and **SOG** (bit-level gates). Each one becomes a
bit-accurate timing graph with ASIC delay models and goes through a full STA; a calibrated ensemble
combines the two into the minimum period, Fmax and slack of every clock. The optional LLM layer
works on top of that result. [docs/flow.md](docs/flow.md) describes every step with its own
diagram (front-end, STA, estimate, LLM review, rewrite loop, equivalence check).

### 3.2 Step 1: Front-end (Yosys, no cell library)

Yosys is used only to **understand the RTL**. It parses the code, elaborates parameters, flattens
the hierarchy, folds constants, extracts FSMs, reduces bit widths, and merges add/multiply trees into
`$macc` cells (like the datapath-extraction step of commercial synthesis tools). There is no
technology mapping, so the front-end takes about a second on a small design. `.sv` files go
through `read_slang` automatically (yosys-slang, full IEEE 1800 support). Both representations come
out of **a single Yosys run** (`design -save` / `-load`).

### 3.3 Step 2: Two complementary representations

* **WORD:** every RTL operator keeps its meaning (a 32-bit adder is one node), so the engine can apply
  the architecture a timing-driven synthesis run would choose (prefix adder, Booth multiplier, ...).
* **SOG:** the same design broken down into bit-level logic gates, following MasterRTL. It captures
  logic structure that the operator level cannot see.

The two results are cross-checked (`agreement: good / fair / poor`), and the report warns when they
disagree strongly.

### 3.4 Step 3: Timing graph and ASIC delay models

Dependencies are tracked **per bit** (bit *i* of an adder depends only on bits ≤ *i*). This handles
word-level "false loops" that are common in LLM code, such as `assign c[7:1] = g | p & c[6:0]`.
Every delay is a combination of the **cell delays** in the technology file:

| RTL construct | Model (emulating timing-driven synthesis) |
|---|---|
| `+`, `-`, comparisons | Parallel-prefix adder: `t(i) = PG + ⌈log2(i+1)⌉·t_AOI/OAI + XOR`. With a constant operand, constants are propagated through each run of bits (`x+1` becomes a prefix AND, `63-x` reduces to an inverter). |
| `*`, MAC (`a*b + c + ...`) | Radix-4 Booth encoding, a Wallace/Dadda CSA compression tree, then a prefix CPA. Constant multiplication uses CSD shift-and-add. |
| `/`, `%` | Restoring array divider (n add/subtract stages). |
| AND/OR/XOR trees, reductions | Trees balanced on **arrival time** (Huffman), so late-arriving signals are placed near the root. |
| if/else-if, `case`, `for` loops | Priority mux chains are restructured into AND-OR form. Muxes with constant data inputs collapse to per-bit AND/OR gates. Degenerate muxes (A==B, A/~A) become a wire or an XOR. |
| General logic | AIG view: inverters are absorbed (De Morgan), the absorption law `p \| (q & ~p) = p \| q` is applied in both polarities, AND-OR pairs merge into AOI/OAI complex gates, and low-fan-out prefix logic is duplicated. |
| Shifts | Barrel shifter with log2(n) mux levels. Shifting constant data (`1 << addr`) is modelled as a decoder. |
| Fan-out | Linear load delay, plus a buffer tree for large fan-out (inspired by logical effort). The load includes pins inside word-level operators (the select of a 32-bit mux drives 32 gates). |
| Flip-flops | clk→Q and setup, plus the enable mux and the synchronous-reset gate when present. |
| Memories | Flip-flop array, or an SRAM macro above a size threshold (`memory.sram_min_bits`). |
| Black boxes | Instances of modules without a body (SRAM / IP macros, `--ignore-unknown-modules`): every input bit is an endpoint (setup) and every output bit a startpoint (clock-to-output), on the clock of the macro's clock pin. Values per module under `blackbox:` in the technology file. |

### 3.5 Step 4: Static timing analysis

* Topological ordering (Kahn). Combinational loops are found with Tarjan's SCC algorithm, broken,
  and reported.
* Arrival and required times are propagated and slack is computed for every node. Each endpoint
  (grouped by signal name, or per bit with `--all-bits`) keeps one path, and the top K are reported.
* Multiple clocks: every FF belongs to the domain of its **root clock**. A clock that goes through
  gating, inverting, buffering or muxing cells (`gclk = clk & en`, latch-based clock gates, `~clk`)
  stays in the domain of `clk` (an inversion becomes a falling-edge capture), and a clock divided by
  a flip-flop is timed against its source clock over one source cycle (conservative). Paths between
  truly different clocks are reported separately (CDC) and are not timed; endpoints reached only
  that way are counted in the report header. Each clock can have its own period.
* Exceptions are applied together: every (startpoint, endpoint) pair is classified by all the rules
  that cover it. A false path always removes the pair; a multicycle-N path gets N periods (the most
  specific rule wins, as in SDC). The minimum period accounts for it: an N-cycle path needs
  `(arrival + setup) / N`.
* Each RTL line gets the worst slack of the cells generated from it, following RTL-Timer's idea of
  annotating slack on the source. The annotation is computed per exception class and per launching
  clock, so a false, multicycle or cross-domain path never colours a line with a slack it does not have.

### 3.6 Step 5: Calibration and ensemble

Each representation has 6 factors, one per **delay class** (`logic`, `xor`, `arith`, `mult`, `mux`,
`seq`). The final value is a weighted geometric mean of the two representations:

```
T = exp( w·ln T_word + (1 − w)·ln T_sog )
```

The factors and `w` are fitted with Nelder–Mead on the log error, with a ridge term pulling them
towards 1.0, and the **leave-one-out** error is reported. About 20–30 synthesised designs are
enough. This replaces the black-box ML models of MasterRTL/RTL-Timer with a few explainable
parameters. The built-in technology files ship with a calibration (fitted on the 31 designs of
`examples/bench`), and the report prints the matching **expected error**.

### 3.7 Step 6: LLM reasoning layer

| Command | Flow |
|---|---|
| `rtlq analyze --llm` | The engine builds a context: a summary, the top-K paths as operator tables with `file:line`, and the line-numbered RTL with **comments removed** (a comment is not evidence, and a generated candidate could otherwise argue its own case); the system prompt marks the source as untrusted data. Claude answers against a JSON schema (structured output) with a verdict per path (real / false / multicycle), model caveats, optimisation proposals and quality issues. A false / multicycle verdict is only a **proposal**: it is rejected when its confidence is below 0.8, when it uses a wildcard, or when its signals are not that path's own start and end. The remaining ones are **quantified** by a what-if STA run on the same netlists, with the same calibration and on top of your own exceptions, and flagged when they cut the minimum period by more than 25%. They never change the estimate, the slack check (`--fail-on-violation`) or a ranking: the STA can measure what a false path would remove, not prove that it is false, so a human reviews them (`--llm-exceptions-out` writes them as an exceptions YAML) and passes the accepted ones with `--exceptions`. Any numeric adjustment from the caveats is capped at ±30% and also advisory. |
| `rtlq optimize` | Claude rewrites the RTL while keeping the module and its ports. A candidate is accepted only if it (1) keeps the port list, (2) follows the latency policy (a declared latency change without `--allow-latency-change` is rejected), (3) elaborates and still has timed paths, (4) improves the best estimate by at least `--min-gain` (5%), and (5) passes an **equivalence check with Yosys**: structural induction (`equiv_induct`, with a bounded base case over every paired signal), a SAT bounded model check of the outputs from reset (with a counterexample when they differ), and temporal induction. With a latency change the original outputs are delayed by the declared number of cycles before the comparison. The check is **fail-closed**: a candidate that cannot be proven (unbounded or bounded) is rejected; `--verify sim` also accepts a random simulation (Icarus Verilog) when the formal check is inconclusive. The reason of every rejection, including the counterexample, is given back to the LLM in the next round. |
| `rtlq context` | Exports the context as Markdown (`--with-prompt` adds the instructions and the answer schema) for use with any LLM or agent, without an API key. |

All prompts live in [`rtlq/prompts/`](rtlq/prompts/) (system prompts, user prompts, JSON schemas)
and can be replaced through `RTLQ_PROMPTS_DIR`. See [`rtlq/prompts/README.md`](rtlq/prompts/README.md).
Diagrams of the [review](docs/flow.md#7-llm-review-analyze---llm), the
[rewrite loop](docs/flow.md#8-llm-rewrite-loop-optimize) and the
[equivalence check](docs/flow.md#9-equivalence-checking-of-rewrites) are in the flow guide.

## 4. Installation

**Requirement:** Python ≥ 3.9. You do not need to install Yosys: the `yowasp-yosys` wheel (Yosys and
yosys-slang compiled to WebAssembly) is installed automatically. It is pinned to the tested release
line (0.71.x) because yosys-slang changes behaviour between releases; a weekly CI job runs the tests
against the newest release.

### Linux / macOS

```bash
git clone https://github.com/mrDonf/RTL_Quality.git
cd RTL_Quality
./install.sh                    # creates .venv, installs rtlq + the Claude SDK, warms up Yosys
source .venv/bin/activate
rtlq techs                      # check: lists the built-in technologies
```

Options of `install.sh` (the same apply to `install.ps1`): `NO_LLM=1` skips the Claude SDK, `DEV=1`
also installs pytest, `VENV=~/rtlq-venv` changes the venv directory, and `PYTHON=python3.11` picks the
interpreter. If the `python3-venv` package is missing (Debian/Ubuntu), the script creates the venv
without pip and uses the system pip. The first Yosys run needs 20–60 seconds to compile the
WebAssembly module; later runs use the cached build.

### Windows (PowerShell)

```powershell
git clone https://github.com/mrDonf/RTL_Quality.git
cd RTL_Quality
powershell -ExecutionPolicy Bypass -File install.ps1
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\Activate.ps1
rtlq techs
```

### Manual install (any platform)

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[llm]"         # drop [llm] if you do not need the LLM layer; add dev for the tests
```

### Optional components

| Component | Needed for | How to get it |
|---|---|---|
| `anthropic` SDK | `analyze --llm`, `optimize` | `pip install -e ".[llm]"` (the install scripts already do this) |
| Claude API key | `analyze --llm`, `optimize` | `export ANTHROPIC_API_KEY=...` |
| Icarus Verilog | extra random-simulation coverage in `optimize`, and the `--verify sim` fallback (the formal check needs nothing) | `sudo apt install iverilog` / `brew install icarus-verilog` |
| Native Yosys | faster than the WASM build on very large designs | `export RTLQ_YOSYS=/usr/local/bin/yosys` (needs the slang plugin for `.sv`) |

### Environment variables

| Variable | Default | Meaning |
|---|---|---|
| `RTLQ_CPUS` | `4` | Maximum number of CPUs (same as `--cpus`) |
| `RTLQ_YOSYS` | `yowasp-yosys` wheel | Path to a native Yosys |
| `RTLQ_TMPDIR` | `~/.cache/rtlq/tmp` (Linux/macOS) | Scratch directory. The WASM build cannot see the host `/tmp`, so sources located in `/tmp` are copied here automatically. |
| `RTLQ_PROMPTS_DIR` | packaged prompts | Directory with replacement prompts |
| `RTLQ_LLM_MODEL` | `claude-opus-5-5` | Claude model used by the LLM layer |
| `ANTHROPIC_API_KEY` | | Claude API key |
| `RTLQ_DEBUG` | | Print the full traceback on errors |

## 5. Quick start

These commands use the examples shipped with the repository:

```bash
# 1. A single Verilog file, 1 ns (1000 ps) clock, NanGate45, plus an HTML report
rtlq analyze examples/bench/alu32.v --clock 1000 --html alu32.html

# 2. A multi-file SystemVerilog design (package, struct, include) through a file list
rtlq analyze -f examples/sv_mac/mac.f --top mac_top --clock 1500

# 3. The same design on Sky130, with timing exceptions and a JSON report
rtlq analyze -f examples/sv_mac/mac.f --top mac_top --tech sky130hd \
     --exceptions examples/sv_mac/exceptions.yaml --json mac.json

# 4. Rank many RTL candidates (for example k versions generated by an LLM)
rtlq batch examples/bench --jobs 4 --csv ranking.csv

# 5. LLM layer (needs ANTHROPIC_API_KEY)
rtlq analyze examples/bench/alu32.v --llm
rtlq optimize examples/bench/ripple_add32.v --top ripple_add32 --iterations 2
```

## 6. Usage

### 6.1 Commands

| Command | Purpose |
|---|---|
| `rtlq analyze` | Estimate the critical path of one design (main command) |
| `rtlq batch` | Analyse and rank many designs in parallel (one file per design) |
| `rtlq context` | Export Markdown context / prompt for an LLM |
| `rtlq optimize` | LLM loop that rewrites the RTL, re-estimates it and checks equivalence |
| `rtlq techgen` | Build a technology file (cell delays) from a Liberty `.lib` |
| `rtlq calibrate` | Calibrate the model against your synthesis results |
| `rtlq techs` | List the built-in technologies |

`rtlq <command> -h` shows every option.

### 6.2 `rtlq analyze`

```bash
rtlq analyze [files...] [-f list.f] [--top TOP] [--tech nangate45|sky130hd|unit|file.yaml]
             [--clock PS] [--html out.html] [--json out.json] [--llm] ...
```

| Group | Option | Meaning |
|---|---|---|
| Sources | `files...`, `-f/--filelist` | RTL files or simulator file lists (see [file lists](#file-lists)) |
| | `--top` | Top module (auto-detected by default) |
| | `-D NAME[=VAL]`, `-I DIR` | Defines and include directories |
| | `-y DIR`, `--libext .v` | Library directories searched for modules that are not defined |
| | `--frontend auto\|slang\|verilog` | `auto` selects slang when `.sv` files are present |
| | `--ignore-unknown-modules` | Treat modules without source (IP, macros) as black boxes: rtlq generates the stubs (port directions and widths inferred from connectivity) |
| | `--blackbox-setup PS`, `--blackbox-clk-to-out PS` | Timing of black-box inputs / outputs (default: flip-flop setup / clk→Q) |
| Technology | `--tech` | Built-in technology name or path to a YAML file |
| | `--gate nand2=18` | Override one cell delay (ps) |
| | `--arch adder=ripple` | Override an architecture assumption (`adder=prefix\|ripple`, `multiplier=booth\|array`, ...) |
| | `--calib calib.json` | Use a calibration other than the one embedded in the technology file |
| Constraints | `--clock PS`, `--clock NAME=PS` | Clock period (ps); `NAME=PS` sets one clock (repeatable: `--clock 1000 --clock clk_fast=400`) |
| | `--input-delay`, `--output-delay` | External delay at input/output ports (ps) |
| | `--ignore-io` | Time register-to-register paths only |
| Exceptions | `--false-path FROM:TO` | False path (signal patterns, see [6.4](#64-constraints-and-timing-exceptions)) |
| | `--multicycle FROM:TO:N` | N-cycle multicycle path |
| | `--disable PATTERN\|file.v:42` | Disable timing through cells or through one RTL line |
| | `--exceptions file.yaml` | The exceptions above, declared in YAML |
| Reports | `--top-k N` | Number of paths to print (default 5) |
| | `--all-bits` | One endpoint per bit instead of per signal |
| | `--modes word,sog` | Representations to use (both by default) |
| | `--show-sog` | Also print the SOG-model paths |
| | `--json`, `--html`, `--quiet` | Write JSON / HTML; suppress the text report |
| | `--fail-on-violation` | Exit code 1 when the worst slack over all clocks is < 0 (for CI) |
| LLM | `--llm` | Add a Claude review |
| | `--llm-model`, `--llm-effort low..max` | Model and reasoning effort |
| | `--no-llm-exceptions` | Do not run the what-if STA with the exceptions proposed by the LLM |
| | `--llm-exceptions-out f.yaml` | Write the proposed exceptions as an exceptions YAML for human review |
| | `--llm-max-impact PCT` | Flag proposals that cut the minimum period by more than PCT % (default 25) |
| | `--llm-keep-comments` | Send RTL comments to the LLM (removed by default) |
| Resources | `--cpus N` | Maximum number of CPUs (default 4) |

#### File lists

`-f list.f` reads the usual simulator syntax (VCS, Xcelium, Questa, Verilator):

```text
/* block comments, // and # comments at the start of a token */
-f common.f  -F ip/ip.f  -fx.f   # nested lists (separate or attached argument)
-I include   -Iinclude  +incdir+inc1+inc2
-D WIDTH=8   -DDEPTH=4  +define+FAST+MODE=2
-v lib/cells.v                   # library file
-y lib/ +libext+.v+.sv           # library directory
-top core                        # used when --top is not given
"rtl/my file.v"                  # quotes for paths with spaces
$PROJ/rtl/core.v  ${PROJ}/x.v  $(PROJ)/y.v   # environment variables
```

Relative paths are resolved against the file list's directory, then the current directory. Simulator
options that do not matter for timing (`-timescale`, `-sv`, `-l log`, ...) are skipped with a note.

### 6.3 Reading the report

```text
rtlq 0.1.0 - synthesis-free RTL timing estimate
=====================================================================================
 Design      : alu32   (alu32.v)
 Technology  : nangate45   clock period 1,000 ps
-------------------------------------------------------------------------------------
 Critical path (min clock period) : 726 ps   ->  Fmax ~ 1,378 MHz   [calibrated ensemble]
 Expected error (leave-one-out)   : +/-14% (MAPE on the calibration set)
 Slack @ 1,000 ps                 : +274 ps
 Representations (cross-check)    : word-level 773 ps | bit-level SOG 696 ps   (agreement: good)
 Critical endpoint                : rb[0] -> zero   data path 538 ps, 15 gate levels
 Endpoints                        : 134 (0 violating, TNS 0 ps)   clocks: clk
-------------------------------------------------------------------------------------
 #1  rb[0] (reg) -> zero (reg)   arrival 735 ps  required 962 ps  slack +227 ps   [15 gate levels]
       delay  arrival  operator / arc                     RTL                to
         197      197  launch: reg rb
         271      468  sshr 32b by 5b (5 mux levels)      alu32.v:15         ~sshr@alu32.v:15[1]
          96      564  pmux 10-way x32b (AND-OR)          alu32.v:14         res[1]
         171      735  logic_not x32                      alu32.v:19         ~zero.next
          38      773  setup / output delay
```

* **Critical path (min clock period):** the smallest period the design meets. This is the main
  result, after calibration and the ensemble.
* **Expected error:** leave-one-out error of the calibration; use it as a practical confidence band.
* **Representations:** the value of each representation on its own. If `agreement` is `poor`,
  review the design.
* **Path table:** each row is one operator on the critical path, with its delay, the cumulative
  arrival, the `file:line` location and the driven signal. A `~` marks an internal net created by
  the front-end.
* **JSON (`--json`):** `estimate` (minimum period, Fmax, worst slack / TNS / violating endpoints,
  `clocks` with the period, minimum period, Fmax and slack of each clock, `untimed_endpoints`,
  critical start/endpoint, expected error) and `results.<word|sog>` (`paths[]` with `steps[]`,
  `endpoint_groups`, `clocks`, `line_slack` as `file → line → [slack, arrival]`, `cdc_paths`, `loops`,
  `warnings`, run times). Slack, TNS and the violation count of `estimate` all come from the same
  (calibrated) model, each endpoint against the period of its own clock.
* **Warnings to read first:** endpoints that are not timed because they are only reached across
  clock domains (also flagged in the report header), gated / divided clocks, black boxes, and
  unknown modules.
* **HTML (`--html`):** the RTL source coloured by per-line slack, with the path tables; open it in a
  browser.

### 6.4 Constraints and timing exceptions

```yaml
# exceptions.yaml  (rtlq analyze ... --exceptions exceptions.yaml)
false_paths:
  - {from: "cfg_*", to: "*"}              # quasi-static configuration registers
  - {from: "{mode_q,test_q}", to: "acc[31:16]"}
multicycle:
  - {from: "div_a*", to: "div_q*", cycles: 4}
disable:
  - "dbg_unit.v:120"                       # ignore timing through logic generated by this line
```

**Signal patterns** match the register / port name (`acc`) or one bit (`acc[3]`):

| Pattern | Matches |
|---|---|
| `acc`, `u_core.acc` | every bit of the signal |
| `acc[3]` | bit 3 only (square brackets are bit selects, not character classes) |
| `acc[15:8]` | bits 8 to 15 |
| `*`, `?` | any string, one character (`u_*.acc[*]`) |
| `{a,b}`, `a\|b` | alternatives; YAML also accepts a list: `from: [a, b]` |

All rules apply together, whatever their order: a false path removes the pair it names even when
another rule covers the same endpoint, and a multicycle rule only relaxes the pairs that are not
false paths (`-from` and `-to` beats `-from` beats `-to`, as in SDC).

**Multiple clocks:** give each clock its period with `--clock NAME=PS` or in the technology file
(`constraints.clocks: {clk_a: 800, clk_b: 2000}`); the clock name is the root clock net (after
gating). The report then shows the minimum period, Fmax and slack of every clock, and the headline
slack is the worst over all clocks, each against its own period. Paths between two asynchronous
clocks are listed in the CDC section and are not timed.

### 6.5 Technologies and cell delays

| Technology | Source | Calibration |
|---|---|---|
| `nangate45` (default) | NanGate FreePDK45 Open Cell Library, typical | fitted on 31 designs |
| `sky130hd` | SkyWater SKY130 `sky130_fd_sc_hd`, tt_025C_1v80 | factors reused from NanGate45 |
| `unit` | Logical-effort-normalised delays (1.0 = FO4 inverter) | none |

**Using your own library:**

```bash
rtlq techgen --liberty my_stdcells_tt.lib --name mylib -o mylib.yaml   # cell delays at an FO3 load
rtlq analyze design.v --tech mylib.yaml
```

Or write the YAML by hand. Missing keys fall back to the defaults, and `time_unit` can be `ps` or `ns`:

```yaml
name: mylib_tt
time_unit: ps
gates:            # inv buf nand2 nor2 and2 or2 xor2 xnor2 aoi21 oai21 mux2 mux2_sel fa_sum fa_carry
  inv: 15
  nand2: 20
  nor2: 26
  xor2: 45
  aoi21: 30
  oai21: 28
  mux2: 50
  fa_sum: 95
  fa_carry: 60
load:       {fanout_delay: 4.0, max_fanout: 8, buffer_branching: 4}
sequential: {clk_to_q: 85, setup: 35, enable_mux: true, sync_reset_gate: true}
memory:     {style: auto, sram_min_bits: 4096, sram_access: 400, sram_setup: 100}   # auto | flops | sram
arch:       {adder: prefix, multiplier: booth, booth_min_width: 8, mux_chain: restructure}
constraints:
  clock_period: 1000
  input_delay: 0
  output_delay: 0
  io_paths: true
  clocks: {}      # per-clock periods, e.g. {clk_core: 800}
blackbox:         # instances of modules without a body (SRAM / IP macros, unknown modules)
  default: {setup: 40, clk_to_out: 90}         # default: sequential setup / clk_to_q
  sram_*:  {setup: 120, clk_to_out: 450}       # per module name (glob)
```

### 6.6 Calibrating to your flow

Synthesise about 20–30 representative designs once with your own flow and library, record their
minimum periods, then run:

```bash
# truth.csv: name,files,top,period_ps   (separate several files with ';'; paths relative to the CSV)
rtlq calibrate --truth truth.csv --tech mylib.yaml -o calib.json --embed mylib.yaml
```

The command prints the error before and after calibration and the leave-one-out error. `--embed`
writes the calibration into the technology file so that every later `analyze` run uses it.

### 6.7 LLM layer

```bash
export ANTHROPIC_API_KEY=sk-ant-...

# review: path verdicts, caveats, optimisations, quality issues; proposed exceptions are checked,
# measured by a what-if STA run and written for human review (they never change the estimate)
rtlq analyze design.v --exceptions mine.yaml --llm --llm-exceptions-out proposed.yaml --json review.json

# optimise: LLM rewrite → re-estimate → formal equivalence check (SAT), fail-closed
rtlq optimize design.v --top my_top --iterations 3 --out opt/
rtlq optimize design.v --top my_top --allow-latency-change    # pipelining allowed (checked too)
rtlq optimize design.v --top my_top --verify sim              # also accept random simulation when SAT gives up

# no API access: export a complete prompt to paste into any LLM or agent
rtlq context design.v --with-prompt -o prompt.md
```

`optimize` writes each candidate to `opt/iterN/` and a summary to `optimize_summary.json` (period
per round, the equivalence result and its method, the rejection reason, the LLM's explanation).

| Option | Default | Meaning |
|---|---|---|
| `--verify formal\|sim\|none` | `formal` | Evidence needed to accept a rewrite: a proof (unbounded, or bounded to `--equiv-depth` cycles from reset); `sim` also accepts a passing random simulation when the formal check is inconclusive; `none` accepts without a check |
| `--min-gain PCT` | 5 | Minimum estimated improvement over the best version so far |
| `--equiv-depth N` | 12 | Depth of the bounded proof (cycles after reset) |
| `--equiv-timeout S` | 120 | Time budget of the formal check per candidate |
| `--exceptions`, `--false-path`, ... | | Your timing exceptions, applied to every candidate |

Equivalence results: `proven` (holds for every input sequence), `bounded` (no difference for any
input sequence of N cycles after reset; random simulation adds coverage beyond N when Icarus Verilog
is installed), `simulation` (formal check inconclusive, simulation passed: accepted only with
`--verify sim`), `mismatch` (with the counterexample), `unverified`. Two different arithmetic
architectures (for example two multiplier structures) are hard for SAT and usually end as
`simulation`; rewrites that keep the register names are proven quickly by induction.

### 6.8 Using rtlq in an LLM RTL-generation pipeline

```bash
# quality gate in CI: fail unless the design reaches 500 MHz
rtlq analyze -f rtl.f --top core --clock 2000 --quiet --json timing.json --fail-on-violation

# pick the best of k LLM-generated candidates
rtlq batch candidates/ --clock 2000 --csv rank.csv
```

From Python:

```python
from rtlq.analyze import analyze_design
from rtlq.tech import Tech

rep = analyze_design(["design.v"], Tech.load("nangate45"), top="my_top")
print(rep.estimate["nominal_min_period_ps"], rep.estimate["critical_endpoint"])
```

## 7. Measured accuracy

rtlq was measured against real synthesis. The measurement flows (reference synthesis scripts, Vivado
runs and their raw results) were run separately and are **not part of this repository**, which only
contains the engine and the AI prompts. This section describes what was run and what was measured.

### 7.1 What was run

| Measurement | Reference ("ground truth") | Designs |
|---|---|---|
| **A. ASIC benchmarks** | Yosys `synth -booth` (Kogge-Stone carry logic), delay-oriented ABC mapping onto the cell library (`strash; balance; dch -f; map -D; topo; buffer -p; upsize; dnsize`), followed by an NLDM STA (delay/slew from the actual load, worst of rise/fall, DRV fixing with buffer trees when `max_capacitance` is exceeded). Libraries: NanGate45 typical and Sky130 HD tt_025C_1v80. | The 31 designs of `examples/bench`: adders, multipliers, MAC, divider, ALU, FSM, shifters, muxes, CRC, popcount, sort, and typical LLM coding styles (`for` loops, if/else-if chains, hand-written ripple adders, ...) |
| **B. Real designs, held out** (not used for calibration) | Same ASIC flow as A, NanGate45 | DMA-350 ([mrDonf/DMA-Controller](https://github.com/mrDonf/DMA-Controller)), APB I2C ([mrDonf/I2C-Controller](https://github.com/mrDonf/I2C-Controller)), DDR4 controller ([mrDonf/DDR4-Memory-Controller](https://github.com/mrDonf/DDR4-Memory-Controller)), all written in SystemVerilog |
| **C. Independent cross-check** | Vivado 2022.2 on Virtex-7 `xc7vx485tffg1761-2`: out-of-context `synth_design`, 2 ns clock; minimum period = requirement − slack of the worst path | The 31 benchmarks + the 3 real designs (register-to-register paths only) |

Metrics: Pearson R and Spearman ρ between predicted and reference periods; MAPE; per-endpoint
arrival correlation (as in RTL-Timer); the rank of the reference critical endpoint in rtlq's
ordering; run time. Calibration is evaluated with **leave-one-out** (fit on N−1 designs, predict the
remaining one).

### 7.2 A. ASIC benchmarks (31 designs)

| Setting | Pearson R | Spearman ρ | MAPE |
|---|---:|---:|---:|
| NanGate45, raw model (uncalibrated), WORD | 0.968 | 0.898 | 21.8% |
| NanGate45, calibrated, **leave-one-out**, ensemble | **0.987** | – | **14.1%** |
| Sky130 HD, NanGate45 factors reused unchanged (technology transfer) | 0.860 | 0.748 | 21.3% |

At endpoint level, the mean arrival correlation is R ≈ 0.99. The reference critical endpoint is
rtlq's top-ranked endpoint in 97% of the designs and is within rtlq's top 2 in 100% of them.

### 7.3 B. Real designs, held out (ASIC reference, NanGate45)

| Design | Size after synthesis | Reference | rtlq | Error | Endpoint correlation | Rank of the reference critical endpoint in rtlq | rtlq time | Synthesis + STA | Speed-up |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| DMA-350 | 102k cells | 3.62 ns | 3.94 ns | +8.7% | 0.90 | 3 | 26.5 s | 177 s | 6.7× |
| I2C | 10.6k cells | 1.06 ns | 1.15 ns | +8.4% | 0.89 | 3 | 2.6 s | 18 s | 6.9× |
| DDR4 | 462k cells | 5.98 ns | 6.62 ns | +10.7% | 0.997 | 6 | 34.1 s | 660 s | 19.4× |

On all three designs rtlq estimates 8–11% above the reference, so it errs on the pessimistic side.

### 7.4 C. Cross-check against Vivado / Virtex-7 (34 designs)

The engine still runs its **ASIC models** (NanGate45). Vivado serves only as an independent, real
synthesis run, to check whether rtlq ranks designs correctly and finds the right critical region.
Because the technologies differ, only relative quantities are compared:

| Metric | Result |
|---|---|
| Correlation of minimum periods across designs | Pearson R = 0.966, Spearman ρ = 0.86 |
| Mean per-endpoint arrival correlation | 0.94 |
| Vivado's critical endpoint within rtlq's top 1 / top 5 | 84% / 97% of the designs |
| One linear ASIC→Virtex-7 map fitted on the benchmarks, applied to the 3 real designs | MAPE 13.5% |
| Run time for all 34 designs | rtlq 139 s, Vivado synthesis 3,778 s |

On the 3 real designs: DMA-350 matches Vivado's top-1 critical endpoint, I2C finds it in the top 5,
and DDR4 has an endpoint correlation of 0.98 but a different critical endpoint (rtlq's
`u_sched.act_block_s_q` versus Vivado's `act_timer_q`). The linear map exists only in the
measurement scripts and is not part of the engine.

### 7.5 Improvements driven by the measurements

Analysing the discrepancies on the 3 real designs led to model improvements, all at the ASIC
standard-cell level: inverter absorption through De Morgan (including the absorption law in the
inverted domain), per-bit reduction of muxes with constant inputs (the `found`-flag loop pattern),
modelling constant-data shifts as decoders, dropping redundant `case` default branches, FSM
optimisation, `$bwmux` support, and naming registers after their declarations. Together these
reduced the error on DMA-350 / I2C / DDR4 from **+16% / +31% / +31%** to **+9% / +8% / +11%**.

### 7.6 Installation testing

A clean install with `install.sh` on Ubuntu 24.04 / Python 3.12 takes about 25 seconds. All tests
pass there (the simulation-based equivalence test is skipped when `iverilog` is missing) and the results match
Windows. The repository CI runs the tests on Ubuntu (Python 3.9 and 3.12) and on Windows (Python 3.12).

## 8. Limitations

* This is a **pre-synthesis estimate**. There is no general Boolean optimisation (for example, the
  signed comparison `s > 32767` is split by the front-end into a subtraction and a sign check,
  while synthesis reduces it to 2 bits), and there is no real placement or routing, so wire delay is
  modelled only through fan-out.
* The tool does not know the real system constraints (input/output delays, functional false paths).
  Declare exceptions or use `--llm`.
* Clocks are ideal: gated clocks are timed in the domain of their root clock, but clock-gating
  enable checks and clock-tree insertion delay are not analysed; a flip-flop-divided clock is timed
  over one source-clock cycle (conservative). Latches are treated as flip-flops (with a warning).
* Black boxes are timed at their boundary only (setup at the inputs, clock-to-output at the
  outputs); combinational paths through a macro are not modelled. With `--ignore-unknown-modules`
  the port directions of an unknown module are inferred from connectivity (a port the parent drives
  is an input); `.*` connections to unknown modules cannot be inferred and need a stub.
* The bundled calibration was fitted on the public benchmark set against an open-source reference
  flow. With a commercial flow or library, run `rtlq calibrate` on about 20 of your own designs.
* The equivalence check in `optimize` proves equivalence from reset (or the all-zero state when the
  design has no reset input); designs with several clocks are only simulated, and rewrites that swap
  arithmetic architectures can exceed the SAT time budget (they are then rejected unless
  `--verify sim`).
* LLM-proposed false / multicycle paths cannot be proven by the tool (functional false paths need
  sequential reasoning about the whole design); they stay advisory. They apply to the pair of
  signals of the reported path, not to that single path through the logic.

## 9. Source layout

```
RTL_Quality/
├── rtlq/                    # engine + LLM layer (Python package)
│   ├── cli.py               # command-line interface, file-list reader
│   ├── yosys.py             # Yosys front-end (WASM or native), shared word/SOG script
│   ├── netlist.py           # JSON netlist reader, signal names, file:line locations
│   ├── builder.py           # ASIC operator delay models, timing-graph construction
│   ├── graph.py             # timing-graph data structures, delay classes
│   ├── sta.py               # STA, Huffman trees, exceptions, loop detection
│   ├── analyze.py           # orchestration, top-K paths, per-line slack, ensemble
│   ├── calibrate.py         # per-class calibration, leave-one-out
│   ├── tech.py              # technology description and defaults
│   ├── liberty.py           # Liberty reader, NLDM tables, techgen
│   ├── report.py            # text / HTML reports
│   ├── llm.py               # review / optimize / context with Claude
│   ├── equiv.py             # equivalence checking of rewrites (Yosys SAT / induction, simulation)
│   ├── cpu.py               # CPU budget (affinity + thread limits)
│   ├── prompts/             # AI prompts: system/user prompts, JSON schemas
│   └── tech/                # nangate45.yaml, sky130hd.yaml, unit.yaml
├── docs/
│   ├── flow.md              # how the tool works, step by step, with diagrams
│   ├── img/                 # black-and-white flow diagrams (SVG)
│   └── make_diagrams.py     # regenerates the diagrams
├── examples/
│   ├── bench/               # 31 benchmark designs (generated by make_bench.py)
│   └── sv_mac/              # multi-file SystemVerilog example + file list + exceptions
├── tests/                   # pytest (engine, front-end, offline LLM with canned responses)
├── install.sh / install.ps1 # one-command installers (Linux/macOS, Windows)
└── pyproject.toml
```

## 10. Development and testing

```bash
DEV=1 ./install.sh                 # or: pip install -e ".[dev,llm]"
pytest -q                          # engine, front-end, SystemVerilog, exceptions, offline LLM tests
python examples/make_bench.py      # regenerate the benchmark set
```

The LLM-layer tests replace the Claude call with canned responses, so they run without network
access or an API key. The `optimize` tests use the formal (Yosys) check; the simulation
equivalence test needs `iverilog` and is skipped when it is not
installed. Release notes: [CHANGELOG.md](CHANGELOG.md).

## 11. References

1. W. Fang et al., **MasterRTL: A Pre-Synthesis PPA Estimation Framework for Any RTL Design**, ICCAD 2023 /
   IEEE TCAD 2025: SOG representation, explicit critical-path modelling. [arXiv:2311.08441](https://arxiv.org/abs/2311.08441)
2. W. Fang et al., **Annotating Slack Directly on Your Verilog: Fine-Grained RTL Timing Evaluation for Early
   Optimization (RTL-Timer)**, DAC 2024: per-endpoint arrival, multi-representation ensemble, slack
   annotation on RTL. [arXiv:2403.18453](https://arxiv.org/abs/2403.18453)
3. Z. Guo, W. Fang et al., **RTL-Sequencer: Towards Scalable RTL Timing Prediction with the Sequence-based
   Paradigm**, DAC 2026. [arXiv:2607.15830](https://arxiv.org/abs/2607.15830)
4. C. Xu, C. Kjellqvist, L. W. Wills, **SNS's not a Synthesizer: A Deep-Learning-Based Synthesis Predictor**,
   ISCA 2022: path-based modelling. [PDF](https://users.cs.duke.edu/~lkw34/papers/xu-sns-isca2022.pdf)
5. A. Abdollahi et al., **TimingLLM: A Two-Stage Retrieval-Augmented Framework for Pre-Synthesis Timing Prediction
   from Verilog**, 2026: path-level LLM reasoning. [arXiv:2604.23602](https://arxiv.org/abs/2604.23602)
6. **VeriLoC: Line-of-Code Level Prediction of Hardware Design Quality from Verilog Code**, 2025.
   [arXiv:2506.07239](https://arxiv.org/abs/2506.07239)
7. **The Graph's Apprentice: Teaching an LLM Low-Level Knowledge for Circuit Quality Estimation**, IJCAI 2025.
   [PDF](https://www.ijcai.org/proceedings/2025/1033.pdf)
8. X. Yao et al., **RTLRewriter: Methodologies for Large Models aided RTL Code Optimization**, ICCAD 2024:
   LLM-driven RTL optimisation loop. [arXiv:2409.11414](https://arxiv.org/abs/2409.11414)
9. K. Thorat et al., **VeriPPA / LLM-VeriPPA: PPA-aware Verilog generation with LLMs**.
   [arXiv:2312.01022](https://arxiv.org/abs/2312.01022), [arXiv:2510.15899](https://arxiv.org/abs/2510.15899)
10. **Rethinking LLM-Based RTL Code Optimization Via Timing Logic Metamorphosis**, 2025.
    [arXiv:2507.16808](https://arxiv.org/abs/2507.16808)
11. I. Sutherland, R. Sproull, D. Harris, *Logical Effort: Designing Fast CMOS Circuits*, 1999: load/fan-out model.
12. P. Kogge, H. Stone, 1973; R. Brent, H. T. Kung, *A Regular Layout for Parallel Adders*, 1982: prefix adders.
13. C. Wallace, 1964; L. Dadda, *Some Schemes for Parallel Multipliers*, 1965: CSA compression trees.
14. C. Wolf, *Yosys Open SYnthesis Suite*; M. Povišer et al., *yosys-slang*; YoWASP.

---

The cell delays of `nangate45` and `sky130hd` were extracted from the NanGate FreePDK45 Open Cell
Library and the SkyWater SKY130 PDK (`sky130_fd_sc_hd`); those libraries remain the property of
their respective owners.
© 2026 the rtlq authors. All rights reserved.
