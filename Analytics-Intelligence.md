# Analytics & Intelligence

Strategic insights, pattern mining, and intelligent recommendations for portfolio optimization.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Pattern Mining](#pattern-mining)
- [Bottleneck Detection](#bottleneck-detection)
- [Consolidation Opportunities](#consolidation-opportunities)
- [Risk Assessment](#risk-assessment)
- [Predictive Analytics](#predictive-analytics)
- [Quarterly Intelligence Report](#quarterly-intelligence-report)

---

## Overview

The analytics layer provides **strategic intelligence** by:

- **Learning patterns** from historical project data
- **Detecting bottlenecks** before they impact delivery
- **Identifying consolidation** opportunities to reduce redundancy
- **Predicting risks** based on similar projects
- **Recommending actions** with ROI projections

### Intelligence Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   Data Collection Layer                      │
│  • Project metadata • Resource allocations • Outcomes        │
│  • Git commits • Jira tickets • Support tickets             │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│                   Pattern Mining Engine                      │
│  • Co-occurrence analysis • Dependency learning              │
│  • Success/failure pattern detection                         │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│                  Strategic Analysis Layer                    │
│  • Bottleneck identification • Gap analysis                  │
│  • Consolidation detection • ROI calculation                 │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│                  Recommendation Engine                       │
│  • Action prioritization • Investment analysis               │
│  • Risk mitigation strategies                                │
└──────────────────────────────────────────────────────────────┘
```

---

## Pattern Mining

### Dependency Learning

Automatically discover tag co-occurrence patterns from historical projects.

```python
def mine_dependency_patterns(projects, min_confidence=0.7):
    """
    Find tag combinations that frequently appear together
    """
    patterns = []
    
    # For each pair of tag categories
    for cat1, cat2 in combinations(TAG_CATEGORIES, 2):
        # Find co-occurrences
        co_occurrences = {}
        
        for project in projects:
            tags1 = [t for t in project.tags if t.startswith(cat1)]
            tags2 = [t for t in project.tags if t.startswith(cat2)]
            
            for t1 in tags1:
                for t2 in tags2:
                    key = (t1, t2)
                    co_occurrences[key] = co_occurrences.get(key, 0) + 1
        
        # Calculate confidence and support
        for (tag1, tag2), count in co_occurrences.items():
            tag1_count = count_projects_with_tag(tag1, projects)
            confidence = count / tag1_count
            support = count / len(projects)
            
            if confidence >= min_confidence:
                patterns.append({
                    'if': tag1,
                    'then': tag2,
                    'confidence': confidence,
                    'support': support,
                    'projects': count
                })
    
    return sorted(patterns, key=lambda x: x['confidence'], reverse=True)
```

### Discovered Pattern Examples

```yaml
learned_patterns:
  - pattern: "Vue + FastAPI + PostgreSQL"
    projects: 12
    success_rate: 0.92
    avg_completion_days: 145
    description: "Modern Python web stack"
    recommendation: "Strongly recommend for web modernization"
    
  - pattern: "Frameworks.FrontEnd.Vue → Frameworks.BackEnd.FastAPI"
    confidence: 0.88
    support: 0.32
    insight: "88% of Vue projects also use FastAPI"
    
  - pattern: "Process.Methodology.Agile → Process.Compliance.ATO succeeds faster"
    success_rate_improvement: "+35%"
    ato_days: 85 (vs 130 for Waterfall)
    
  - pattern: "Personnel.Security.ISSO assigned early → 60% faster ATO"
    early_assignment: "Within first 2 weeks"
    avg_ato_days: 75 (vs 190 for late assignment)
```

### Success Factor Analysis

```python
def analyze_success_factors(projects):
    """
    Identify factors that correlate with project success
    """
    successful = [p for p in projects if p.status == 'Completed' and p.on_time and p.on_budget]
    failed = [p for p in projects if p.status in ['Cancelled', 'Failed'] or p.days_late > 30]
    
    factors = {}
    
    # Analyze tag presence
    for tag in get_all_tags(projects):
        success_with = len([p for p in successful if tag in p.tags])
        success_without = len(successful) - success_with
        fail_with = len([p for p in failed if tag in p.tags])
        fail_without = len(failed) - fail_with
        
        # Calculate lift (how much does this tag improve success rate?)
        success_rate_with = success_with / (success_with + fail_with) if (success_with + fail_with) > 0 else 0
        success_rate_without = success_without / (success_without + fail_without) if (success_without + fail_without) > 0 else 0
        lift = success_rate_with - success_rate_without
        
        if abs(lift) > 0.15:  # Significant impact
            factors[tag] = {
                'lift': lift,
                'success_rate_with': success_rate_with,
                'success_rate_without': success_rate_without,
                'sample_size': success_with + fail_with
            }
    
    return sorted(factors.items(), key=lambda x: abs(x[1]['lift']), reverse=True)
```

**Example Output**:

```yaml
success_factors:
  positive:
    - tag: "Process.Quality.Automated_Testing"
      lift: +0.42
      success_rate_with_tag: 0.89
      success_rate_without_tag: 0.47
      insight: "Automated testing improves success rate by 42%"
      
    - tag: "Personnel.Leadership.TechnicalLead.Assigned"
      lift: +0.35
      success_rate_with_tag: 0.84
      success_rate_without_tag: 0.49
      insight: "Dedicated technical lead critical for success"
      
  negative:
    - tag: "Project.Timeline.Aggressive"
      lift: -0.38
      success_rate_with_tag: 0.32
      success_rate_without_tag: 0.70
      insight: "Aggressive timelines correlate with 38% lower success"
      
    - tag: "Personnel.Resource.Shared.>3_Projects"
      lift: -0.28
      insight: "Resources on >3 projects simultaneously struggle"
```

---

## Bottleneck Detection

### Resource Bottlenecks

```python
def detect_resource_bottlenecks():
    """
    Identify capability shortages that are blocking projects
    """
    bottlenecks = []
    
    # Get all requirements from active/planned projects
    all_requirements = get_project_requirements(status=['Active', 'Planned'])
    
    # Group by capability tag
    demand = Counter(all_requirements)
    
    # Get available personnel by capability
    for capability, required_count in demand.most_common():
        available_personnel = get_personnel_with_capability(capability)
        available_capacity = calculate_available_capacity(available_personnel)
        
        # Calculate shortfall
        shortfall = required_count - available_capacity
        
        if shortfall > 0:
            affected_projects = get_projects_requiring(capability)
            
            bottlenecks.append({
                'capability': capability,
                'demand': required_count,
                'supply': available_capacity,
                'shortfall': shortfall,
                'utilization': (required_count / available_capacity * 100) if available_capacity > 0 else float('inf'),
                'affected_projects': affected_projects,
                'severity': calculate_severity(shortfall, affected_projects),
                'estimated_delay': estimate_delay_impact(shortfall, affected_projects)
            })
    
    return sorted(bottlenecks, key=lambda x: x['severity'], reverse=True)
```

**Example Output**:

```yaml
resource_bottlenecks:
  - capability: "Personnel.Engineer.Security"
    severity: CRITICAL
    demand: 8 projects
    supply: 2 engineers (200% capacity available)
    shortfall: 6 engineer-equivalents
    utilization: 400%
    affected_projects:
      - Supply Chain Dashboard (blocked, waiting 45 days)
      - Intelligence Portal (delayed 30 days)
      - Asset Tracking (not started, planned Q3)
      - Fleet Management (not started, planned Q3)
      - [4 more projects]
    
    estimated_impact:
      avg_delay_per_project: 45 days
      total_delay_cost: $1.2M
      projects_at_risk: 8
    
    recommendations:
      immediate:
        - "Hire/contract 4 security engineers immediately"
        - "Cost: $600K (4 contractors @ $150K each)"
        - "Timeline: Available in 30 days"
      
      short_term:
        - "Train 2 existing systems engineers in security"
        - "Cost: $20K training"
        - "Timeline: 3 months to proficiency"
      
      strategic:
        - "Establish security engineering team (6 FTEs)"
        - "Cost: $900K annually"
        - "ROI: Payback in 18 months via reduced delays"

  - capability: "Environment.Infrastructure.IL6"
    severity: HIGH
    demand: 6 projects
    supply: 1 enclave (capacity: 100%)
    shortfall: 1 additional enclave needed
    
    affected_projects:
      - Intelligence Dashboard (waiting for space)
      - Classified Workflows (delayed 2 months)
      - [4 more projects]
    
    recommendations:
      - "Provision 2 additional IL6 enclaves"
      - "Cost: $450K (hardware, accreditation)"
      - "Timeline: 6 months for full ATO"
      - "ROI: Unblock $3.5M in projects"
```

### Infrastructure Bottlenecks

```python
def detect_infrastructure_bottlenecks():
    """
    Identify infrastructure capacity issues
    """
    bottlenecks = []
    
    # Check cloud capacity
    cloud_utilization = get_cloud_utilization()
    if cloud_utilization['avg'] > 0.85:
        bottlenecks.append({
            'type': 'cloud_capacity',
            'severity': 'HIGH',
            'current_utilization': cloud_utilization,
            'affected_projects': get_cloud_projects(),
            'recommendation': 'Increase cloud allocation'
        })
    
    # Check classified environments
    for classification in ['IL4', 'IL5', 'IL6']:
        envs = get_environments(classification)
        if envs['utilization'] > 0.90:
            bottlenecks.append({
                'type': 'classified_environment',
                'classification': classification,
                'severity': 'CRITICAL' if envs['utilization'] > 0.95 else 'HIGH',
                'waiting_projects': envs['queued_projects'],
                'recommendation': f'Provision additional {classification} environment'
            })
    
    return bottlenecks
```

### Process Bottlenecks

```python
def detect_process_bottlenecks():
    """
    Identify process inefficiencies causing delays
    """
    bottlenecks = []
    
    # ATO process analysis
    ato_projects = get_projects_in_ato_process()
    avg_ato_days = np.mean([p.days_in_ato for p in ato_projects])
    
    if avg_ato_days > 90:
        bottlenecks.append({
            'process': 'ATO (Authority to Operate)',
            'severity': 'HIGH',
            'avg_duration': f'{avg_ato_days} days',
            'expected_duration': '45-60 days',
            'impact': f'{len(ato_projects)} projects delayed',
            'root_causes': analyze_ato_delays(ato_projects),
            'recommendations': [
                'Implement continuous ATO process',
                'Increase ISSO staffing',
                'Automate compliance checking'
            ]
        })
    
    return bottlenecks
```

---

## Consolidation Opportunities

### Framework Consolidation

```python
def identify_framework_consolidation():
    """
    Find opportunities to consolidate redundant frameworks
    """
    opportunities = []
    
    # Analyze each framework category
    for category in ['FrontEnd', 'BackEnd', 'Database', 'Mobile']:
        frameworks = get_frameworks_in_category(category)
        
        if len(frameworks) > 3:  # Too many similar frameworks
            usage_analysis = analyze_framework_usage(frameworks)
            
            # Identify primary frameworks (high usage)
            primary = [f for f in usage_analysis if f['project_count'] >= 3]
            
            # Identify candidates for sunset (low usage)
            sunset_candidates = [f for f in usage_analysis if f['project_count'] <= 2]
            
            if sunset_candidates:
                # Calculate consolidation ROI
                consolidation_cost = estimate_migration_cost(sunset_candidates)
                annual_savings = calculate_annual_savings(sunset_candidates)
                payback_months = (consolidation_cost / annual_savings) * 12
                
                opportunities.append({
                    'category': category,
                    'current_frameworks': len(frameworks),
                    'recommended_frameworks': len(primary),
                    'frameworks_to_sunset': [f['name'] for f in sunset_candidates],
                    'affected_projects': [f['projects'] for f in sunset_candidates],
                    'migration_cost': consolidation_cost,
                    'annual_savings': annual_savings,
                    'payback_period_months': payback_months,
                    'priority': 'HIGH' if payback_months < 18 else 'MEDIUM'
                })
    
    return sorted(opportunities, key=lambda x: x['annual_savings'], reverse=True)
```

**Example Output**:

```yaml
consolidation_opportunities:
  - category: "Frontend Frameworks"
    current_count: 5 (Vue, React, Angular, Svelte, Ember)
    recommended_count: 2 (Vue, React)
    priority: HIGH
    
    frameworks_to_sunset:
      - Ember:
          projects: 1 (legacy maintenance)
          annual_cost: $45K (maintenance, training)
          
      - Svelte:
          projects: 2 (experimental prototypes)
          annual_cost: $35K
          
      - Angular:
          projects: 2 (can migrate to React)
          annual_cost: $50K
    
    migration_plan:
      - Ember project: "Maintain until retirement in Q4 2026"
      - Svelte projects: "Migrate to Vue (similar reactive model)"
      - Angular projects: "Migrate to React (team preference)"
      
    financial_analysis:
      one_time_migration_cost: $180K
      annual_savings: $130K
      payback_period: 16.6 months
      3_year_roi: $210K
      
    non_financial_benefits:
      - "Simplified hiring (2 skill sets vs 5)"
      - "Improved knowledge sharing"
      - "Reduced training costs"
      - "Better library/plugin ecosystem"
      
    recommended_action: "APPROVE - Proceed with migration in Q3 2026"

  - category: "Backend Frameworks"
    current_count: 7
    recommended_count: 2 (.NET Core, FastAPI)
    priority: MEDIUM
    
    annual_savings: $85K
    payback_period: 24 months
    
    recommended_action: "DEFER - Focus on frontend consolidation first"
```

---

## Risk Assessment

### Similar Project Analysis

When a new project is proposed, analyze similar historical projects:

```python
def assess_project_risk(new_project):
    """
    Predict risk based on similar historical projects
    """
    # Find similar projects (by tag similarity)
    similar_projects = find_similar_projects(
        new_project.tags,
        min_similarity=0.6
    )
    
    if not similar_projects:
        return {
            'risk_level': 'UNKNOWN',
            'confidence': 'LOW',
            'message': 'No similar historical projects found'
        }
    
    # Analyze outcomes
    outcomes = {
        'completed_on_time': len([p for p in similar_projects if p.on_time]),
        'completed_late': len([p for p in similar_projects if p.days_late > 0]),
        'failed': len([p for p in similar_projects if p.status == 'Failed']),
        'total': len(similar_projects)
    }
    
    success_rate = outcomes['completed_on_time'] / outcomes['total']
    avg_delay = np.mean([p.days_late for p in similar_projects if p.days_late > 0])
    
    # Identify common risk factors
    risk_factors = identify_risk_factors(similar_projects)
    
    # Risk level determination
    if success_rate >= 0.80:
        risk_level = 'LOW'
    elif success_rate >= 0.60:
        risk_level = 'MEDIUM'
    else:
        risk_level = 'HIGH'
    
    return {
        'risk_level': risk_level,
        'success_rate': success_rate,
        'similar_projects_count': outcomes['total'],
        'avg_delay_days': avg_delay if avg_delay else 0,
        'risk_factors': risk_factors,
        'recommendations': generate_risk_mitigations(risk_factors)
    }
```

**Example Output**:

```yaml
risk_assessment:
  project: "Fleet Workflow Modernization"
  
  similar_projects_found: 8
  similarity_scores: [0.92, 0.88, 0.85, 0.82, 0.78, 0.75, 0.72, 0.68]
  
  historical_performance:
    completed_on_time: 6 projects (75%)
    completed_late: 1 project (avg 28 days late)
    failed: 1 project
    success_rate: 75%
    
  risk_level: MEDIUM
  confidence: HIGH (8 similar projects)
  
  identified_risk_factors:
    - "ATO process delays (3 of 8 projects)"
      impact: "Avg 35 day delay"
      mitigation: "Engage ISSO in week 1, not week 8"
      
    - "Resource contention for security engineers"
      impact: "2 projects delayed 20+ days"
      mitigation: "Pre-allocate security resource before kickoff"
      
    - "Third-party API integration complexity"
      impact: "1 project failed due to API limitations"
      mitigation: "Validate API capabilities in discovery phase"
  
  recommended_mitigations:
    immediate:
      - "Assign ISSO to project team at kickoff"
      - "Reserve security engineer (40%) for duration"
      - "2-week discovery phase for API validation"
      
    planning:
      - "Add 2-week buffer to schedule"
      - "Weekly security checkpoints"
      - "API proof-of-concept before full development"
      
  adjusted_estimate:
    original_timeline: 20 weeks
    recommended_timeline: 22 weeks (with buffer)
    original_budget: $450K
    recommended_budget: $480K (with contingency)
    
  predicted_success_rate: 85% (with mitigations applied)
```

---

## Predictive Analytics

### Demand Forecasting

```python
def forecast_resource_demand(months_ahead=6):
    """
    Predict future resource demand based on trends
    """
    # Get historical project starts
    historical = get_projects_by_start_month(months_back=12)
    
    # Fit trend model
    from sklearn.linear_model import LinearRegression
    model = LinearRegression()
    X = np.array(range(len(historical))).reshape(-1, 1)
    y = np.array([len(projects) for projects in historical])
    model.fit(X, y)
    
    # Forecast future months
    future_X = np.array(range(len(historical), len(historical) + months_ahead)).reshape(-1, 1)
    forecasted_projects = model.predict(future_X)
    
    # For each forecasted month, predict required capabilities
    forecast = []
    for month_idx, num_projects in enumerate(forecasted_projects):
        # Based on historical tag distribution
        capabilities_needed = estimate_capabilities_for_projects(
            num_projects,
            historical_tag_distribution()
        )
        
        forecast.append({
            'month': get_future_month(month_idx),
            'predicted_projects': int(num_projects),
            'capabilities_needed': capabilities_needed
        })
    
    return forecast
```

**Example Output**:

```yaml
demand_forecast:
  forecast_period: "July - December 2026"
  confidence: 72%
  
  by_month:
    july_2026:
      predicted_new_projects: 4
      capabilities_needed:
        "Personnel.Developer.FrontEnd": 6
        "Personnel.Developer.BackEnd": 5
        "Personnel.Engineer.Security": 2
        "Personnel.DevOps": 3
        
    august_2026:
      predicted_new_projects: 5
      capabilities_needed:
        "Personnel.Developer.FrontEnd": 7
        "Personnel.Developer.BackEnd": 6
        "Personnel.Engineer.Security": 3
        "Personnel.DevOps": 4
        
  capacity_analysis:
    current_capacity:
      "Personnel.Developer.FrontEnd": 4 (supply)
      "Personnel.Developer.BackEnd": 5 (supply)
      "Personnel.Engineer.Security": 2 (supply)
      "Personnel.DevOps": 3 (supply)
      
    predicted_shortfalls:
      q3_2026:
        "Personnel.Developer.FrontEnd": -3 (60% shortage)
        "Personnel.Engineer.Security": -2 (100% shortage)
        
      q4_2026:
        "Personnel.Developer.FrontEnd": -4 (80% shortage)
        "Personnel.Engineer.Security": -3 (150% shortage)
        "Personnel.DevOps": -2 (66% shortage)
  
  recommended_actions:
    immediate:
      - "Post 3 frontend developer positions"
      - "Contract 2 security engineers"
      
    q3_2026:
      - "Hire 1 permanent security engineer"
      - "Train 2 developers in DevOps practices"
      
    strategic:
      - "Establish security COE with 6 FTEs"
      - "DevOps training program for existing staff"
```

---

## Quarterly Intelligence Report

### Report Generation

```python
def generate_quarterly_intelligence_report(quarter, year):
    """
    Comprehensive quarterly analysis and recommendations
    """
    report = {
        'period': f'Q{quarter} FY{year}',
        'generated_date': datetime.now()
    }
    
    # 1. Portfolio Health
    projects = get_projects_in_quarter(quarter, year)
    report['portfolio'] = analyze_portfolio_health(projects)
    
    # 2. Bottleneck Analysis
    report['bottlenecks'] = {
        'resource': detect_resource_bottlenecks(),
        'infrastructure': detect_infrastructure_bottlenecks(),
        'process': detect_process_bottlenecks()
    }
    
    # 3. Consolidation Opportunities
    report['consolidation'] = identify_consolidation_opportunities()
    
    # 4. Pattern Mining
    new_rules = mine_dependency_patterns(projects)
    success_patterns = analyze_success_patterns(projects)
    
    report['learned_patterns'] = {
        'new_dependency_rules': new_rules[:10],
        'success_factors': success_patterns[:5],
        'risk_indicators': identify_risk_patterns(projects)
    }
    
    # 5. Strategic Recommendations
    report['strategic_recommendations'] = generate_strategic_recommendations(report)
    
    # 6. Executive Summary
    report['executive_summary'] = generate_executive_summary(report)
    
    return report
```

---

## Best Practices

### For Analysts

1. **Review patterns weekly** - New insights emerge continuously
2. **Validate recommendations** - Confirm findings with stakeholders
3. **Document outcomes** - Record successes AND failures
4. **Update regularly** - Keep project status current
5. **Be honest** - Accurate data more valuable than optimistic data

### For Decision Makers

1. **Review quarterly reports** - Stay informed on portfolio health
2. **Prioritize by ROI** - Focus on high-impact opportunities
3. **Address bottlenecks proactively** - Don't wait for crisis
4. **Invest in consolidation** - Reduce long-term technical debt
5. **Learn from patterns** - Apply historical insights to new projects

---

## Related Documentation

- [Governance Workflows](Governance-Workflows) - How analytics inform decisions
- [Resource Management](Resource-Management) - Capacity planning details
- [API Reference](API-Reference) - Analytics API endpoints

---

*Last Updated: 2026-07-01*
