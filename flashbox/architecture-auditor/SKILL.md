---
name: architecture-auditor
description: "Analyzes FlashBox repository structure, boundaries, dependencies, and architectural compliance. Produces detailed Architecture Report with strengths, weaknesses, risks, technical debt, and recommendations."
---

# Architecture Auditor

This skill performs deep architectural analysis of the FlashBox codebase. It examines structure, boundaries, modules, dependencies, coupling/cohesion, layers, and domains to identify violations of architectural principles and technical debt.

## Purpose

- Provide comprehensive architectural assessment of FlashBox
- Identify architectural drift and deviation from intended architecture
- Detect technical debt related to structure and dependencies
- Recommend improvements to enhance maintainability, scalability, and clarity
- Serve as foundation for informed refactoring and evolution decisions

## Analysis Areas

### 1. Structure & Organization
- Folder hierarchy and naming conventions
- Separation of concerns (frontend/backend, UI/logic/data)
- Module boundaries and encapsulation
- Code grouping by feature vs. by type (and recommendation for feature-based)

### 2. Dependencies & Coupling
- Import/dependency analysis between modules
- Coupling metrics ( afferent/efferent coupling, instability )
- Detection of circular dependencies
- Identification of overly dependent or isolated modules

### 3. Layers & Architecture Compliance
- Adherence to layered architecture (presentation, application, domain, infrastructure)
- Clean Architecture principles (dependency rule: inner layers outer agnostic)
- Hexagonal/Ports and Adapters compliance where applicable
- Violations of layer boundaries

### 4. Cohesion & Modularity
- Module cohesion measurement (relatedness of responsibilities)
- God classes/functions detection
- Feature slicing quality
- Duplication analysis (code and logic)

### 5. Domain Integrity
- Bounded context alignment
- Ubiquitous language consistency
- Leakage of domain concepts across boundaries
- Proper encapsulation of business rules

### 6. Infrastructure Concerns
- Separation of infrastructure concerns (database, external APIs, etc.)
- Configuration management approach
- Separation of cross-cutting concerns (logging, monitoring, etc.)

## Detection Capabilities

The Architecture Auditor detects:

### Architectural Violations
- **Clean Architecture Violations**: Outer layers depending on inner layers
- **SOLID Principle Violations**: 
  - Single Responsibility: God classes/functions
  - Open/Closed: Difficulty extending without modifying
  - Liskov Substitution: Incompatible substitutions
  - Interface Segregation: Fat interfaces
  - Dependency Inversion: Dependencies on concretions
- **Layer Violations**: 
  - Presentation layer accessing database directly
  - Business logic in UI components
  - Infrastructure concerns in domain layer

### Technical Debt Indicators
- **Circular Dependencies**: Module A → B → C → A
- **Orphaned Code**: Unreachable/unused functions, classes, files
- **Dead Components**: Components/Services never instantiated
- **Duplicate Services**: Similar functionality in multiple places
- **God Modules**: Files with excessive responsibilities (>500 lines, >10 functions)
- **High Coupling**: Modules depending on too many others
- **Low Cohesion**: Modules with unrelated responsibilities

### Smells & Anti-patterns
- **Spaghetti Code**: Complex, tangled control flow
- **Shotgun Surgery**: Changes requiring edits in many places
- **Feature Envy**: Methods more interested in other classes' data
- **Data Clumps**: Groups of variables always passed together
- **Primitive Obsession**: Overuse of primitives instead of objects
- **Speculative Generality**: Unused abstraction layers

## Output Format

The Architecture Auditor produces a standardized Architecture Report:

```markdown
# Architecture Report - FlashBox
## Timestamp: YYYY-MM-DD HH:MM:SS
## Analyzed Path: [repository path]

## Fortalezas (Strengths)
- [List of architectural strengths observed]
- Example: Clear separation between frontend (Next.js) and backend (Firebase Functions)
- Example: Well-defined service boundaries in marketplace module

## Debilidades (Weaknesses)
- [List of architectural weaknesses observed]
- Example: UI components directly accessing Firestore in multiple places
- Example: Business logic scattered across cloud functions and frontend

## Riesgos (Risks)
- [List of risks introduced by current architecture]
- Example: High coupling between authentication and payment modules increases blast radius
- Example: Circular dependency between diagnosis and compatibility modules complicates testing

## Deuda Técnica (Technical Debt)
- [List of technical debt items with approximate effort to fix]
- Example: [ALTA] Firestore queries embedded in UI components (~3 días esfuerzo)
- Example: [MEDIA] Duplicate validation logic in rider and mechanic modules (~1.5 días)
- Example: [BAJA] Inconsistent naming conventions across modules (~0.5 días)

## Recomendaciones (Recommendations)
- [Prioritized list of architectural improvement recommendations]
- Example: [ALTA] Extract Firestore access to repository layer in src/lib/firebase/repositories/
- Example: [ALTA] Create shared validation service in src/lib/validation/
- Example: [MEDIA] Implement domain events to decouple diagnosis from compatibility

## Prioridad (Priority)
- [Overall architectural priority score and recommended focus areas]
- Example: Arquitectura: 72/100 - Enfocar en desacoplamiento y capas claras
- Example: Próximos pasos: 1. Capa de repositorios, 2. Servicio de validación compartida
```

## Workflow

The Architecture Auditor follows the mandatory 7-stage skill process:

1. **Analyze**: 
   - Read and parse entire repository structure
   - Build dependency graph (ES/TS imports, Firebase functions calls, etc.)
   - Measure coupling, cohesion, and complexity metrics
   - Identify layers and boundary violations

2. **Diagnose**:
   - Compare actual architecture against intended/ideal architecture
   - Identify violations, debt indicators, and smells
   - Assess risk and impact of each finding
   - Determine root causes of architectural issues

3. **Plan**:
   - Prioritize findings by risk, impact, and effort to fix
   - Generate specific, actionable recommendations
   - Estimate effort for each recommendation
   - Consider dependencies between recommendations

4. **Execute**:
   - *Note: Architecture Auditor is primarily analytical. Execution phase creates:*
     - Detailed report file in ~/.flashbox/architecture-reports/
     - Optional: Dependency graph visualization
     - Optional: Metrics dashboard data

5. **Validate**:
   - Verify report completeness and accuracy
   - Check that all major modules were analyzed
   - Confirm metrics are within expected ranges
   - Validate that recommendations address identified issues

6. **Document**:
   - Store report in Memory Layer with hallazgo, riesgo, accion, resultado structure
   - Add to FlashBox Knowledge Base if reveals new domain insights
   - Update Engineering Score architecture component
   - Create executive summary for stakeholders

7. **[Rollback if needed]**:
   - Not typically needed for pure analysis skill
   - If file creation fails, clean up partial outputs

## Integration Points

### With Chief Engineer
- Called as part of orchestrated skill chain (often first step)
- Provides architectural context for decision-making
- Feeds into Engineering Score (architecture component)

### With Domain Guardian
- Ensures recommendations don't violate protected domain policies
- Flags if proposed architectural changes would break core domains

### With Memory Layer
- Stores analysis results as historical context
- Enables tracking of architectural improvement/degradation over time

### With Knowledge Base
- Updates architectural patterns and guidelines in KB
- May reveal need to add new domain concepts to KB

### With Technical Debt Scanner
- Complementary: Architecture focuses on structural debt, Technical Debt Scanner on code-level debt
- Often run in sequence: Architecture → Technical Debt → Refactoring

## Implementation Approach

Analysis performed using:
- **Static Analysis**: AST parsing (via @babel/parser or typescript-eslint)
- **Dependency Graph**: Module import/resolution analysis
- **Metrics Calculation**: Coupling, cohesion, complexity, size metrics
- **Pattern Matching**: Known architectural violation patterns
- **Heuristic Scoring**: Rule-based assessment of architectural quality

## Storage

Reports stored in:
`~/.flashbox/architecture-reports/YYYY-MM-DD_HH-MM-SS_architecture-report.md`

Latest report symlinked to:
`~/.flashbox/architecture-reports/LATEST.md`

## Activation

Invoke directly:
```bash
/skill flashbox:architecture-auditor
```

Or as part of Chief Engineer orchestration:
```bash
/skill flashbox:chief-engineer "Analyze the FlashBox architecture and provide improvement recommendations"
```

## Example Usage

```bash
# Full architectural analysis
/skill flashbox:architecture-auditor

# Analyze specific subsystem (if supported by implementation)
/skill flashbox:architecture-auditor --scope src/services/marketplace

# Get latest report
cat ~/.flashbox/architecture-reports/LATEST.md

# Generate dependency graph (if feature implemented)
/skill flashbox:architecture-auditor --graph --output architecture-graph.dot
```