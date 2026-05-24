---
name: cost-analyzer
description: "Analyzes FlashBox operational costs including IA usage, Firebase services, storage, and other expenses. Provides cost breakdown, optimization recommendations, and ROI calculations."
---

# Cost Analyzer

This skill analyzes the operational costs of running FlashBox. It examines expenses related to AI usage, Firebase services (Firestore, Functions, Hosting, Auth), storage, bandwidth, and third-party APIs to provide a detailed cost breakdown, identify optimization opportunities, and calculate return on investment for improvements.

## Purpose

- Understand the true cost of operating FlashBox
- Identify areas where technical improvements can reduce expenses
- Ensure technical excellence doesn't come at economic infeasibility
- Provide data for budgeting and forecasting
- Enable cost-benefit analysis of proposed improvements
- Track cost trends over time

## Cost Categories Analyzed

### 1. AI Usage Costs
- Token consumption (input and output) across all IA providers (GPT, Gemini, OpenCode, Codex, etc.)
- Model selection efficiency (using appropriate model for task complexity)
- Batch processing opportunities
- Prompt engineering effectiveness
- Caching of repeated AI requests
- Cost per user interaction or per transaction

### 2. Firebase Services
- **Firestore**: Read/write/delete operations, storage, indexing
- **Cloud Functions**: Invocations, compute time, memory usage, outbound network
- **Hosting**: Bandwidth, storage, SSL certificates
- **Authentication**: Phone verification (if used), email/SMS
- **Cloud Storage**: Storage, operations, bandwidth
- **Performance Monitoring**: If used
- **Test Lab**: If used

### 3. Third-Party APIs
- Payment processors (Stripe, PayPal, etc.)
- Mapping and geocoding services (Google Maps, Mapbox)
- SMS/WhatsApp providers (Twilio, etc.)
- Email services (SendGrid, Mailgun)
- Analytics and monitoring services
- Any other integrated services

### 4. Infrastructure & DevOps
- CI/CD minutes (if using paid services)
- Container registry storage
- Monitoring and logging services
- Error tracking services
- Domain registration and DNS

### 5. Human Costs (Attributable to Technical Factors)
- Engineering time spent on performance optimization
- Time spent resolving scaling issues
- Time spent on dependency updates and security patching
- Time spent on refactoring and technical debt reduction

## Detection Capabilities

The Cost Analyzer identifies:

### High Cost Drivers
- **Excessive IA Usage**: Inefficient prompts, wrong model selection, lack of caching
- **Firestore Overuse**: Unbounded queries, lack of indexing, excessive reads/writes
- **Function Inefficiency**: Long-running functions, high memory allocation, frequent invocations
- **Bandwidth Waste**: Unoptimized assets, lack of caching, excessive data transfer
- **Storage Bloat**: Unused data, lack of retention policies, duplicate storage
- **Third-Party API Inefficiency**: Excessive calls, inefficient endpoints, lack of batching

### Cost Optimization Opportunities
- **IA Prompt Optimization**: Reducing token usage through better prompting
- **Query Optimization**: Adding indexes, limiting results, using projections
- **Function Optimization**: Reducing compute time, memory, or invocations
- **Asset Optimization**: Image compression, code splitting, lazy loading
- **Caching Implementation**: HTTP caching, client-side caching, response caching
- **Resource Rightsizing**: Adjusting function memory, concurrency limits
- **Retention Policies**: Implementing data deletion/archive policies
- **Alternative Services**: Evaluating lower-cost alternatives for third-party APIs

## Output Format

The Cost Analyzer produces a standardized Cost Analysis Report:

