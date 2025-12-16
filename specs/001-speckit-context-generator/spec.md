# SpecKit Context Generator for LLMs

## Summary
Developers and technical leads need a fast, reliable way to compile all relevant Spec Kit planning artifacts for a feature into **one** well-structured Markdown context stream optimized for LLM comprehension. This eliminates tedious “attach files one by one” workflows and reduces the risk that an implementation agent misses constraints or architectural intent.

## Goals
- Generate a single Markdown stream that concatenates standard Spec Kit artifacts found in a target feature directory, in a **logical reading order** optimized for LLMs (“context before instructions”).
- Provide **role-based headers** per artifact so an LLM can correctly interpret each file’s purpose (constraints vs requirements vs plan).
- Handle **missing artifacts gracefully** by inserting explicit placeholders/warnings instead of failing silently.
- Support ignoring non-relevant/binary files so the output is context-efficient.

## Non-Goals (Phase 1)
- Automatic truncation/summarization of very large files (future enhancement).
- Support for arbitrary renames (e.g., `specification.md`) beyond the standard conventions (future enhancement).
- Deep recursive discovery of unrelated repo documentation outside the target feature directory (Phase 1 is scoped to the given directory and known subfolders).

---

## User Scenarios & Testing

### User Story 1 — Prepare Context for Implementation Agent (P1)
As a developer using an AI coding assistant (Cursor, Gemini, etc.), I want to compile all relevant planning artifacts (Spec, Plan, Data Model, etc.) from a specific feature directory into a single, hierarchically structured context file so that the AI understands the full scope, constraints, and architecture before writing code.

**Independent test**
1. Run the tool against a sample directory (e.g., `specs/004-vitest-pg-testkit`).
2. Pipe the output to a text file.
3. Verify the file contains the contents of `spec.md`, `plan.md`, etc., separated by clear headers and role descriptions.
4. Validation: feed this output to an LLM with the prompt “Summarize the architectural constraints,” and verify it correctly cites constraints from the included artifacts (e.g., `plan.md` and any included constitution/requirements checklist).

**Acceptance scenarios**
1. Given a spec directory containing standard artifacts (`spec.md`, `plan.md`), when the tool is run with the directory path, then it generates Markdown output where each artifact’s content is preserved and wrapped in a context-setting header (e.g., “Role: Functional Specification”).
2. Given the output file, when examined, then the order of documents follows a logical reading order (Constitution → Spec → Data Model → Plan → supporting context) rather than alphabetical order.

### User Story 2 — Critique and Analysis Phase (P2)
As a technical lead, I want to quickly generate a “Critique Context” from current artifacts so that I can ask an advanced model to identify gaps or contradictions between the plan and the requirements before implementation begins.

**Independent test**
- Run the tool (optionally in a critique mode) and pipe output to an LLM with a verification prompt like “Identify contradictions between the plan and requirements,” then confirm the model can reference the right sections.

**Acceptance scenarios**
1. Given a directory with a missing core file (e.g., no `spec.md`), when the tool runs, then it inserts a placeholder/warning indicating missing context rather than failing silently.
2. Given the concatenated output, when viewed, then it includes a preamble explaining that the text represents the complete project context for the selected feature directory.

---

## Requirements

### Functional Requirements
- **FR-001**: The tool MUST accept a target directory path (e.g., `specs/004-feature-name`) as a CLI argument.
- **FR-002**: The tool MUST locate and read the following standard Spec Kit artifacts if they exist:
  - `checklists/*.md` (requirements/constitution checks)
  - `spec.md` (functional requirements)
  - `data-model.md` (domain entities)
  - `plan.md` (implementation strategy)
  - `research.md` (technical research)
  - `quickstart.md` (usage guide)
  - `contracts/*.md` (interface agreements)
- **FR-003**: The tool MUST output a single Markdown stream to `stdout` (or to a specified output file if supported).
- **FR-004**: The output MUST be structured hierarchically to optimize LLM comprehension:
  - Include a system-style preamble that states the goal of the context.
  - Present artifacts in a logical reading order (constraints → requirements → model → plan → supporting context).
- **FR-005**: The tool MUST wrap each artifact in a “Role Definition” block that states what the file is for and how to use it.
  - Example header:
    - “Context Section N: Functional Specification (`spec.md`)"
    - “Role: Defines the user stories, requirements, and acceptance criteria. Use this to understand WHAT needs to be built.”
- **FR-006**: The tool MUST ignore non-relevant files (e.g., images, temp files, binaries) within the directory to keep the output efficient.

### Non-Functional Requirements
- **NFR-001**: The tool must be written in **Go** (1.21+) to allow easy distribution as a single binary.
- **NFR-002**: Execution time for processing a typical spec directory (<50 files) must be under **100ms** on a typical developer machine.
- **NFR-003**: The tool must have **zero runtime dependencies** (standard library only preferred; minimal formatting libs acceptable if required).

---

## Data Model (Output Structure)
The tool acts as a transformer that maps input files to a strictly ordered output document.

### Output Document Schema

```markdown
# [Title] SpecKit Context: <Feature Name>

## Instructions
(Static prompt instructions: "You are an expert software architect. Use the following context...")

## Section 1: Constitution & Constraints
(Content from `checklists/*.md` and/or a global constitution file if present)
> Role: The non-negotiable rules and principles.

## Section 2: Functional Specification
(Content from `spec.md`)
> Role: The source of truth for user requirements.

## Section 3: Domain Model
(Content from `data-model.md`)
> Role: The entities and relationships.

## Section 4: Implementation Plan
(Content from `plan.md`)
> Role: The technical execution strategy.

## Section 5: Supporting Context
(Content from `research.md`, `contracts/*`, `quickstart.md`)
```

---

## Success Criteria
- **SC-001**: The tool successfully compiles a feature directory into a single valid Markdown output that renders correctly in a Markdown previewer.
- **SC-002**: Passing the generated output to an LLM with a prompt like “List the top 3 risks mentioned in the plan” returns accurate results derived solely from the injected context.
- **SC-003**: If core artifacts are missing, the tool completes successfully but reports found/missing core artifacts in a brief footer summary.

---

## Assumptions
- The input directory follows the standard Spec Kit structure (flat files plus shallow subdirectories like `contracts/`).
- Most relevant artifacts are text-based (Markdown/code). Binary files should be ignored.
- Users are responsible for extremely large file sizes in Phase 1; future phases may add truncation/summarization.

---

## Dependencies and Risks
- **Risk**: Very large artifacts (e.g., extensive `research.md`) may exceed common LLM context windows.
  - **Mitigation**: Future enhancement could add `--truncate` or `--summary`; Phase 1 documents this limitation.
- **Dependency**: The tool relies on file naming conventions (e.g., `spec.md`).
  - **Mitigation**: Future enhancement could support a configurable list of filename patterns or strict convention enforcement.


