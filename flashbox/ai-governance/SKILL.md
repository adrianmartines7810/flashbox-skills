---
name: ai-governance
description: "Internal layer for AI assignment, cost tracking, capability mapping, and cross-validation. Not user-invocable; used by Chief Engineer Supreme Skill."
---

# AI Governance Layer

This is an internal layer that provides AI orchestration capabilities to the Chief Engineer Supreme Skill. It is not designed to be invoked directly by users.

## Responsibilities

### AI Assignment
- Routes tasks to optimal IA (GPT, Gemini, OpenCode, Codex) based on:
  - Task type (reasoning, code generation, analysis, refactoring, etc.)
  - Cost constraints and token budgets
  - Historical performance and specialty matching
  - Current load and rate limit status

### Cost Intelligence
- Tracks token usage, API calls, and compute resources per IA
- Maintains cost models for different IA providers
- Provides cost optimization recommendations
- Enforces budget constraints per operation

### Capability Mapping
- Maintains registry of which IA excels at which types of tasks:
  - GPT-4/Turbo: Strong reasoning, complex analysis
  - Gemini 1.5: Long context, multimodal understanding
  - OpenCode: Code generation, debugging, refactoring
  - Codex: Code translation, boilerplate generation
- Updates mappings based on performance feedback

### Cross-Validation
- For critical decisions (architectural changes, security modifications), requires consensus between multiple IAs
- Implements voting mechanisms or confidence scoring
- Flags disagreements for human review

### Failover & Resilience
- Automatically switches IAs on rate limits, errors, or performance degradation
- Implements retry strategies with exponential backoff
- Provides fallback to lower-cost IAs when appropriate

### Quality Gates
- Validates that IA outputs meet minimum standards before proceeding
- Checks for hallucinations, inconsistencies, or safety violations
- Ensures generated code follows FlashBox conventions

## Integration with Chief Engineer

The Chief Engineer Supreme Skill integrates this layer through:

1. **Pre-processing**: Before skill selection, consults AI Governance for IA assignment
2. **Execution wrapping**: Uses selected IA for skill operations with cost tracking
3. **Post-processing**: Validates outputs using cross-validation and quality gates
4. **Feedback loop**: Records performance data to improve future assignments

## Internal Components

### ia-selector.sh
Script that determines optimal IA for a given task type and context.

### cost-tracker.sh
Monitors and reports IA usage costs.

### capability-registry.json
Mapping of task types to IA specialties and performance scores.

### cross-validator.sh
Implements consensus mechanisms for critical decisions.

### quality-gates.sh
Validates IA outputs against FlashBox standards.

## Usage Note

This skill is marked as internal. Users should interact with the Chief Engineer Supreme Skill, which will automatically engage the AI Governance Layer as needed.

Do not invoke this skill directly; it is designed to be used as a layer by other skills, primarily the Chief Engineer.