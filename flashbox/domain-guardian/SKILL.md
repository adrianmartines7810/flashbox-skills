---
name: domain-guardian
description: "Policy Engine that protects FlashBox core domains (Marketplace, Diagnosis, Compatibility, IA Orchestrator, Riders, Tow Trucks, Mechanics, Payments, Auth) by enforcing forbidden, warning, and required rules."
---

# Domain Guardian (Policy Engine)

The Domain Guardian acts as a Policy Engine that protects the core domains of FlashBox. It enforces forbidden, warning, and required rules to prevent changes that could break critical business functionality or introduce unacceptable risk.

## Purpose

- Prevent changes that compromise core FlashBox systems
- Enforce business invariants and architectural boundaries
- Provide clear, actionable feedback when policies are violated
- Enable safe evolution of the system within defined guardrails
- Serve as the final gatekeeper before any code execution

## Policy Format

Policies are defined in YAML with three categories:

```yaml
policies:
  forbidden:
    - id: break_auth
      description: "Changes that compromise authentication system"
      detection:
        - "modifies: src/lib/firebase/auth.ts"
        - "removes:.*firebase.auth.*"
        - "adds:.*custom-auth-implementation.*"
      severity: BLOCKING
      remediation: "Use Firebase Auth extension points instead of replacing"
    
    - id: break_marketplace
      description: "Altering core marketplace transaction flow"
      detection:
        - "modifies: src/services/marketplace/**"
        - "changes:.*payment.*|.*escrow.*|.*dispute.*"
      severity: BLOCKING

  warning:
    - id: compatibility_changes
      description: "Modifying vehicle compatibility logic"
      detection:
        - "modifies: src/lib/compatibility/**"
      severity: REVIEW_REQUIRED
      remediation: "Run full compatibility test suite"
      
    - id: firestore_schema_changes
      description: "Altering Firestore collection structure"
      detection:
        - "modifies: src/lib/firebase/schema.ts"
        - "adds:.*new-collection.*"
        - "removes:.*existing-collection.*"
      severity: REVIEW_REQUIRED
      remediation: "Ensure backward compatibility or create migration plan"

  required:
    - id: tests_pass
      description: "All relevant tests must pass"
      validation: "npm test -- --testPathPattern=<changed-files>"
      severity: BLOCKING
      
    - id: build_pass
      description: "Production build must succeed"
      validation: "npm run build"
      severity: BLOCKING
      
    - id: security_pass
      description: "No new security vulnerabilities introduced"
      validation: "npm run security:scan"
      severity: BLOCKING
```

## Workflow

The Domain Guardian operates as a gatekeeper in the skill execution pipeline:

```
Specialized Skill Proposal
    ↓
[Domain Guardian Policy Engine] 
    ↓
├── IF any FORBIDDEN policy violated → BLOCK with explanation
├── IF any WARNING policy triggered → FLAG for review (can proceed with approval)
└── IF all REQUIRED policies satisfied → ALLOW execution
    ↓
[Execution & Validation]
    ↓
[Post-execution policy compliance check] (optional)
```

## Integration with Chief Engineer

The Chief Engineer Supreme Skill must:

1. **Run Domain Guardian check** before allowing any skill to execute changes
2. **Present policy violations** to user with clear remediation guidance
3. **Require explicit approval** to bypass WARNING-level policies (FORBIDDEN cannot be bypassed)
4. **Log all policy decisions** in the Memory Layer for audit trail

## Domains Protected

The Domain Guardian protects these FlashBox core domains:

### Marketplace
- Core transaction flow
- Payment processing
- Escrow management
- Dispute resolution
- Reputation system

### Diagnosis
- Symptom-to-diagnosis mapping AI
- Diagnostic confidence scoring
- Treatment recommendation engine
- Diagnostic history and trends

### Compatibility
- Vehicle parts interchangeability database
- Make/model/year validation logic
- OEM vs aftermarket rules
- Regional compatibility variations

### IA Orchestrator
- Multi-IA routing logic
- Task assignment algorithms
- Cost optimization for IA usage
- Fallback and redundancy mechanisms

