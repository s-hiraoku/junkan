# junkan (循環)

A meta-framework where projects mutually dogfood each other, driving continuous quality improvement through AI-powered feedback loops.

## What is this?

junkan is a framework for building **self-improving project ecosystems**. Instead of developing tools in isolation, junkan connects multiple projects into a cycle where each project's output improves another — and improvements flow back through the loop.

## The Core Idea

Most software projects improve linearly: you find a bug, you fix it, you move on. junkan introduces **circular improvement**: projects are connected so that fixing a problem in one project automatically creates pressure to improve another.

```
          ┌──────────┐
          │Project A │
          └────┬─────┘
     output    │    ▲ quality issues
     improves  │    │ improve A
          ▼    │    │
     ┌─────────┴┐   │
     │Project B │   │
     └────┬─────┘   │
    output │        │
    improves        │
          ▼    │    │
     ┌─────────┴┐   │
     │Project C ├───┘
     └──────────┘
       output improves A

  Every cycle raises the quality floor of the entire ecosystem.
```

## The Principle

> **A problem found in any project is an improvement opportunity for another project in the cycle.**

This means:
- You don't just fix symptoms — you fix the tool that produced the symptom
- Every fix benefits all future outputs, not just the current one
- The ecosystem gets better with every rotation of the cycle

## First Implementation: Code Migration Ecosystem

The first junkan ecosystem consists of three projects:

```
synapse-a2a (Python, 21K lines)
    │
    │  ① rosetta-migrate translates Python → Go
    ▼
synapse-a2a-go (Go)
    │
    │  ② Multi-agent capabilities enhance
    │     rosetta-migrate's workflow
    ▼
rosetta-migrate
    │
    │  ③ Better workflow produces better translations
    └──→ Back to ①
```

| Project | Role in Cycle | Repository |
|---------|--------------|------------|
| [synapse-a2a](https://github.com/s-hiraoku/synapse-a2a) | Source material + test specifications | Python, 21K lines, 100 test files |
| [rosetta-migrate](https://github.com/s-hiraoku/rosetta-migrate) | AI-powered translation tool | Translates codebases between languages |
| [synapse-a2a-go](https://github.com/s-hiraoku/synapse-a2a-go) | Generated output + feedback source | Go rewrite, feeds back into rosetta-migrate |

### How the Cycle Works

1. **rosetta-migrate** translates synapse-a2a from Python to Go
2. **synapse-a2a-go** is tested and deployed; any problems found are **not fixed manually**
3. Instead, problems are traced back to **rosetta-migrate** as improvement opportunities
4. rosetta-migrate is improved, producing a better translation
5. **synapse-a2a-go**'s multi-agent features (A2A protocol) are used to enhance rosetta-migrate's workflow — multiple AI agents collaborate on translation tasks
6. The cycle repeats, with each rotation raising quality

## Design Principles

### 1. No Manual Fixes in Outputs

If a generated output has a problem, fix the tool that generated it — not the output itself. This ensures improvements are systemic, not one-off patches.

### 2. Architecture-Task Alignment

Based on [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296) (Google Research, DeepMind, MIT):

> Performance depends on architecture-task alignment, not agent count.

Don't blindly add more AI agents. Match the multi-agent architecture to each task's properties:
- Parallelizable tasks → Centralized architecture
- Sequential tasks → Single agent
- Consensus tasks → Distributed (Debate)

### 3. Tests as Specification

Existing tests are the most accurate definition of "what the code should do." They serve as the bridge between languages, frameworks, and implementations.

### 4. Spiral, Not Circle

Each rotation doesn't return to the same point — it returns to a **higher** point. The cycle is a spiral of continuous improvement.

```
Quality
  ▲
  │     ╭─╮
  │    ╭╯ ╰╮
  │   ╭╯   ╰╮
  │  ╭╯     ╰╮
  │ ╭╯       ╰╮
  │╭╯         ╰─
  └──────────────→ Time
```

## Beyond Code Migration

The junkan pattern is not limited to language migration. Any domain where tools produce outputs that can feed back into tool improvement:

| Domain | Project A | Project B | Project C |
|--------|-----------|-----------|-----------|
| **Code migration** | Source codebase | Translation tool | Target codebase |
| **Documentation** | Code | Doc generator | Docs (including the generator's own) |
| **Testing** | Production code | Test generator | Tests (including the generator's own) |
| **Refactoring** | Legacy code | Refactoring tool | Modern code (including the tool itself) |
| **Localization** | English content | Translation tool | Multilingual content (including the tool's UI) |
| **Design systems** | Design specs | Code generator | Components (used by the generator's own UI) |

## Status

**Concept phase.** The first ecosystem (synapse-a2a ↔ rosetta-migrate ↔ synapse-a2a-go) is being designed. See the individual repositories for progress.

## License

MIT
