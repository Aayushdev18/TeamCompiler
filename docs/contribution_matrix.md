# Digital Cookbook Compiler — Team Contribution Matrix (5 Members)

This document provides a structured framework detailing the division of responsibilities, module ownership, implementation deliverables, and viva defense areas for a 5-member team.

---

## 1. Team Contribution Overview

| Team Member | Roll / Registration No. | Assigned Compiler Modules | Key Contributions | Viva Defense Focus |
|---|---|---|---|---|
| **[Student 1 - Team Lead]** | `[Roll Number 1]` | Project Architecture, Lexer & Tokenizer, Central Pipeline | Designed system architecture, character-by-character scanner, lexical token definitions, coordinate tracking, illegal character diagnostics, and pipeline orchestration. | Lexical analysis, scanner design, token classification, coordinate tracking, and pipeline lifecycle management (`success`, `error`, `skipped`). |
| **[Student 2]** | `[Roll Number 2]` | Grammar Specification, Recursive-Descent Parser & AST | Defined formal EBNF grammar, implemented recursive-descent parsing routines, statement synchronization, and strongly-typed AST node hierarchy. | Context-free grammars, EBNF production rules, recursive-descent parsing, AST vs Parse Tree, and panic-mode syntax error recovery. |
| **[Student 3]** | `[Roll Number 3]` | Domain Knowledge Base, Semantic Analyzer & Symbol Table | Implemented culinary domain rules, ingredient-dish validation, physical unit constraints, execution order dependencies, and Scoped Symbol Table manager. | Semantic analysis, context-sensitive validation, Symbol Table attributes (data types, cumulative totals), and multi-error reporting. |
| **[Student 4]** | `[Roll Number 4]` | Intermediate Code (3AC) & Multi-Pass Code Optimization | Implemented Three-Address Code (3AC) generation, multi-pass optimization (unit canonicalization, peephole adjacent instruction merging, dead-code removal). | Intermediate representations (3AC), peephole optimization algorithms, safety proofs for instruction merging, and reduction metrics. |
| **[Student 5]** | `[Roll Number 5]` | Target Code Gen (VKM), Interactive Web IDE & Test Suite | Implemented Virtual Kitchen Machine (VKM) bytecode generator, cycle cost estimation, Flask REST API, interactive developer IDE, and 42 pytest test cases. | Target machine code generation, instruction set architecture (ISA), cycle cost calculations, automated testing strategy, and UI data binding. |

---

## 2. Detailed Module Ownership & Source File Mapping

### Member 1: Lexical Analysis & Pipeline Architecture
- **Assigned Files**:
  - `compiler/tokens.py`
  - `compiler/lexer.py`
  - `compiler/diagnostics.py`
  - `compiler/pipeline.py`
- **Key Responsibilities**:
  - Scanning character-by-character without regex shortcuts.
  - Tracking exact line and column coordinates for every token.
  - Distinguishing keywords, measurement units, time units, numeric constants, and delimiters.
  - Capturing illegal characters (`@`, `$`) and malformed floating numbers as diagnostics.
  - Central `CompilationPipeline` coordinator enforcing phase status gating (`success`, `error`, `skipped`).
- **Sample Viva Questions to Prepare**:
  - *"What is the difference between a token, a pattern, and a lexeme?"*
  - *"How does your scanner detect malformed numbers like `12.` without crashing?"*
  - *"Why do you track line and column coordinates during lexical analysis?"*

---

### Member 2: Syntax Analysis, Grammar & AST Hierarchy
- **Assigned Files**:
  - `compiler/ast_nodes.py`
  - `compiler/parser.py`
  - `docs/grammar.md`
