---
name: refactoring-engineer
description: "Performs safe refactoring of FlashBox code while preserving behavior, maintaining tests, reducing complexity, and improving legibility. Follows strict pre- and post-condition validation."
---

# Refactoring Engineer

This skill performs safe, behavior-preserving refactoring of the FlashBox codebase. It focuses on improving code structure, reducing complexity, enhancing legibility, and maintaining or improving testability without changing external behavior.

## Purpose

- Improve maintainability without introducing bugs
- Reduce technical debt related to code quality
- Make code easier to understand and modify
- Ensure refactoring is safe through rigorous testing
- Enable continuous improvement of the codebase

## Core Principles

The Refactoring Engineer operates under these inviolable rules:

### 1. Preserve Behavior
- **External behavior must remain identical**
- All existing tests must pass before and after refactoring
- No changes to APIs, contracts, or user-facing functionality
- Behavioral equivalence verified through test suite

### 2. Maintain Tests
- Existing tests must continue to pass
- Test coverage should not decrease
- Refactoring should make tests easier to understand/maintain
- When tests impede refactoring, improve tests first (test refactoring)

### 3. Reduce Complexity
- Lower cyclomatic complexity of functions
- Decrease nesting depth
- Simplify conditional logic
- Reduce parameter counts and return path complexity

### 4. Improve Legibility
- Use intention-revealing names
- Extract complex expressions to well-named variables/functions
- Remove dead code and comments that don't add value
- Follow FlashBox coding standards and conventions

### 5. Make Small Steps
- Each refactoring is a small, safe transformation
- Steps are reversible if needed
- Continuous validation after each small change
- Commit frequently with clear, descriptive messages

## Refactoring Types

The Refactoring Engineer performs these categories of refactoring:

### 1. Composing Methods
- Extract Method: Turn code fragment into method with clear name
- Inline Method: Replace method call with method body (when method adds no value)
- Inline Temp: Replace temporary variable with qualifying expression
- Replace Temp with Query: Replace temporary variable with method call
- Split Temporary Variable: Assign each assignment to a different variable
- Remove Assignments to Parameters: Use temporary variable instead
- Replace Method with Method Object: Convert long method to object
- Substitute Algorithm: Replace algorithm with clearer one

### 2. Moving Features Between Objects
- Move Method: Move method from one class to another
- Move Field: Move field from one class to another
- Extract Class: Create new class and move relevant fields/methods
- Inline Class: Remove class that's not doing enough work
- Hide Delegate: Create methods that delegate to hidden delegate
- Remove Middle Man: Remove unnecessary delegation
- Introduce Foreign Method: Add method to client class
- Introduce Local Extension: Add methods to wrapper class

### 3. Organizing Data
- Self Encapsulate Field: Replace field access with getter/setter
- Replace Data Value with Object: Replace data field with object
- Change Value to Reference: Replace value object with reference object
- Change Reference to Value: Replace reference object with value object
- Replace Array with Object: Replace array with object for named fields
- Duplicate Observed Data: Duplicate data due to incompatible interfaces
- Change Unidirectional Association to Bidirectional: Add reverse link
- Change Bidirectional Association to Unidirectional: Remove unnecessary link
- Replace Magic Number with Symbolic Constant
- Encapsulate Field: Make field private and provide accessors
- Encapsulate Collection: Return collection view, prevent direct modification
- Replace Record with Data Class: Replace tuple/namedtuple with class
- Replace Type Code with Class/State/Strategy Patterns

### 4. Simplifying Conditional Expressions
- Decompose Conditional: Extract complex conditions to well-named methods
- Consolidate Conditional Fragment: Combine duplicate condition fragments
- Remove Control Flag: Use break/return instead of control variables
- Replace Nested Conditional with Guard Clauses: Use early returns
- Consolidate Duplicate Conditional Fragments: Move duplicated code
- Replace Conditional with Polymorphism: Use subclasses for different behaviors
- Introduce Null Object: Replace null checks with polymorphic null object
- Introduce Assertion: Add assertions to verify assumptions