```markdown
# Cost Analysis Report - FlashBox
## Timestamp: YYYY-MM-DD HH:MM:SS
## Period Analyzed: [e.g., Last 30 days or specific month]
## Baseline Comparison: [if applicable, e.g., vs. previous period or vs. target]

## 📊 Summary
- **Total Estimated Monthly Cost**: [e.g., $2,450]
- **By Category**: IA: $X, Firebase: $Y, Third-Party: $Z, Infrastructure: $W
- **Cost per Active User**: [e.g., $0.15/user/month]
- **Cost per Transaction**: [e.g., $0.80/transaction]
- **Primary Cost Drivers**: [List of top 3 cost centers]
- **Cost Trend**: [e.g., Increasing 10% month-over-month]

## 🔴 High Cost Areas (Immediate Attention)
| ID | Cost Center | Current Cost | Opportunity | Recommended Action | Estimated Savings |
|----|-------------|--------------|-------------|--------------------|-------------------|
| CST-001 | IA Usage - Diagnosis Engine | $600/month | High (Inefficient prompts, no caching) | Optimize prompts, implement response caching | $240/month (40%) |
| CST-002 | Firestore Reads - Marketplace Search | $400/month | High (Unbounded queries, missing indexes) | Add limits, pagination, and indexes | $200/month (50%) |
| CST-003 | Cloud Functions - Image Processing | $300/month | Medium (Over-provisioned memory) | Reduce memory allocation, optimize code | $90/month (30%) |
| CST-004 | Bandwidth - Hosting | $250/medium | Medium (Unoptimized assets) | Implement image compression, CDN caching | $100/month (40%) |
| CST-005 | Third-Party - Mapping API | $200/month | Low-Medium (Inefficient geocoding calls) | Batch requests, implement caching | $60/month (30%) |

## 🟠 Medium Cost Areas (Optimization Candidates)
| ID | Cost Center | Current Cost | Opportunity | Recommended Action | Estimated Savings |
|----|-------------|--------------|-------------|--------------------|-------------------|
| CST-006 | Firestore Writes - Diagnostic Logs | $150/month | Low (Excessive logging) | Implement sampling, aggregate logs | $45/month (30%) |
| CST-007 | Storage - Firestore Data | $120/month | Low (Old data retention) | Implement data retention policy | $60/month (50%) |
| CST-008 | CI/CD Minutes | $100/month | Low (Inefficient pipelines) | Cache dependencies, parallelize jobs | $30/month (30%) |
| CST-009 | Analytics Service | $80/month | Low (Over-tracking) | Review event sampling | $24/month (30%) |

## 🟡 Low Cost Areas (Maintenance)
| ID | Cost Center | Current Cost | Opportunity | Recommended Action | Estimated Savings |
|----|-------------|--------------|-------------|--------------------|-------------------|
| CST-010 | Monitoring Service | $50/month | Very Low | Review plan usage | $10/month (20%) |
| CST-011 | Domain Registration | $15/year | N/A | Renewal optimization | N/A |
| CST-012 | Email Service - Transactional | $30/month | Very Low | Review volume discounts | $6/month (20%) |

## 💰 Investment & ROI Analysis
### Potential Optimization Investments
1. [IA Optimization] Engineering time: 3 days → Estimated monthly savings: $240 → Payback: ~3 weeks
2. [Firestore Optimization] Engineering time: 2 days → Estimated monthly savings: $200 → Payback: ~2.5 weeks
3. [Function Optimization] Engineering time: 1.5 days → Estimated monthly savings: $90 → Payback: ~4 weeks
4. [Asset Optimization] Engineering time: 2 days → Estimated monthly savings: $100 → Payback: ~4 weeks
5. [Caching Implementation] Engineering time: 4 days → Estimated monthly savings: $60 → Payback: ~10 weeks

### Combined Impact
- **Total Potential Monthly Savings**: [e.g., $690 (28% of total)]
- **Total Estimated Engineering Investment**: [e.g., 12.5 days]
- **Overall Payback Period**: [e.g., ~6 weeks]
- **Annual Savings Potential**: [e.g., $8,280]

## 📈 Trends (if historical data available)
- **Cost Change Since Last Analysis**: [e.g., +$150/month (6.1% increase)]
- **IA Cost Trend**: [e.g., Increasing due to more complex diagnosis]
- **Firebase Cost Trend**: [e.g., Stable with slight growth]
- **Third-Party Cost Trend**: [e.g., Decreasing due to optimization efforts]
- **Primary Driver of Change**: [e.g., Increased IA usage from new diagnosis features]

## 🎯 Recommendations
### Quick Wins (< 1 día esfuerzo)
1. [CST-010] Review monitoring service plan
2. [CST-012] Check for email volume discounts

### High Impact (1-3 días esfuerzo)
1. [CST-001] Optimize IA prompts and implement caching
2. [CST-002] Add Firestore indexes and query limits
3. [CST-004] Implement image compression and CDN caching

### Strategic Investment (> 3 días esfuerzo)
1. [CST-003] Optimize Cloud Functions memory and code
2. [CST-007] Implement Firestore data retention policy
3. [Architecture] Introduce query caching layer for frequent reads
4. [Infrastructure] Optimize CI/CD pipelines for faster, cheaper builds

## 🔧 Configuration
The analyzer uses configuration from:
`~/.flashbox/config/cost-analyzer.yml`

Includes:
- Cost rates for services (IA per token, Firebase per operation, etc.)
- Attribution models (how to distribute shared costs)
- Thresholds for what constitutes "high" cost
- Data sources for actual usage (Firebase console, IA provider dashboards, etc.)
- Currency and reporting preferences

## Workflow

The Cost Analyzer follows the mandatory 7-stage skill process:

1. **Analyze**: 
   - Gather usage data from Firebase console (Firestore reads/writes, function invocations, hosting bandwidth)
   - Collect IA usage logs or estimates from IA provider dashboards or logs
   - Retrieve third-party API usage from provider dashboards or logs
   - Pull infrastructure costs (CI/CD, storage, etc.)
   - If actual data unavailable, estimate based on instrumented code or sampling
   - Categorize all expenses by service and cost center
   - Calculate costs using current rates or observed billing data

2. **Diagnose**:
   - Identify which cost centers are highest
   - Determine drivers of high costs (usage patterns, inefficiencies)
   - Assess ease of optimization for each cost center
   - Identify root causes (technical limitations, lack of awareness, legacy patterns)
   - Prioritize by cost, optimization potential, and effort required

3. **Plan**:
   - Generate specific, actionable cost reduction steps
   - Estimate effort required for each optimization
   - Consider dependencies between optimizations
   - Create implementation roadmap grouping related improvements
   - Estimate total expected savings from implementing recommendations

4. **Execute**:
   - *Note: Cost Analyzer is primarily analytical. Execution phase creates:*
     - Detailed analysis report file in ~/.flashbox/cost-reports/
     - Optional: Automated fix pull requests for simple inefficiencies (if code-related)
     - Optional: Instrumentation code for ongoing cost tracking
     - Optional: Cost tracking dashboard setup

5. **Validate**:
   - Verify analysis completeness (covered all significant cost centers)
   - Check that cost calculations are accurate and based on reliable data
   - Confirm that proposed optimizations actually address the cost drivers
   - Validate that false positives are minimized (e.g., not flagging necessary costs)
   - Ensure expected savings are realistic based on similar optimizations

6. **Document**:
   - Store report in Memory Layer with hallazgo, riesgo, accion, resultado structure
   - Add cost optimization patterns and guidelines to FlashBox Knowledge Base
   - Update Engineering Score (indirectly via delivery_velocity and reliability components)
   - Create executive summary for finance, product, and engineering leads
   - If execution phase produced code changes, document those as well

7. **[Rollback if needed]**:
   - Not typically needed for pure analysis skill
   - If any automated fixes were applied and caused issues, revert via git

## Integration Points

### With Chief Engineer
- Provides economic context for technical decisions
- Helps balance technical excellence with economic viability
- Feeds into overall value assessment of improvements

### With Domain Guardian
- Ensures cost optimization suggestions don't violate protected domain policies
- Particularly important for optimizations that change data access or AI interaction patterns

### With Memory Layer
- Stores analysis results as historical context for tracking cost trends
- Enables "Problem → Solution → Result" learning for cost optimization work
- Helps identify recurring cost drivers

### With Knowledge Base
- Updates cost optimization guidelines and best practices in KB
- May reveal need to add new cost-saving patterns to KB

### With Performance Analyzer
- Strong correlation: Performance improvements often reduce costs
- Cost Analyzer can validate that performance optimizations also save money
- Natural pipeline: Performance Analyzer → Cost Analyzer (validate economic impact)

### With Technical Debt Scanner & Refactoring Engineer
- Technical debt often increases costs (inefficient code, extra work)
- Cost Analyzer output can justify investing in debt reduction
- Refactoring Engineer can implement changes that both improve quality and reduce cost

### With Release Manager
- Provides input for cost considerations in release planning
- Can highlight if a release would significantly increase operating costs
- Helps balance feature work with cost optimization

## Implementation Approach

Analysis performed using:
- **Data Collection**:
  - Firebase Console export (usage reports, billing details)
  - IA provider usage logs or estimates (based on token counts in logs)
  - Third-party API provider dashboards or webhook logs
  - Infrastructure service billing (CI/CD, storage, monitoring)
  - Instrumentation in code (if implemented for cost tracking)
- **Cost Attribution**:
  - Direct attribution where possible (specific function to Firestore reads)
  - Proportional attribution for shared resources (e.g., divide Firebase project costs by estimated usage)
  - Engineering time estimation based on historical data or expert judgment
- **Estimation Techniques**:
  - Sampling: Measure usage over short period and extrapolate
  - Benchmarking: Run representative workloads and measure resource consumption
  - Modeling: Use known formulas (e.g., Firestore pricing = reads * price_per_read)
- **Validation**:
  - Compare estimates with actual bills when available
  - Cross-check different data sources (logs vs. console reports)

## Storage

Reports stored in:
`~/.flashbox/cost-reports/YYYY-MM-DD_HH-MM-SS_cost-report.md`

Latest report symlinked to:
`~/.flashbox/cost-reports/LATEST.md`

## Activation

Invoke directly:
```bash
/skill flashbox:cost-analyzer
```

Or as part of Chief Engineer orchestration:
```bash
/skill flashbox:chief-engineer "Analyze FlashBox operational costs and provide optimization recommendations"
```

## Example Usage

```bash
# Full cost analysis
/skill flashbox:cost-analyzer

# Analyze specific time period (if supported)
/skill flashbox:cost-analyzer --period "2026-05-01 to 2026-05-31"

# Get latest report
cat ~/.flashbox/cost-reports/LATEST.md

# Generate JIRA tickets for cost optimization (if feature implemented)
/skill flashbox:cost-analyzer --format jira --output cost-tasks.json

# Focus on IA costs only
/skill flashbox:cost-analyzer --scope ia
```