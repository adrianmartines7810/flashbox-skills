---
name: security-auditor
description: "Performs comprehensive security audit of FlashBox including Firebase Rules, secrets, APIs, endpoints, validations, auth, roles, and permissions. Produces Security Audit with vulnerabilities, impact, probability, and remediation."
---

# Security Auditor

This skill performs a comprehensive security audit of the FlashBox codebase and configuration. It examines Firebase Rules, secrets management, API exposure, endpoint security, input validation, authentication, authorization, role-based access control, and permission systems to identify security vulnerabilities and recommend remediations.

## Purpose

- Identify security vulnerabilities before they can be exploited
- Ensure compliance with security best practices and standards
- Protect user data, particularly PII and payment information
- Maintain trust in the FlashBox platform
- Provide actionable remediation guidance for security issues
- Serve as baseline for ongoing security monitoring

## Audit Areas

### 1. Firebase Rules & Security
- Firestore database security rules
- Firebase Storage security rules
- Firebase Emulator suite configurations
- Rules testing coverage and effectiveness

### 2. Secrets & Configuration Management
- Environment variable handling
- Firebase configuration exposure
- API keys, tokens, and credential storage
- Secret rotation and management practices
- .gitignore compliance and accidental commits

### 3. API & Endpoint Security
- Cloud Functions security and validation
- Input sanitization and injection prevention
- Rate limiting and abuse prevention
- CORS configuration and endpoint exposure
- Secure transmission (HTTPS enforcement)

### 4. Authentication & Authorization
- Firebase Auth configuration and customization
- Session management and token handling
- Password policies and recovery flows
- Multi-factor authentication (MFA) implementation
- Social login security considerations

### 5. Role-Based Access Control (RBAC)
- User role definitions (rider, mechanic, tow truck, admin)
- Permission mapping to roles
- Access control enforcement in frontend and backend
- Principle of least privilege adherence
- Role escalation and lateral movement prevention

### 6. Input Validation & Data Sanitization
- Client-side and server-side validation
- SQL/noSQL injection prevention
- Cross-site scripting (XSS) protection
- File upload validation and sanitization
- Data encoding and output escaping

### 7. Dependencies & Supply Chain
- Vulnerable third-party packages
- Outdated dependencies with known CVEs
- License compliance and security implications
- Dependency update strategies and testing

### 8. Logging & Monitoring
- Security-relevant event logging
- Audit trail completeness
- Sensitive data exposure in logs
- Intrusion detection and anomaly monitoring

### 9. Data Protection
- Encryption at rest and in transit
- PII identification and handling
- Data minimization and retention policies
- Backup encryption and security
- GDPR/CCPA compliance considerations

## Detection Capabilities

The Security Auditor identifies:

### Critical Vulnerabilities
- **Authentication Bypass**: Flaws allowing unauthorized access
- **Authorization Flaws**: Privilege escalation or improper access control
- **Injection Vulnerabilities**: SQL, NoSQL, Command injection
- **Broken Object Level Authorization**: Access to other users' data
- **Sensitive Data Exposure**: PII or credentials in responses/logs
- **Security Misconfiguration**: Overly permissive Firebase rules
- **Cross-Site Scripting (XSS)**: Unsanitized user input in UI
- **Insecure Deserialization**: Risks in data parsing
- **Using Components with Known Vulnerabilities**: Outdated dependencies

### High-Risk Issues
- **Improper Error Handling**: Leaking stack traces or system details
- **Missing Rate Limiting**: Enabling brute force or DoS attacks
- **Insecure Direct Object References (IDOR)**: Predictable resource IDs
- **CSRF Vulnerabilities**: Missing protection on state-changing operations
- **Clickjacking**: Missing frame-busting headers
- **Information Disclosure**: Verbose error messages or debug endpoints