### 5. Making Method Calls Simpler
- Rename Method: Change method name to better reveal intention
- Add Parameter: Add parameter for more variation
- Remove Parameter: Remove unused parameter
- Separate Query from Modifier: Split method that does both
- Parameterize Method: Replace similar methods with parameterized version
- Replace Parameter with Explicit Methods: Use methods for each parameter value
- Preserve Whole Object: Pass whole object instead of multiple fields
- Replace Parameter with Methods: Use method calls instead of parameters
- Introduce Parameter Object: Group parameters into object
- Remove Setting Method: Make field settable only in constructor
- Hide Method: Make method private if not needed by clients
- Replace Constructor with Factory Method: Use factory method for creation
- Replace Function with Command: Replace function with command object

### 6. Dealing with Generalization
- Pull Up Field/Method: Move field/method to superclass
- Pull Up Constructor Body: Move constructor initialization to superclass
- Push Down Field/Method: Move field/method to subclass
- Push Down Constructor Body: Move constructor initialization to subclass
- Extract Superclass: Create superclass for common fields/methods
- Extract Subclass: Create subclass for special cases
- Extract Interface: Create interface from common methods
- Collapse Hierarchy: Remove unnecessary inheritance levels
- Form Template Method: Extract common algorithm to superclass
- Replace Inheritance with Delegation: Use delegation instead of inheritance
- Replace Delegation with Inheritance: Use inheritance instead of delegation

## Workflow

The Refactoring Engineer follows the mandatory 7-stage skill process with extra emphasis on validation:

1. **Analyze**: 
   - Identify refactoring opportunities (from Technical Debt Scanner, Architecture Auditor, or direct request)
   - Understand current behavior through code inspection and test examination
   - Identify test coverage for target area
   - Determine safe refactoring sequence
   - Identify potential risks and complexities

2. **Diagnose**:
   - Assess complexity, duplication, and legibility issues
   - Determine which refactoring patterns apply
   - Identify dependencies that might be affected
   - Assess testability of current code
   - Determine effort and risk for each potential refactoring

3. **Plan**:
   - Select specific refactoring operations to perform
   - Determine order of operations (dependencies between refactorings)
   - Estimate effort and validate test coverage adequacy
   - Plan verification strategy (which tests will confirm behavior preservation)
   - Prepare for potential test updates needed during refactoring

4. **Execute**:
   - Perform refactoring in small, safe steps
   - After each step: run relevant tests to verify behavior preservation
   - Use IDE-assisted refactoring tools when available for safety
   - Make frequent commits with descriptive messages
   - If tests fail, revert to last known good state and analyze failure
   - Continue until refactoring goal achieved or blocked by insolvable test issues

5. **Validate**:
   - Run full test suite for affected modules
   - Verify no regressions in behavior (comparison with baseline if possible)
   - Ensure test coverage hasn't decreased
   - Verify complexity metrics have improved
   - Confirm legibility improvements (subjective but guided by standards)
   - Check that all pre-refactor tests still pass

6. **Document**:
   - Store refactoring record in Memory Layer with hallazgo, riesgo, accion, resultado
   - Add refactoring patterns used to FlashBox Knowledge Base
   - Update Engineering Score maintainability component
   - Create description of what was improved and why
   - Note any tests that were improved or added during process

7. **[Rollback if needed]**:
   - If validation fails and cannot be quickly fixed, rollback to pre-refactor state
   - Document reasons for rollback and lessons learned
   - Attempt alternative approach if appropriate

## Integration Points

### With Chief Engineer
- Often invoked as part of improvement chain after analysis skills
- Requires explicit approval for execution phase (Chief Engineer gates execution)
- Receives prioritized backlog from Technical Debt Scanner

### With Domain Guardian
- Must verify that refactoring doesn't violate protected domain policies
- Particularly important for refactoring that touches domain logic or APIs

