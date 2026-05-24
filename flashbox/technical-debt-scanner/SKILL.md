---
name: technical-debt-scanner
description: "Locates and classifies technical debt in FlashBox including TODO/FIXME/HACK comments, duplicated code, giant functions/files, unused imports, and unused dependencies. Outputs prioritized technical debt inventory."
---

# Technical Debt Scanner

This skill systematically scans the FlashBox codebase to identify and classify technical debt. It focuses on code-level debt items that affect maintainability, readability, and development velocity.

## Purpose

- Identify maintainability issues before they accumulate
- Provide actionable backlog for refactoring efforts
- Quantify technical debt to inform prioritization decisions
- Track debt reduction over time
- Support continuous improvement by making debt visible

## Detection Categories

The Technical Debt Scanner identifies debt in these categories:

### 1. Comment Debt
- **TODO**: Features or improvements planned but not implemented
- **FIXME**: Known issues that need fixing
- **HACK**: Temporary solutions that should be replaced
- **XXX**: Other alert comments indicating problems

### 2. Code Duplication
- **Exact Duplication**: Identical code blocks (≥6 lines)
- **Near Duplication**: Similar code with minor variations
- **Structural Duplication**: Similar control flow or logic patterns

### 3. Size & Complexity Debt
- **Giant Functions**: Functions exceeding length or complexity thresholds
- **Giant Files**: Files with excessive lines of code
- **Deep Nesting**: Excessive indentation levels indicating complex logic
- **High Cyclomatic Complexity**: Functions with many decision points

### 4. Import & Dependency Debt
- **Unused Imports**: Imported modules/functions not used in file
- **Unused Dependencies**: Package dependencies not used anywhere in project
- **Outdated Dependencies**: Packages with newer versions available (security or feature updates)
- **Unnecessary Imports**: Imports that could be removed or consolidated

### 5. Architecture Debt (Overlap with Architecture Auditor)
- **God Classes/Files**: Classes or files with too many responsibilities
- **Feature Envy**: Methods that seem more interested in another class's data
- **Inappropriate Intimacy**: Classes that know too much about each other's internals
- **Message Chains**: Long chains of method calls (train wrecks)

### 6. Test Debt
- **Missing Tests**: Lack of test coverage for changed or critical code
- **Flaky Tests**: Tests that pass/fail non-deterministically
- **Slow Tests**: Tests that significantly slow down the test suite
- **Complex Tests**: Tests that are hard to understand or maintain

## Detection Thresholds

The scanner uses configurable thresholds (can be adjusted in configuration):

### Comment Debt
- Any TODO/FIXME/HACK/XXX comment is flagged

### Code Duplication
- Minimum block size: 6 lines
- Similarity threshold: 70% for near duplication

### Size & Complexity
- Giant Function: >50 lines OR >15 cyclomatic complexity
- Giant File: >500 lines
- Deep Nesting: >4 levels of indentation
- High Complexity: >10 cyclomatic complexity

### Import & Dependency
- Any unused import is flagged
- Any unused dependency in package.json is flagged
- Outdated: Any dependency where latest version > current version (excluding major version bumps if configured)

### Test Debt
- Missing Tests: No test file for a source file (or <80% coverage)
- Flaky: Test fails/passes in <100% of last 10 runs
- Slow: Test takes >2 seconds to run
- Complex: Test function >50 lines or >10 cyclomatic complexity

## Output Format

The Technical Debt Scanner produces a standardized Technical Debt Report:

```markdown
# Technical Debt Report - FlashBox
## Timestamp: YYYY-MM-DD HH:MM:SS
## Scope: [scanned paths]
## Thresholds Used: [summary of thresholds applied]

## 📊 Summary
- **Total Debt Items**: X
- **By Severity**: Crítica: A, Alta: B, Media: C, Baja: D
- **By Category**: Comment: X, Duplication: Y, Size/Complexity: Z, etc.
- **Estimated Total Effort**: [e.g., 12.5 días]
- **Debt Ratio**: [e.g., 15%] (effort to fix / estimated development capacity)

## 🔴 Crítica (Address Immediately)
| ID | Type | Location | Description | Estimated Effort |
|----|------|----------|-------------|------------------|
| TD-001 | Giant Function | src/functions/payment/process.ts:45 | Function `processPayment` is 120 lines with CC of 25 | 0.5 días |
| TD-002 | Duplication | src/components/ui/button.tsx:20 & src/components/ui/submit-button.tsx:15 | Identical button styling logic (12 lines) | 0.25 días |
| TD-003 | Unused Dependency | package.json | `lodash` v4.17.20 is not imported anywhere | 0.1 días (removal) |

## 🟠 Alta (Plan for Next Sprint)
| ID | Type | Location | Description | Estimated Effort |
|----|------|----------|-------------|------------------|
| TD-004 | TODO | src/services/diagnosis/engine.ts:120 | Implement confidence threshold tuning | 1.0 días |
| TD-005 | Deep Nesting | src/lib/compatibility/checker.ts:80 | Nesting level of 6 in validation function | 0.5 días |
| TD-006 | Outdated Dependency | package.json | `firebase` v9.6.11 → v9.23.0 (security fix) | 0.25 días |

## 🟡 Media (Address in Maintenance)
| ID | Type | Location | Description | Estimated Effort |
|----|------|----------|-------------|------------------|
| TD-007 | FIXME | src/lib/auth/session.ts:45 | Handle token refresh edge case | 0.5 días |
| TD-008 | Giant File | src/components/ui/index.ts | File has 320 lines (consider splitting) | 0.75 días |
| TD-009 | Unused Import | src/pages/dashboard.tsx:5 | Unused import of `useEffect` from react | 0.1 días |

## 🔵 Baja (Address Opportunistically)
| ID | Type | Location | Description | Estimated Effort |
|----|------|----------|-------------|------------------|
| TD-010 | XXX | src/utils/formatters.ts:10 | Review this formatting logic for i18n readiness | 0.25 días |
| TD-011 | Low Complexity | src/components/Footer.tsx | Simple component, consider making it more reusable | 0.25 días |

## 📈 Trends (if historical data available)
- **Debt Change Since Last Scan**: [e.g., -2.3 días (improving)]
- **New Debt Introduced**: [e.g., 0.8 días]
- **Debt Removed**: [e.g., 3.1 días]
- **Top Increasing Category**: [e.g., Comment Debt (+1.2 días)]

## 🎯 Recommendations
### Quick Wins (< 0.5 días effort)
1. [TD-003] Remove unused lodash dependency
2. [TD-009] Remove unused useEffect import
3. [TD-010] Review formatting logic for i18n

### High Impact (0.5-2.0 días esfuerzo)
1. [TD-001] Refactor giant payment processing function
2. [TD-002] Extract button styling to shared component
3. [TD-005] Simplify deep nesting in compatibility checker

### Strategic Investment (> 2.0 días esfuerzo)
1. [TD-008] Split large UI index file into logical components
2. [Refactor] Implement proper authentication token refresh flow
3. [Architecture] Introduce shared validation service to reduce duplication

## 🔧 Configuration
The scanner uses thresholds from:
`~/.flashbox/config/technical-debt-scanner.yml`

Thresholds can be adjusted per project or team preferences.

## Workflow

The Technical Debt Scanner follows the mandatory 7-stage skill process:

1. **Analyze**: 
   - Traverse all JavaScript/TypeScript files in specified paths
   - Parse AST to identify functions, classes, imports, comments
   - Run duplication detection algorithms (token-based or AST-based)
   - Check package.json for used vs. declared dependencies
   - Calculate complexity metrics (cyclomatic, lines, nesting)
   - Identify test files and correlate with source files for coverage gaps

2. **Diagnose**:
   - Classify each finding by type and severity
   - Estimate effort to remediate based on historical data or heuristics
   - Identify debt clusters (hotspots where multiple debt types coincide)
   - Assess impact on maintainability, bug velocity, and development speed
   - Determine root causes (rushing, lack of standards, knowledge loss)

3. **Plan**:
   - Prioritize findings by severity, effort, and impact
   - Group related fixes for efficiency (e.g., fix all duplication in a module)
   - Estimate total effort for different timeframes (quick wins, sprint, quarter)
   - Consider dependencies between debt items (fix A before B)

4. **Execute**:
   - *Note: Technical Debt Scanner is primarily analytical. Execution phase creates:*
     - Detailed debt report file in ~/.flashbox/debt-reports/
     - Optional: Automated fix pull requests for simple issues (unused imports, simple TODOs)
     - Optional: Debt heatmap visualization
     - Optional: Updated configuration based on scan results

5. **Validate**:
   - Verify scan completeness (all targeted files processed)
   - Check that effort estimates are reasonable and consistent
   - Confirm that auto-generated fixes (if any) actually resolve the debt
   - Validate that false positives are minimized (e.g., not flagging legitimate TODOs)

6. **Document**:
   - Store report in Memory Layer with hallazgo, riesgo, accion, resultado structure
   - Add debt patterns and remediation guidelines to FlashBox Knowledge Base
   - Update Engineering Score maintainability component
   - Create executive summary for product and engineering leads

7. **[Rollback if needed]**:
   - Not typically needed for pure analysis skill
   - If any automated fixes were applied and caused issues, revert via git

## Integration Points

### With Chief Engineer
- Often invoked after Architecture Auditor to identify code-level debt
- Provides concrete items for improvement backlog
- Feeds into Engineering Score (maintainability component)

### With Domain Guardian
- Ensures remediation suggestions don't violate protected domain policies
- Can suggest debt remediation approaches that comply with policies

### With Memory Layer
- Stores debt reports as historical context for tracking improvement/degradation
- Enables "Problem → Solution → Result" learning for debt items
- Helps identify recurring debt patterns

### With Knowledge Base
- Updates coding standards and best practices in KB
- May reveal need to add new refactoring patterns to KB

### With Refactoring Engineer
- Output directly feeds Refactoring Engineer's backlog
- Refactoring Engineer can take prioritized debt items and implement fixes
- Creates a natural pipeline: Scan → Prioritize → Refactor → Validate

### With Release Manager
- Provides input for Definition of Done (debt reduction commitments)
- Can block releases if critical debt exceeds thresholds
- Helps balance feature work with debt reduction

## Implementation Approach

Analysis performed using:
- **AST Parsing**: 
  - TypeScript/JavaScript via @typescript-eslint/parser or similar
  - Custom rules for comment detection, unused imports, etc.
- **Duplication Detection**:
  - Token-based (like PMD CPD) or AST-based similarity
  - Configurable thresholds for block size and similarity
- **Complexity Calculation**:
  - Cyclomatic complexity (decision points + 1)
  - Halstead complexity measures (optional)
  - Nesting depth analysis
- **Dependency Analysis**:
  - Parse package.json and compare with actual imports/usage
  - Check npm registry for latest versions (if online)
- **Test Correlation**:
  - Match test files to source files by naming/convention
  - Parse test files to count assertions, identify test functions

## Storage

Reports stored in:
`~/.flashbox/debt-reports/YYYY-MM-DD_HH-MM-SS_debt-report.md`

Latest report symlinked to:
`~/.flashbox/debt-reports/LATEST.md`

## Activation

Invoke directly:
```bash
/skill flashbox:technical-debt-scanner
```

Or as part of Chief Engineer orchestration:
```bash
/skill flashbox:chief-engineer "Scan FlashBox for technical debt and provide a prioritized remediation backlog"
```

## Example Usage

```bash
# Full technical debt scan
/skill flashbox:technical-debt-scanner

# Scan with custom thresholds (if supported)
/skill flashbox:technical-debt-scanner --max-function-length 30 --min-duplication-size 10

# Get latest report
cat ~/.flashbox/debt-reports/LATEST.md

# Generate JIRA tickets for debt items (if feature implemented)
/skill flashbox:technical-debt-scanner --format jira --output debt-tickets.json

# Focus on specific area
/skill flashbox:technical-debt-scanner --scope src/services/payment
```