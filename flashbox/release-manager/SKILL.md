---
name: release-manager
description: "Validates if a FlashBox version can be released to production by checking build, tests, lint, security, performance, dependencies, and migrations. Outputs clear Release Status with blocking reasons."
---

# Release Manager

This skill validates whether a FlashBox version meets the criteria for release to production. It executes a comprehensive checklist covering build status, test coverage, linting, security scanning, performance benchmarks, dependency health, and migration safety to determine release readiness.

## Purpose

- Prevent releases that could introduce instability, security issues, or performance regressions
- Provide objective criteria for release decisions
- Automate release gatekeeping to reduce human error
- Ensure compliance with quality standards before user exposure
- Maintain trust in the FlashBox platform through predictable, stable releases

## Release Checklist

The Release Manager validates these areas:

### 1. Build Status
- Production build succeeds without errors
- Bundle size within acceptable thresholds (with documented exceptions)
- All required assets generated and optimized
- No build warnings that indicate potential issues

### 2. Test Suite
- All unit, integration, and end-to-end tests pass
- Test coverage meets minimum thresholds for changed files
- No new test failures introduced
- Test performance within acceptable limits (no significant slowdowns)

### 3. Code Quality
- Linting passes with no new errors
- Type checking (TypeScript) shows no new errors
- Code formatting complies with project standards
- No new warnings from static analysis tools

### 4. Security
- No new high/critical security vulnerabilities introduced
- Dependency scan shows no new risky packages
- Custom security rules pass (if applicable)
- Security audit of changes shows no regressions

### 5. Performance
- No significant regressions in key performance indicators (latency, throughput, etc.)
- Bundle size changes within acceptable limits
- Critical user flows meet performance benchmarks
- No new performance anti-patterns introduced

### 6. Dependencies
- No outdated dependencies with known security vulnerabilities
- License compliance maintained (no problematic new licenses)
- Dependencies are compatible with each other and target platforms
- No breaking changes in dependencies that aren't accounted for

### 7. Migrations & Data
- Database migrations are backward compatible or have rollback plans
- Schema changes don't break existing data or queries
- Migration scripts tested and validated
- Data migration scripts (if any) are safe and reversible

### 8. Feature Completeness
- All features intended for the release are implemented and tested
- No incomplete features or feature flags left in undesirable states
- Documentation updated for user-facing changes
- Release notes accurately reflect changes

## Output Format

The Release Manager produces a standardized Release Status report:

```markdown
# Release Status - FlashBox
## Timestamp: YYYY-MM-DD HH:MM:SS
## Commit: [commit hash being evaluated]
## Branch: [branch name]

## 🟢 RELEASE STATUS: [APPROVED | BLOCKED]

### ✅ Passing Checks
- [List of checks that passed]
- Example: Build - Success (bundle size: 2.4MB, within limit of 3.0MB)
- Example: Tests - All 1,248 tests passed (coverage: 87%)
- Example: Linting - No new errors
- Example: Security - No new vulnerabilities detected
- Example: Performance - Latency within 5% of baseline
- Example: Dependencies - All secure and up-to-date
- Example: Migrations - All backward compatible

### ❌ Failing Checks (if BLOCKED)
- [List of checks that failed with blocking reasons]
- Example: Build - Failed: Module not found: 'xyz'
- Example: Tests - Failed: 3 tests failed in payment module
- Example: Security - High severity vulnerability: CVE-2026-XXXX in dependency
- Example: Performance - Latency increased by 25% in checkout flow
- Example: Dependencies - Outdated dependency with known vulnerability: lodash@4.17.20
- Example: Migrations - Migration script missing rollback procedure

### ⚠️ Warnings (non-blocking but notable)
- [List of checks that passed but with warnings]
- Example: Build - Bundle size increased by 10% (2.4MB → 2.6MB)
- Example: Tests - Coverage decreased slightly (87% → 85%)
- Example: Performance - Minor increase in cold start times for Cloud Functions
- Example: Dependencies - New major version available but not required

## 📋 Release Notes (if APPROVED)
### Features
- [List of user-facing features added]
### Improvements
- [List of non-user-facing improvements]
### Bug Fixes
- [List of bugs fixed]
### Breaking Changes
- [List of any breaking changes and migration guidance]
### Known Issues
- [List of any known issues that are accepted for this release]

## 📊 Metrics Snapshot
- **Build Time**: [e.g., 2m 15s]
- **Bundle Size**: [e.g., 2.4MB]
- **Test Coverage**: [e.g., 87%]
- **Test Duration**: [e.g., 4m 30s]
- **Security Score**: [e.g., 98/100]
- **Performance Index**: [e.g., 102 (baseline=100)]
- **Dependency Health**: [e.g., 95% up-to-date, 0 vulnerabilities]

## 🔁 Rollback Plan
- **Rollback Commit**: [previous commit hash]
- **Rollback Procedure**: [steps to revert to previous version]
- **Estimated Rollback Time**: [e.g., < 5 minutes]
- **Validation Steps**: [how to confirm rollback succeeded]

## 📞 Contacts
- **Release Engineer**: [name/contact]
- **On-call Engineer**: [name/contact]
- **Product Manager**: [name/contact]
```