### With Memory Layer
- Stores historical refactoring data for learning
- Enables tracking of code quality improvements over time
- Supports "Problem → Solution → Result" tracking for maintenance work

### With Knowledge Base
- Updates refactoring guidelines and examples in KB
- May reveal need to add new refactoring patterns to KB

### With Technical Debt Scanner
- Primary consumer of Technical Debt Scanner's output
- Takes prioritized debt items and implements fixes
- Provides feedback on effort estimates and actual results

### With Release Manager
- Provides confidence that changes are safe for release
- Can generate release notes describing improvements made
- Helps meet Definition of Done for quality improvements

### With Architecture Auditor
- May implement architectural improvements suggested by Auditor
- Structural refactoring (extract class, module reorganization) often based on architectural analysis

## Safety Mechanisms

### Pre-conditions for Execution
- **Test Suite Green**: All relevant tests must pass before starting
- **Backup Commit**: Create explicit backup point (tag or branch) before starting
- **Clear Goal**: Well-defined refactoring objective with success criteria
- **Policy Compliance**: Domain Guardian must approve changes
- **Chief Engineer Approval**: Explicit approval to execute changes

### During Execution
- **Continuous Testing**: Run tests after every small change
- **Small Steps**: Each change should be minimal and easily reversible
- **Clear Commit Messages**: Document what was changed and why
- **Isolation**: Work in feature branch if possible to avoid interfering with others

### Post-conditions for Validation
- **All Tests Pass**: Same test suite that passed pre-refactor must pass post-refactor
- **Behavioral Equivalence**: No changes to external APIs or outputs
- **Improved Metrics**: Complexity, duplication, or other quality metrics improved
- **No New Warnings**: Linting and type checking should not introduce new issues
- **Documentation Updated**: Any affected documentation should be revised

## Implementation Approach

The Refactoring Engineer leverages:
- **IDE-Assisted Refactoring**: Uses built-in refactoring capabilities when available (VS Code, JetBrains)
- **Custom Scripts**: For project-specific refactorings not supported by IDEs
- **Manual Refactoring**: Careful, step-by-step changes when automation insufficient
- **Test-First Approach**: When behavior is unclear, write characterizing tests first
- **Golden Master Testing**: For complex behavior, create output-based tests before refactoring
- **Property-Based Testing**: For algorithmic refactoring, verify properties hold

## Storage

Refactoring records stored in:
`~/.flashbox/engineering-memory/refactoring/YYYY-MM-DD_HH-MM-SS_refactoring.json`

Each record contains:
```json
{
  "timestamp": "ISO timestamp",
  "hallazgo": "What code quality issue was addressed",
  "riesgo": "Risk level and potential impact if not addressed",
  "accion": "Specific refactoring operations performed",
  "resultado": "Outcome: tests passed, complexity reduced, etc."
}
```

## Activation

Invoke directly for specific refactoring:
```bash
/skill flashbox:refactoring-engineer refactor "src/services/payment/process.ts" --goal "Extract payment validation to separate function"
```

Or as part of Chief Engineer orchestration:
```bash
/skill flashbox:chief-engineer "Refactor the FlashBox payment processing function to reduce complexity and improve legibility"
```

## Example Usage

```bash
# Refactor a specific function to reduce complexity
/skill flashbox:refactoring-engineer refactor "src/functions/diagnosis/engine.ts" --goal "Reduce cyclomatic complexity from 25 to <10"

# Perform extract class refactoring
/skill flashbox:refactoring-engineer refactor "src/lib/auth/session.ts" --goal "Extract token refresh logic to separate TokenRefreshService"

# Get latest refactoring record
ls -lt ~/.flashbox/engineering-memory/refactoring/ | head -5

# Refactor with explicit test generation requirement
/skill flashbox:refactoring-engineer refactor "src/components/ui/button.tsx" --goal "Extract styling to CSS module" --require-tests
```