- **Key Responsibilities**:
  - Formal EBNF grammar design covering recipe declarations, parameter lists, and statements.
  - Recursive-descent parsing methods (`_parse_recipe_decl`, `_parse_add`, `_parse_timed_op`, `_parse_chop`, `_parse_serve`).
  - Abstract Syntax Tree dataclass nodes (`ProgramNode`, `AddNode`, `TimedOpNode`, `ServeNode`, `ErrorNode`).
  - Panic-mode parser synchronization on semicolons and statement start tokens.
- **Sample Viva Questions to Prepare**:
  - *"What type of parser did you implement, and why?"*
  - *"How does your recursive-descent parser recover from a missing semicolon?"*
  - *"How is an Abstract Syntax Tree (AST) different from a Parse Tree (Concrete Syntax Tree)?"*

---

### Member 3: Semantic Analysis, Domain Rules & Symbol Table
- **Assigned Files**:
  - `compiler/language_spec.py`
  - `compiler/symbol_table.py`
  - `compiler/semantic.py`
- **Key Responsibilities**:
  - Designing the centralized culinary knowledge base (supported dishes, ingredients, allowed units).
  - Enforcing 12 semantic rules: dish compatibility, physical unit checks, strictly positive quantities ($q > 0$), and empty vessel protection.
  - Scoped Symbol Table design tracking identifier names, categories, data types, units, cumulative quantities, occurrences, and coordinates.
  - Multi-error reporting allowing independent errors to be reported simultaneously.
- **Sample Viva Questions to Prepare**:
  - *"What is semantic analysis, and how does it differ from syntax analysis?"*
  - *"Give an example of a program that is syntactically correct but semantically invalid in your language."*
  - *"What attributes are stored in your Symbol Table, and how does it handle repeated ingredient additions?"*

---

### Member 4: Intermediate Representation (3AC) & Optimization
- **Assigned Files**:
  - `compiler/ir.py`
  - `compiler/optimizer.py`
- **Key Responsibilities**:
  - Translating validated AST into linear Three-Address Code (3AC) with temporary registers ($t_1, t_2, \dots$).
  - Implementing Optimization Pass 1: Canonical Unit Normalization (`CUP`/`TBSP` $\to$ `ML`, `KG` $\to$ `GRAM`, `MINUTES` $\to$ `SECONDS`).
  - Implementing Optimization Pass 2: Peephole Adjacent Instruction Merging (combining consecutive additions of the same ingredient without intermediate mixing).
  - Implementing Optimization Pass 3: Dead Code Elimination.
  - Generating side-by-side before/after IR comparison and reduction metrics.
- **Sample Viva Questions to Prepare**:
  - *"Why is Three-Address Code (3AC) used as an intermediate representation?"*
  - *"Explain how your peephole optimizer merges adjacent instructions."*
  - *"Under what conditions is merging two consecutive ADD instructions unsafe?"*

---

### Member 5: Target Code Generation, Testing & Web IDE
- **Assigned Files**:
  - `compiler/codegen.py`
  - `app.py`
  - `templates/index.html`
  - `static/css/style.css`, `static/js/app.js`, `static/js/ast_visualizer.js`
  - `tests/` (all 42 automated test cases)
  - `docs/IEEE_Project_Report.tex`
- **Key Responsibilities**:
  - Designing the Virtual Kitchen Machine (VKM) 64-bit automated culinary processor architecture.
  - Translating optimized 3AC into VKM assembly bytecode with memory addresses (`0x0000`, `0x0001`) and cycle costs.
  - Flask web application and REST API endpoints (`/api/compile`, `/api/examples`, `/api/vocabulary`, `/api/health`).
  - Developing the interactive developer IDE with live token filtering, collapsible AST tree visualizer, and optimization diff engine.
  - Comprehensive 42-test automated test suite using `pytest`.
- **Sample Viva Questions to Prepare**:
  - *"What instruction set architecture (ISA) does your Virtual Kitchen Machine use?"*
  - *"How do you calculate execution cycle costs in your target assembly code?"*
  - *"How did you test your compiler, and how do you ensure downstream phases don't crash when an error occurs?"*