### Medium/Low Risk Issues
- **Suboptimal Password Policies**: Weak requirements or reuse
- **Incomplete Logging**: Missing security-relevant events
- **Cache Control Issues**: Sensitive data in browser caches
- **Header Misconfigurations**: Missing security headers (HSTS, CSP)
- **Dependency Licensing Issues**: GPL or other restrictive licenses inappropriately used
- **Development Artifacts in Production**: Debug endpoints or console.logs

## Output Format

The Security Auditor produces a standardized Security Audit:

```markdown
# Security Audit - FlashBox
## Timestamp: YYYY-MM-DD HH:MM:SS
## Scope: [audited paths/services]

## 🔴 Critical Vulnerabilities (Must Fix Immediately)
| ID | Vulnerability | Location | Impact | Probability | Remediation |
|----|---------------|----------|--------|-------------|-------------|
| SEC-001 | Overly permissive Firestore rule allows public read/write to user profiles | src/lib/firebase/rules/firestore.rules | High (PII exposure) | High (Exploitable via public API) | Restrict to authenticated users only with proper resource path matching |
| SEC-002 | Firebase API key exposed in client-side code | src/lib/firebase/init.ts | Medium (Quota abuse, billing attack) | High (Visible in bundled JS) | Move initialization to Cloud Functions or use Firebase App Check |
| SEC-003 | Missing input validation on diagnosis submission endpoint | src/functions/diagnosis/submit.ts | High (Potential injection/bypass) | Medium (Requires specific payload) | Implement schema validation with zod/Joi before processing |

## 🟠 High-Risk Issues (Fix in Next Sprint)
| ID | Issue | Location | Impact | Probability | Remediation |
|----|-------|----------|--------|-------------|-------------|
| SEC-004 | Missing rate limiting on authentication endpoints | src/functions/auth/* | Medium (Account takeover via brute force) | Medium (Automated attacks common) | Implement Firebase Auth rate limiting or Cloudflare protection |
| SEC-005 | Session tokens stored in localStorage | src/lib/auth/session.ts | Medium (XSS theft possible) | Low-Medium (Requires XSS vulnerability) | Migrate to httpOnly, secure cookies with proper SameSite attributes |

## 🟡 Medium/Low Risk Issues (Address in Maintenance)
| ID | Issue | Location | Impact | Probability | Remediation |
|----|-------|----------|--------|-------------|-------------|
| SEC-006 | Missing security headers (HSTS, CSP) | next.config.js | Low-Medium (Incremental security improvement) | Low (Depends on other controls) | Add security headers middleware |
| SEC-007 | Outdated firebase-tools version | package.json | Low (Known vulnerabilities in old versions) | Low (Requires specific exploit chain) | Update to latest stable firebase-tools |

## 📊 Summary
- **Total Findings**: X (Critical: Y, High-Risk: Z, Medium/Low: W)
- **Overall Security Score**: [0-100] (Based on severity, exploitability, and remediation difficulty)
- **Compliance Status**: [e.g., SOC 2 Type II: Partial, GDPR: Ready for assessment]
- **Primary Concerns**: [List of top 3 areas requiring immediate attention]
- **Positive Observations**: [List of security strengths identified]

## 📋 Remediation Plan
### Immediate (Next 48 Hours)
1. [Action item with owner and estimated effort]
2. [Action item with owner and estimated effort]

### Short-Term (Next 2 Weeks)
1. [Action item with owner and estimated effort]
2. [Action item with owner and estimated effort]

### Long-Term (Next Quarter)
1. [Action item with owner and estimated effort]
2. [Action item with owner and estimated effort]
```

## Workflow

The Security Auditor follows the mandatory 7-stage skill process:

1. **Analyze**: 
   - Scan Firebase Rules files for over-permissive patterns
   - Search for secrets/API keys in client-side code and config files
   - Analyze Cloud Functions for input validation and error handling
   - Review Auth configuration and custom claims implementation
   - Check dependencies for known vulnerabilities (npm audit, etc.)
   - Review logging for sensitive data exposure
   - Examine data flows for encryption and protection gaps

