---
name: production-observer
description: "Monitors FlashBox production system health including errors, crashes, logs, metrics, and availability. Provides operational intelligence for validation and continuous improvement."
---

# Production Observer

This skill continuously monitors the FlashBox production system to provide operational intelligence. It validates that changes don't break production and feeds insights back to the governance layer for data-driven decisions.

## Responsibilities

### Error Tracking
- Monitors error rates, types, and trends across all FlashBox services
- Tracks exceptions in frontend (Next.js), backend (Cloud Functions), and mobile clients
- Categorizes errors by severity, component, and user impact
- Identifies recurring error patterns and regression introductions

### Performance Metrics
- Measures latency of key APIs (marketplace, diagnosis, payments, etc.)
- Tracks Firebase Firestore query performance and indexing efficiency
- Monitors Cloud Function execution times and cold start frequency
- Tracks bundle sizes, load times, and rendering performance in Next.js
- Monitors AI API response times and token usage costs

### Availability & Reliability
- Tracks system uptime and SLA compliance for core services
- Monitors incident frequency, mean time to detect (MTTD), and mean time to recover (MTTR)
- Measures deployment success rates and rollback frequencies
- Tracks user-reported issues vs. system-detected anomalies

### Log Analysis
- Aggregates and analyzes logs from all FlashBox services
- Identifies anomalous log patterns that precede incidents
- Extracts business metrics from logs (transaction success rates, user flows)
- Correlates log events with performance degradations or errors

### Business Metrics Monitoring
- Tracks conversion rates in marketplace flows
- Monitors diagnosis completion rates and accuracy feedback
- Measures rider/mechanic/grafa matching efficiency
- Tracks payment success rates and fraud detection effectiveness
- Monitors user engagement and retention metrics

### Anomaly Detection
- Establishes baseline behavior for all monitored metrics
- Uses statistical methods to detect deviations from normal operation
- Identifies gradual degradations that might not trigger threshold alerts
- Correlates anomalies with recent deployments or configuration changes

### Alerting & Notification
- Sends alerts when metrics breach predefined thresholds
- Provides contextual information with alerts (recent changes, related metrics)
- Integrates with existing incident response processes (PagerDuty, Slack, etc.)
- Implements alert deduplication and silencing during known maintenance windows

### Post-Incident Analysis
- Generates detailed reports after incidents or near-misses
- Creates timelines of events with contributing factors
- Recommends preventive measures based on root cause analysis
- Updates runbooks and monitoring configurations based on learnings

## Outputs

The Production Observer skill generates:

### Real-Time Dashboard
Accessible via `/skill flashbox:production-observer dashboard`
- Current system health overview
- Active alerts and incidents
- Key performance indicators (latency, error rates, etc.)
- Resource utilization trends

### Reports
- **Hourly**: Summary of key metrics and any anomalies
- **Daily**: Comprehensive health report with trends and insights
- **Weekly**: Strategic review including capacity planning recommendations
- **Post-Incident**: Detailed analysis following any significant event

### Validation Data
Provides critical input to other skills:
- **Release Manager**: Pre-deployment risk assessment based on current system stability
- **Chief Engineer**: Operational context for architectural decisions
- **Continuous Improvement**: Data for identifying optimization opportunities
- **Cost Analyzer**: Correlation between operational metrics and cost drivers

## Implementation Approach

The Production Observer combines:

1. **Instrumentation**: Leveraging existing logging, tracing, and metrics collection
2. **Analysis Layer**: Processing signals to extract meaningful insights
3. **Storage**: Time-series database for metrics, document store for logs and traces
4. **Visualization**: Dashboards for real-time and historical views
5. **Alerting**: Rule-based and ML-based anomaly detection with notification

## Integration with FlashBox Engineering System

### With Chief Engineer
- Provides operational context for decision-making
- Feeds data into Engineering Score calculation (reliability component)
- Supports AI Governance Layer with real-world performance data

### With Domain Guardian
- Validates that policy-compliant changes don't introduce operational regressions
- Provides data for refining policies based on actual system behavior

### With Memory Layer
- Stores observational data as historical context for skill learnings
- Enables "Problem → Solution → Result" tracking with actual outcomes

### With Knowledge Base
- Updates operational norms and baselines in the KB
- Provides real-world validation for documented best practices

## Safety & Privacy

- **PII Protection**: Automatically redacts personally identifiable information from logs and metrics
- **Data Minimization**: Collects only what's necessary for operational intelligence
- **Access Controls**: Strict role-based access to monitoring data
- **Compliance**: Designed to meet SOC 2, ISO 27001, and GDPR requirements for monitoring data

## Activation

Invoke directly for specific operations:
- `/skill flashbox:production-observer status` - Current system health
- `/skill flashbox:production-observer report [hourly|daily|weekly]` - Generate report
- `/skill flashbox:production-observer alert [list|silence]` - Manage alerts
- `/skill flashbox:production-observer metrics [latency|errors|availability]` - View specific metrics

The skill also runs continuously in the background as part of the FlashBox engineering system, automatically feeding data to other skills as needed.

## Example Usage

```bash
# Check current system health before a release
/skill flashbox:production-observer status

# Get daily health report for standup
/skill flashbox:production-observer report daily

# Investigate a spike in latency
/skill flashbox:production-observer metrics latency --timeframe "last 1 hour"

# Silence alerts during planned maintenance
/skill flashbox:production-observer alert silence --reason "Scheduled database maintenance" --duration "2h"
```