### Riders
- Profile management
- Reputation and rating system
- Matching preferences and constraints
- Payment method management

### Tow Trucks
- Fleet management and dispatch
- Equipment tracking and maintenance
- Driver certification and scheduling
- Geographic service area management

### Mechanics
- Certification and skill tracking
- Appointment scheduling and calendar
- Parts inventory and procurement
- Service history and warranties

### Payments
- Payment flow and reconciliation
- Fraud detection and prevention
- Refund and dispute handling
- Payment method integrations

### Auth
- Authentication flows (email/password, social, phone)
- Session management and token handling
- Role-based access control (RBAC)
- Multi-factor authentication (MFA)

## Policy Examples

### Forbidden Policies (BLOCKING)
These policies cannot be bypassed and will always block execution:

1. **Authentication System Integrity**
   - Prevents replacement of Firebase Auth with custom implementation
   - Blocks removal of essential auth validation
   - Stops changes to password reset/email verification flows

2. **Marketplace Transaction Safety**
   - Blocks changes to payment processing flow
   - Prevents alteration of escrow fund handling
   - Stops modifications to dispute resolution workflow

3. **Data Protection Violations**
   - Blocks changes that expose PII without encryption
   - Prevents weakening of Firebase security rules
   - Stops removal of audit logging for sensitive operations

### Warning Policies (REVIEW_REQUIRED)
These policies flag for review but can be bypassed with explicit approval:

1. **Compatibility Logic Changes**
   - Requires running full compatibility test suite
   - Needs validation with OEM data sources
   - Requires update to compatibility documentation

2. **Firestore Schema Changes**
   - Requires backward compatibility plan or migration
   - Needs impact analysis on existing queries
   - Requires update to data model documentation

3. **AI Prompt/Temperature Changes**
   - Requires A/B testing plan
   - Needs cost impact analysis
   - Requires validation of output quality

### Required Policies (BLOCKING)
These policies must be satisfied for execution to proceed:

1. **Test Suite Validation**
   - All relevant unit and integration tests must pass
   - Coverage thresholds must be met for changed files
   - No new test failures introduced

2. **Build Success**
   - Production build must compile without errors
   - Bundle size must not exceed thresholds (with exceptions)
   - Must pass linting and type checking

3. **Security Scan Clear**
   - No new high/critical vulnerabilities introduced
   - Dependency scan must show no new risky packages
   - Custom security rules must pass

## Implementation

The Domain Guardian is implemented as:

1. **Policy Engine**: Evaluates proposed changes against policy rules
2. **Detection Mechanisms**: Uses file path patterns, content analysis, and git diffs
3. **Remediation Guidance**: Provides specific instructions for resolving violations
4. **Approval Workflow**: Manages user approvals for warning-level policies
5. **Audit Logging**: Records all policy decisions in the Memory Layer

## Storage

Policies are stored in:
`~/.flashbox/policies/domain-guardian.yml`

This file can be updated as the FlashBox system evolves, but changes should follow their own governance process (potentially requiring ADR).

## Usage

The Domain Guardian is not typically invoked directly by users. Instead, it is automatically engaged by the Chief Engineer Supreme Skill before allowing any specialized skill to execute changes that could affect the codebase.

For manual policy checking:
```bash
/skill flashbox:domain-guardian check --changes "git diff HEAD~1"
/skill flashbox:domain-guardian validate-proposed-change "description of change"
```

## Example

```bash
# Before making changes to auth system, Chief Engineer runs:
/skill flashbox:domain-guardian check --changes "$(git diff)"

# Output:
# POLICY VIOLATION: BLOCKING
# Policy ID: break_auth
# Description: Changes that compromise authentication system
# Detected: Modified src/lib/firebase/auth.ts (removed firebase.auth.* usage)
# Remediation: Use Firebase Auth extension points instead of replacing
# 
# Execution BLOCKED. To proceed, you must:
# 1. Revise changes to use Firebase Auth custom claims or extension points
# 2. OR provide explicit justification for why this change is necessary (requires CTO approval)
# 
# WARNINGS FOUND:
# Policy ID: required:tests_pass
# Description: All relevant tests must pass
# Status: PENDING (run npm test to verify)
```