2. **Diagnose**:
   - Assess each finding for security impact (CIA triad: Confidentiality, Integrity, Availability)
   - Determine exploit probability based on accessibility, required skill, and prevalence
   - Identify root causes (missing controls, misconfiguration, legacy code)
   - Prioritize by risk score (impact × probability)

3. **Plan**:
   - Generate specific, actionable remediation steps for each finding
   - Estimate effort required for each fix
   - Consider dependencies between remediations
   - Create timeline for addressing findings by severity

4. **Execute**:
   - *Note: Security Auditor is primarily analytical. Execution phase creates:*
     - Detailed audit report file in ~/.flashbox/security-audits/
     - Optional: Automated fix pull requests for simple issues (linting, dependency updates)
     - Optional: Security test cases or validation scripts

5. **Validate**:
   - Verify audit completeness (covered all required areas)
   - Check that risk assessments are consistent and justified
   - Confirm remediations actually address identified vulnerabilities
   - Validate that false positives are minimized

6. **Document**:
   - Store report in Memory Layer with hallazgo, riesgo, accion, resultado structure
   - Add relevant security patterns to FlashBox Knowledge Base
   - Update Engineering Score security component
   - Create executive summary for stakeholders and compliance officers

7. **[Rollback if needed]**:
   - Not typically needed for pure analysis skill
   - If any automated fixes were applied and caused issues, revert via git

## Integration Points

### With Chief Engineer
- Often invoked early in skill chain to establish security baseline
- Provides security context for architectural decisions
- Feeds into Engineering Score (security component)

### With Domain Guardian
- Ensures remediation suggestions don't violate protected domain policies
- Domain Guardian's `security_pass` required policy can invoke this skill

### With Memory Layer
- Stores audit results as historical context for tracking security improvement/degradation
- Enables "Problem → Solution → Result" learning for security issues

### With Knowledge Base
- Updates security patterns and guidelines in KB (e.g., "Firebase Rules Best Practices")
- May reveal need to add new security concepts to KB

### With Technical Debt Scanner & Refactoring Engineer
- Security findings often constitute technical debt
- Security Auditor output feeds into Technical Debt Scanner's backlog
- Refactoring Engineer can address security-related code improvements

### With Production Observer
- Provides expected security baseline for Production Observer to monitor
- Production Observer can detect security regressions or new vulnerabilities in runtime

## Implementation Approach

Analysis performed using:
- **Static Analysis**: 
  - Custom rules for Firebase Rules (using firebase-tools emulators or parsers)
  - Secrets detection (patterns for API keys, tokens, private keys)
  - Dependency scanning (npm audit, snyk, or similar)
  - Code pattern matching (validation missing, risky functions)
- **Configuration Review**:
  - Firebase project settings review
  - Auth provider configuration examination
  - Hosting and security header review
- **Dynamic Analysis** (optional, if test suite available):
  - Running security test cases
  - Dependency vulnerability verification

## Storage

Reports stored in:
`~/.flashbox/security-audits/YYYY-MM-DD_HH-MM-SS_security-audit.md`

Latest report symlinked to:
`~/.flashbox/security-audits/LATEST.md`

## Activation

Invoke directly:
```bash
/skill flashbox:security-auditor
```

Or as part of Chief Engineer orchestration:
```bash
/skill flashbox:chief-engineer "Perform a comprehensive security audit of FlashBox and provide remediation recommendations"
```

## Example Usage

```bash
# Full security audit
/skill flashbox:security-auditor

# Focus on specific area (if supported by implementation)
/skill flashbox:security-auditor --scope firebase-rules

# Get latest report
cat ~/.flashbox/security-audits/LATEST.md

# Generate JIRA tickets for findings (if feature implemented)
/skill flashbox:security-auditor --format jira --output security-tasks.json
```