## Workflow

The Release Manager follows the mandatory 7-stage skill process:

1. **Analyze**: 
   - Collect current git status (commit, branch, changes)
   - Retrieve build artifacts and logs from CI/CD or local build
   - Gather test results (unit, integration, e2e)
   - Pull linting and type checking results
   - Obtain security scan results (dependencies, custom rules, etc.)
   - Fetch performance metrics from benchmarks or monitoring
   - Check dependency status (outdated, vulnerabilities, licenses)
   - Review migration scripts and data change scripts
   - Verify feature completeness against release planning documents

2. **Diagnose**:
   - Evaluate each checklist item against defined criteria
   - Determine if each item passes, fails, or warns
   - Assess impact and severity of any failing items
   - Identify root causes of failures (e.g., test failure due to bug vs. flaky test)
   - Consider interactions between items (e.g., dependency update causing test failure)

3. **Plan**:
   - Determine overall release status (APPROVED if all required checks pass)
   - Generate remediation steps for failing items
   - Estimate effort to address blocking issues
   - Consider whether warnings should be addressed before release
   - Prepare release notes and rollback plan

4. **Execute**:
   - *Note: Release Manager is primarily validating. Execution phase creates:*
     - Detailed release status report file in ~/.flashbox/releases/
     - Optional: Automated issue/ticket creation for blocking problems
     - Optional: Release note draft generation
     - Optional: Rollback procedure validation

5. **Validate**:
   - Verify that all required checks were performed
   - Confirm that pass/fail/warn determinations are correct
   - Validate that release notes accurately reflect changes
   - Ensure rollback plan is feasible and tested
   - Check that no checks were skipped without justification

6. **Document**:
   - Store report in Memory Layer with hallazgo, riesgo, accion, resultado structure
   - Add release to historical release tracker in FlashBox Knowledge Base
   - Update Engineering Score delivery_velocity component
   - Create executive summary for stakeholders
   - Archive build artifacts and logs for audit trail

7. **[Rollback if needed]**:
   - Not applicable for pure validation skill
   - If the Release Manager were to attempt a release (which it doesn't), rollback would be to previous known good state

## Integration Points

### With Chief Engineer
- Often invoked as final gate before executing changes
- Provides go/no-go decision for release
- Receives input from other skills (Security Auditor, Performance Analyzer, etc.)

### With Domain Guardian
- Ensures release doesn't violate protected domain policies
- Domain Guardian's required policies (tests_pass, build_pass, security_pass) are core to this skill

### With Memory Layer
- Stores release decisions as historical context
- Enables tracking of release frequency, success rates, and common failure reasons
- Supports "Problem → Solution → Result" learning for release process

### With Knowledge Base
- Updates release procedures and guidelines in KB
- Maintains historical release data for reference and auditing

### With Security Auditor
- Uses security scan results as input
- Can trigger security audit if release contains significant changes

### With Performance Analyzer
- Uses performance benchmarks as input
- Can trigger performance analysis if release includes performance-sensitive changes

### With Technical Debt Scanner
- Considers technical debt as part of release readiness (high debt may increase risk)
- Can recommend addressing critical debt before release

## Implementation Approach

Validation performed using:
- **Build Systems**: 
  - Next.js build (`npm run build`)
  - Cloud Functions build (if applicable)
  - Any other build steps (e.g., transpilation, bundling)
- **Test Frameworks**:
  - Jest/Vitest for unit and integration tests
  - Cypress/Playwright for end-to-end tests
  - Custom test scripts
- **Linting & Type Checking**:
  - ESLint for JavaScript/TypeScript
  - TypeScript compiler (`tsc`)
  - Prettier for formatting
- **Security Scanning**:
  - `npm audit` or similar for dependency vulnerabilities
  - Custom scripts for Firebase Rules validation
  - Secret scanning tools (e.g., git-secrets)
- **Performance Benchmarking**:
  - Lighthouse for web performance
  - Custom API benchmark scripts
  - Bundle analysis tools (webpack-bundle-analyzer, etc.)
- **Dependency Checking**:
  - `npm outdated` for version checks
  - License checkers (e.g., license-checker)
  - Vulnerability databases (CVE, etc.)
- **Migration Validation**:
  - Custom scripts to test migration safety
  - Dry-run execution of migration scripts
  - Schema compatibility checks

## Storage

Reports stored in:
`~/.flashbox/releases/YYYY-MM-DD_HH-MM-SS_release-status.md`

Latest report symlinked to:
`~/.flashbox/releases/LATEST.md`

## Activation

Invoke directly:
```bash
/skill flashbox:release-manager
```

Or as part of Chief Engineer orchestration:
```bash
/skill flashbox:chief-engineer "Validate if the current FlashBox state is ready for production release"
```

## Example Usage

```bash
# Full release validation
/skill flashbox:release-manager

# Validate with specific commit (if supported)
/skill flashbox:release-manager --commit abc123def

# Get latest release status
cat ~/.flashbox/releases/LATEST.md

# Generate release notes draft (if feature implemented)
/skill flashbox:release-manager --notes-only --output release-notes.md

# Check only specific areas (if supported)
/skill flashbox:release-manager --skip-tests --skip-performance
```