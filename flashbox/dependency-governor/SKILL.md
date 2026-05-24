---
name: dependency-governor
description: "Monitors and manages FlashBox dependencies including obsolete packages, security vulnerabilities, compatibility risks, and update impact. Outputs prioritized dependency update recommendations."
---

# Dependency Governor

This skill manages the dependencies of the FlashBox project. It identifies obsolete dependencies, security vulnerabilities, compatibility issues, and evaluates the risk and impact of updating dependencies to newer versions.

## Purpose

- Keep dependencies secure and up-to-date
- Minimize risk associated with dependency updates
- Ensure license compatibility
- Provide data-driven recommendations for dependency management
- Reduce technical debt from outdated or problematic dependencies

## Analysis Areas

### 1. Security Vulnerabilities
- Known CVEs in dependencies
- Severity levels (critical, high, medium, low)
- Exploit availability and patch status
- Transitive dependency vulnerabilities

### 2. Obsolescence & Maintenance
- Deprecated packages
- Unmaintained projects (no recent commits/releases)
- Low adoption or community activity
- Superior alternatives available

### 3. Compatibility & Stability
- Breaking changes in new versions
- Peer dependency conflicts
- Engine version incompatibility (Node.js, etc.)
- Platform-specific issues

### 4. Licensing & Legal
- License compatibility (GPL, proprietary, etc.)
- License changes in new versions
- Copyright and attribution requirements
- Potential legal risks

### 5. Performance & Size
- Impact on bundle size
- Performance characteristics
- Memory usage implications
- Update frequency and churn

## Detection Capabilities

The Dependency Governor identifies:

### Critical Issues
- **Active Security Vulnerabilities**: Dependencies with known exploits and no patch
- **License Conflicts**: Incompatible licenses that prevent distribution
- **Deprecated Security Packages**: Packages replaced due to security issues
- **Malicious Packages**: Dependencies found to contain malware

### High-Risk Issues
- **High Severity Vulnerabilities**: CVEs with high impact but patches available
- **Major Version Behind**: Significant lag causing compatibility risks
- **Unmaintained Critical Dependencies**: No recent updates for essential packages
- **Peer Dependency Conflicts**: Incompatible versions required by different packages

### Medium/Low Risk Issues
- **Minor Version Behind**: Safe to update but improvements available
- **Package Size Concerns**: Large dependencies with lighter alternatives
- **Deprecation Warnings**: Functions marked deprecated but still functional
- **Maintenance Cadence**: Infrequent updates indicating potential abandonment

## Output Format

The Dependency Governor produces a standardized Dependency Report:

```markdown
# Dependency Report - FlashBox
## Timestamp: YYYY-MM-DD HH:MM:SS
## Scope: [package.json or lockfile analyzed]
## Baseline: [current versions vs. latest]

## 📊 Summary
- **Total Dependencies**: X (production: Y, dev: Z)
- **Analysis Type**: [package.json, lockfile, or both]
- **Security Findings**: Critical: A, High: B, Medium: C, Low: D
- **Maintenance Status**: Active: X%, Warning: Y%, Deprecated: Z%
- **Update Opportunity**: [e.g., 60% of dependencies have updates available]

## 🔴 Critical Issues (Address Immediately)
| ID | Dependency | Current | Latest | Issue Type | Risk | Recommended Action |
|----|------------|---------|--------|------------|------|-------------------|
| DEP-001 | lodash | 4.17.20 | 4.17.21 | Prototype Pollution (CVE-2021-XXXX) | Critical | Update to 4.17.21 or higher |
| DEP-002 | firebase-tools | 11.2.0 | 13.0.0 | Multiple security fixes | Critical | Update to latest stable |
| DEP-003 | left-pad | 1.3.0 | N/A | Package deprecated/unmaintained | High | Replace with native alternative |

## 🟠 High-Risk Issues (Plan for Next Sprint)
| ID | Dependency | Current | Latest | Issue Type | Risk | Recommended Action |
|----|------------|---------|--------|------------|------|-------------------|
| DEP-004 | express | 4.17.1 | 4.18.2 | Security patches available | High | Update to 4.18.x |
| DEP-005 | mongoose | 5.13.0 | 6.0.0 | Major version breaking changes | Medium | Plan migration to v6 |
| DEP-006 | webpack | 4.44.0 | 5.75.0 | Performance improvements | Medium | Evaluate upgrade path |

## 🟡 Medium/Low Risk Issues (Address in Maintenance)
| ID | Dependency | Current | Latest | Issue Type | Risk | Recommended Action |
|----|------------|---------|--------|------------|------|-------------------|
| DEP-007 | moment | 2.29.1 | 2.29.4 | Minor bug fixes | Low | Update to latest patch |
| DEP-008 | axios | 0.21.1 | 0.27.2 | Feature improvements | Low | Update for better TypeScript support |
| DEP-009 | jest | 26.6.0 | 28.1.0 | Testing framework improvements | Low | Consider update for newer features |

## 💰 Cost & Impact Analysis
- **Security Risk Level**: [e.g., High - 2 critical vulnerabilities]
- **Update Effort Estimate**: [e.g., 3 days for all critical/high]
- **Breaking Change Risk**: [e.g., Medium - 3 dependencies with major version gaps]
- **Performance Impact**: [e.g., Potential 10% bundle size reduction]
- **License Compliance**: [e.g., All licenses compatible]

## 📈 Trends (if historical data available)
- **Security Change Since Last Scan**: [e.g., -1 critical (improving)]
- **New Vulnerabilities Introduced**: [e.g., 0]
- **Dependencies Updated**: [e.g., 4 updated since last scan]
- **Deprecated Packages**: [e.g., 1 newly deprecated]

## 🎯 Recommendations
### Immediate Actions (< 1 día)
1. [DEP-001] Update lodash to fix prototype pollution vulnerability
2. [DEP-002] Update firebase-tools for security patches
3. [DEP-003] Replace left-pad with native String.prototype.padStart

### Planned Updates (1-3 días esfuerzo)
1. [DEP-004] Update express to latest stable
2. [DEP-005] Begin migration plan for mongoose v6
3. [DEP-006] Evaluate webpack 5 upgrade for performance gains

### Investigative Efforts
1. [DEP-007] Review moment.js usage for potential replacement with lighter alternative
2. [DEP-008] Assess axios update benefits vs. stability
3. [DEP-009] Evaluate Jest update for testing improvements

## 🔧 Configuration
The governor uses configuration from:
`~/.flashbox/config/dependency-governor.yml`

Includes:
- Vulnerability sources (npm advisory, OSV, etc.)
- License compatibility matrix
- Update policies (automatic patch, manual major)
- Ignore lists for known false positives
- Effort estimation heuristics

## Workflow

The Dependency Governor follows the mandatory 7-stage skill process:

1. **Analyze**: 
   - Read package.json and/or lockfile (package-lock.json, yarn.lock)
   - Query vulnerability databases (npm audit, OSV, GitHub Advisories)
   - Check latest versions from npm registry
   - Analyze license information from package metadata
   - Determine maintenance status (last commit, release frequency)
   - Identify peer dependency conflicts
   - Check for deprecated packages via npm deprecations

2. **Diagnose**:
   - Classify each dependency issue by type and severity
   - Assess exploitability and impact of vulnerabilities
   - Estimate effort required for updates (patch, minor, major)
   - Evaluate breaking change risk and migration complexity
   - Determine license compliance status
   - Identify update opportunities and risks

3. **Plan**:
   - Prioritize actions by risk, effort, and impact
   - Group related updates (e.g., all security patches together)
   - Estimate total effort for different timeframes
   - Create update schedule considering dependencies between packages
   - Plan for breaking changes with migration strategies

4. **Execute**:
   - *Note: Dependency Governor is primarily analytical. Execution phase creates:*
     - Detailed dependency report file in ~/.flashbox/dependency-reports/
     - Optional: Automated pull requests for safe updates (patch versions)
     - Optional: Update scripts or migration guides
     - Optional: License compliance report

5. **Validate**:
   - Verify analysis completeness (all dependencies checked)
   - Check that risk assessments are consistent with sources
   - Confirm that recommended updates actually resolve issues
   - Validate that false positives are minimized (e.g., not flagging patched versions)

6. **Document**:
   - Store report in Memory Layer with hallazgo, riesgo, accion, resultado structure
   - Add dependency management guidelines to FlashBox Knowledge Base
   - Update Engineering Score delivery_velocity component (indirectly via stability)
   - Create executive summary for tech leads and security officers

7. **[Rollback if needed]**:
   - Not typically needed for pure analysis skill
   - If any automated updates were applied and caused issues, revert via git

## Integration Points

### With Chief Engineer
- Often invoked as part of maintenance or security initiatives
- Provides data for risk assessment and update planning
- Feeds into overall system health and stability metrics

### With Domain Guardian
- Ensures dependency updates don't violate protected domain policies
- Particularly important for updates that change APIs or behavior

### With Memory Layer
- Stores dependency reports as historical context for tracking improvement/degradation
- Enables "Problem → Solution → Result" learning for dependency management
- Helps identify recurring dependency issues

### With Knowledge Base
- Updates dependency guidelines and best practices in KB
- Maintains list of approved alternatives and migration patterns

### With Security Auditor
- Complementary: Dependency Governor focuses on dependency vulnerabilities, Security Auditor on code/config
- Natural pipeline: Dependency Governor → Security Auditor (for validation) → Refactoring Engineer (if code changes needed)

### With Release Manager
- Provides input for dependency checklist in release validation
- Can block releases if critical vulnerabilities present
- Helps balance feature work with dependency maintenance

## Implementation Approach

Analysis performed using:
- **Package Manifest Reading**: 
  - Parse package.json for dependencies, devDependencies, peerDependencies
  - Read lockfiles for exact versions and resolved integrity
- **Vulnerability Scanning**:
  - npm audit (or similar) for known vulnerabilities
  - Open Source Vulnerabilities (OSV) database
  - GitHub Advisory Database
  - Commercial vulnerability feeds (if configured)
- **Metadata Analysis**:
  - npm package metadata for version history, timestamps
  - Repository information for maintenance assessment
  - License data from package metadata
- **Registry Queries**:
  - Latest version information from npm registry
  - Download statistics and popularity metrics
  - Dependency trees and peer dependency analysis

## Storage

Reports stored in:
`~/.flashbox/dependency-reports/YYYY-MM-DD_HH-MM-SS_dependency-report.md`

Latest report symlinked to:
`~/.flashbox/dependency-reports/LATEST.md`

## Activation

Invoke directly:
```bash
/skill flashbox:dependency-governor
```

Or as part of Chief Engineer orchestration:
```bash
/skill flashbox:chief-engineer "Analyze FlashBox dependencies and provide update recommendations"
```

## Example Usage

```bash
# Full dependency analysis
/skill flashbox:dependency-governor

# Focus on production dependencies only
/skill flashbox:dependency-governor --prod-only

# Get latest report
cat ~/.flashbox/dependency-reports/LATEST.md

# Generate PRs for safe updates (if feature implemented)
/skill flashbox:dependency-governor --auto-pr --label "dependencies"

# Check only for security vulnerabilities
/skill flashbox:dependency-governor --security-only
```