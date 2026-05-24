---
name: performance-analyzer
description: "Detects performance bottlenecks in FlashBox including render counts, Firestore queries, AI call latency, bundle size, lazy loading, caching, and revalidation. Outputs performance analysis with problem, impact, cost, and expected gain."
---

# Performance Analyzer

This skill analyzes the FlashBox codebase and runtime characteristics to identify performance bottlenecks and optimization opportunities. It examines frontend rendering, backend queries, AI interactions, bundle efficiency, loading strategies, caching effectiveness, and revalidation patterns.

## Purpose

- Identify performance issues before they impact user experience
- Quantify the cost of performance problems in terms of user satisfaction and operational expenses
- Provide actionable optimization recommendations with expected gains
- Track performance trends over time
- Ensure FlashBox meets performance SLAs and user expectations

## Analysis Areas

### 1. Frontend Rendering (Next.js)
- Component render counts and frequency
- Unnecessary re-renders due to prop or state changes
- Inefficient use of React hooks (useMemo, useCallback, useEffect)
- Large component trees causing reconciliation overhead
- Blocking JavaScript during initial load

### 2. Firestore & Database Queries
- Query complexity and indexing effectiveness
- Number of queries per user action (waterfall requests)
- Data fetched vs. data used (over-fetching)
- Lack of pagination or limits on large collections
- Inefficient query patterns (collection group queries without indexes)
- Real-time listener overhead and cleanup

### 3. AI Interaction Latency
- API call frequency and batching opportunities
- Token usage efficiency (input/output ratio)
- Model selection appropriateness for task complexity
- Prompt engineering effectiveness
- Caching of repeated AI requests
- Timeout and retry configurations

### 4. Bundle Size & Loading
- JavaScript bundle size and growth trends
- Code splitting effectiveness and chunk distribution
- Duplicate dependencies across chunks
- Large third-party libraries with lighter alternatives
- Initial load performance and critical rendering path
- Lazy loading implementation for routes and components

### 5. Caching Strategies
- HTTP caching headers and CDN utilization
- Client-side caching (React Query, SWR, etc.)
- Firebase caching persistence
- AI response caching opportunities
- Cache invalidation strategies and effectiveness
- Stale-while-revalidate patterns

### 6. Revalidation & Data Freshness
- Over-fetching due to aggressive revalidation
- Inefficient polling vs. real-time subscriptions
- Lack of conditional requests (ETag, If-Modified-Since)
- Premature data refetching on navigation
- Inefficient use of Firebase listeners (detachment, memory leaks)

### 7. Server-Side Performance
- Cloud Function execution time and cold starts
- Memory usage and CPU efficiency in backend functions
- Database connection pooling and reuse
- External API call optimization (batch, parallelize)
- Response serialization and compression

## Detection Capabilities

The Performance Analyzer identifies:

### Critical Bottlenecks
- **Excessive Render Cycles**: Components re-rendering excessively causing UI jank
- **Query Waterfalls**: Sequential dependent queries causing high latency
- **Unbounded Data Fetching**: Fetching thousands of documents when only needed few
- **Large Bundle Sizes**: Initial load >2MB causing slow TTI on mobile
- **Blocking Main Thread**: Long-running JavaScript blocking UI interactions
- **Inefficient AI Usage**: Repeated identical prompts or oversized context windows

### High-Impact Issues
- **Suboptimal Code Splitting**: Large common chunks or inefficient lazy loading
- **Missing Pagination**: Loading entire collections when only recent items needed
- **Ineffective Caching**: High cache miss rates or short TTL causing thundering herd
- **Over-fetching in AI**: Sending full chat history when only last few messages needed
- **Firestore Index Missing**: Queries falling back to client-side filtering
- **Memory Leaks**: Unclosed listeners or intervals causing gradual degradation

### Medium/Low Impact
- **Minor Bundle Bloat**: Small increases in size from new dependencies
- **Slightly Suboptimal Hooks**: useCallback/deps could be tightened
- **Non-critical Render Warnings**: React dev mode warnings not affecting prod
- **Small Query Inefficiencies**: Minor over-fetching in infrequently used features
- **Cache Opportunities**: Obvious caching opportunities with minimal implementation cost

## Output Format

The Performance Analyzer produces a standardized Performance Analysis Report:

```markdown
# Performance Analysis Report - FlashBox
## Timestamp: YYYY-MM-DD HH:MM:SS
## Scope: [analyzed paths/services]
## Baseline Comparison: [if applicable, e.g., vs. last month or vs. target]

## 📊 Summary
- **Total Issues Found**: X
- **By Severity**: Critical: A, High: B, Medium: C, Low: D
- **Estimated Total Improvement Potential**: [e.g., 45% latency reduction]
- **Primary Affected User Journeys**: [e.g., Marketplace checkout, Diagnosis flow]

## 🔴 Critical Issues (Fix Immediately)
| ID | Problem | Location | Impact | Cost | Expected Gain |
|----|---------|----------|--------|------|---------------|
| PERF-001 | Excessive re-renders in DiagnosisResults component | src/components/diagnosis/Results.tsx | High (UI jank, 60fps drops) | Medium (2 days refactor) | 40% smoother UI, 25% faster interaction |
| PERF-002 | Unbounded Firestore query in marketplace search | src/services/marketplace/search.ts | High (Slow search, timeout risk) | Low (1 day fix) | 80% faster search, reduced costs |
| PERF-003 | Large vendor bundle from moment.js | src/lib/utils/date.ts | Medium (Increased bundle size) | Low (0.5 day swap) | 150KB bundle reduction, faster load |

## 🟠 High-Impact Issues (Address in Next Sprint)
| ID | Problem | Location | Impact | Cost | Expected Gain |
|----|---------|----------|--------|------|---------------|
| PERF-004 | Sequential AI calls for diagnosis steps | src/services/diagnosis/engine.ts | Medium (Increased latency, higher costs) | Medium (1.5 days) | 50% lower latency, 30% cost reduction |
| PERF-005 | Missing pagination on rider history | src/services/rider/history.ts | Medium (Slow loading for active users) | Low (1 day) | 70% faster history load |
| PERF-006 | Inefficient use of useEffect dependencies | src/components/ui/map.tsx | Low-Medium (Minor perf impact) | Low (0.5 day) | Fewer unnecessary re-renders |

## 🟡 Medium/Low Impact Issues (Address in Maintenance)
| ID | Problem | Location | Impact | Cost | Expected Gain |
|----|---------|----------|--------|------|---------------|
| PERF-007 | Small duplicate lodash import | src/utils/helpers.ts | Low (Minimal bundle impact) | Very Low (0.1 day) | ~5KB bundle reduction |
| PERF-008 | Non-critical console.log in production | src/functions/payment/webhook.ts | Low (Negligible) | Very Low (0.1 day) | Cleaner logs, negligible perf gain |
| PERF-009 | Suboptimal image sizing in provider profile | src/components/provider/ProfileImg.tsx | Low (Slightly slower image load) | Low (0.5 day) | 20% faster image loading |

## 💰 Cost Analysis
- **Current Estimated Monthly Cost**: [e.g., $2,400]
- **Cost Attributable to Performance Issues**: [e.g., $600 (25%)]
  - IA costs from inefficient prompts: $200
  - Firebase costs from excessive queries: $250
  - Bandwidth costs from large bundles: $150
- **Optimization Cost Estimate**: [e.g., $3,000 (one-time engineering)]
- **Payback Period**: [e.g., 5 months]

## 📈 Trends (if historical data available)
- **Performance Change Since Last Analysis**: [e.g., -12% latency (improving)]
- **New Issues Introduced**: [e.g., 2 medium impact]
- **Issues Resolved**: [e.g., 4 critical, 3 high]
- **Cost Trend**: [e.g., decreasing due to previous optimizations]

## 🎯 Recommendations
### Quick Wins (< 1 día esfuerzo)
1. [PERF-007] Remove duplicate lodash import
2. [PERF-008] Remove production console.log
3. [PERF-009] Optimize image sizing with Next.js Image

### High Impact (1-3 días esfuerzo)
1. [PERF-001] Refactor DiagnosisResults to reduce re-renders
2. [PERF-002] Add limits and pagination to marketplace search
3. [PERF-004] Batch AI diagnosis steps where possible

### Strategic Investment (> 3 días esfuerzo)
1. [PERF-003] Replace moment.js with date-fns or native JS
2. [Architecture] Implement query caching layer for frequent Firestore reads
3. [Infrastructure] Optimize Cloud Function memory allocation to reduce cold starts

## 🔧 Configuration
The analyzer uses thresholds from:
`~/.flashbox/config/performance-analyzer.yml`

Thresholds include:
- Render count warnings (>10 renders per interaction)
- Query size limits (>50 documents for list views)
- Bundle size budgets (<2.0MB for initial load)
- Latency thresholds (<2s for critical user flows)
- Cost thresholds (per-user monthly cost targets)

## Workflow

The Performance Analyzer follows the mandatory 7-stage skill process:

1. **Analyze**: 
   - Instrument code or analyze static patterns for rendering inefficiencies
   - Examine Firestore queries for complexity, indexing, and data transfer efficiency
   - Review AI call patterns for batching, caching, and token usage
   - Analyze bundle composition and loading strategies
   - Evaluate caching headers, client-side caching, and invalidation patterns
   - Review revalidation strategies and data fetching patterns
   - Profile server-side functions for execution time and resource usage
   - Collect baseline metrics if available (from monitoring or previous runs)

2. **Diagnose**:
   - Assess each finding for user impact (latency, jank, frustration)
   - Determine operational cost (IA usage, Firebase reads/writes, bandwidth)
   - Estimate difficulty and risk of optimization
   - Identify root causes (lack of awareness, missing constraints, legacy patterns)
   - Prioritize by impact, cost to fix, and expected gain

3. **Plan**:
   - Generate specific, actionable optimization steps
   - Estimate effort required for each fix
   - Consider dependencies between optimizations
   - Create implementation roadmap grouping related improvements
   - Estimate total expected gain from implementing recommendations

4. **Execute**:
   - *Note: Performance Analyzer is primarily analytical. Execution phase creates:*
     - Detailed analysis report file in ~/.flashbox/performance-reports/
     - Optional: Automated fix pull requests for simple issues (unused imports, simple optimizations)
     - Optional: Performance test scripts or benchmarks
     - Optional: Instrumentation code for ongoing monitoring

5. **Validate**:
   - Verify analysis completeness (covered all requested areas)
   - Check that impact and cost estimates are reasonable and consistent
   - Confirm that proposed optimizations actually address the issues
   - Validate that false positives are minimized (e.g., not flagging necessary re-renders)
   - Ensure expected gains are realistic based on similar optimizations

6. **Document**:
   - Store report in Memory Layer with hallazgo, riesgo, accion, resultado structure
   - Add performance patterns and guidelines to FlashBox Knowledge Base
   - Update Engineering Score performance component
   - Create executive summary for product and engineering leads
   - If execution phase produced code changes, document those as well

7. **[Rollback if needed]**:
   - Not typically needed for pure analysis skill
   - If any automated fixes were applied and caused issues, revert via git

## Integration Points

### With Chief Engineer
- Often invoked as part of performance improvement initiatives
- Provides data for performance budgeting and optimization planning
- Feeds into Engineering Score (performance component)

### With Domain Guardian
- Ensures optimization suggestions don't violate protected domain policies
- Particularly important for optimizations that change data fetching or AI interaction patterns

### With Memory Layer
- Stores analysis results as historical context for tracking performance improvement/degradation
- Enables "Problem → Solution → Result" learning for performance work
- Helps identify recurring performance anti-patterns

### With Knowledge Base
- Updates performance guidelines and best practices in KB
- May reveal need to add new optimization patterns to KB

### With Technical Debt Scanner & Refactoring Engineer
- Performance issues often constitute technical debt
- Performance Analyzer output feeds into Technical Debt Scanner's backlog
- Refactoring Engineer can implement performance-related code improvements
- Natural pipeline: Analyze → Prioritize → Refactor → Validate

### With Release Manager
- Provides input for performance gates in release checklist
- Can block releases if performance regressions exceed thresholds
- Helps balance feature work with performance optimization

### With Cost Analyzer
- Directly inputs into cost analysis (performance improvements often reduce costs)
- Correlates performance metrics with cost drivers (IA usage, Firebase operations)
- Enables cost-benefit analysis of performance investments

## Implementation Approach

Analysis performed using:
- **Static Analysis**:
  - AST parsing for React component patterns (useEffect, useState, rendering triggers)
  - Firestore query pattern matching (collection paths, where clauses, limits)
  - AI call pattern recognition (prompt construction, parameter usage)
  - Bundle analysis (webpack rollup or similar for chunk inspection)
  - Header and meta tag inspection for caching directives
  - Dependency tree examination for size contributors
- **Dynamic Analysis** (if runtime data available):
  - Performance profiling (Chrome DevTools, Lighthouse, Web Vitals)
  - Function timing and call counting
  - Network request analysis (size, timing, frequency)
  - Memory usage monitoring
- **Baseline Comparison**:
  - Comparing against previous runs or established baselines
  - Using monitoring data if available (Datadog, New Relic, etc.)
  - A/B test data if experimentation framework exists

## Storage

Reports stored in:
`~/.flashbox/performance-reports/YYYY-MM-DD_HH-MM-SS_performance-report.md`

Latest report symlinked to:
`~/.flashbox/performance-reports/LATEST.md`

## Activation

Invoke directly:
```bash
/skill flashbox:performance-analyzer
```

Or as part of Chief Engineer orchestration:
```bash
/skill flashbox:chief-engineer "Analyze FlashBox performance and provide optimization recommendations"
```

## Example Usage

```bash
# Full performance analysis
/skill flashbox:performance-analyzer

# Focus on specific area (if supported by implementation)
/skill flashbox:performance-analyzer --scope src/components/diagnosis

# Get latest report
cat ~/.flashbox/performance-reports/LATEST.md

# Generate JIRA tickets for issues (if feature implemented)
/skill flashbox:performance-analyzer --format jira --output performance-tasks.json

# Compare against baseline from last month
/skill flashbox:performance-analyzer --baseline 2026-04-23
```