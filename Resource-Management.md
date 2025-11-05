# Resource Management

Comprehensive guide to intelligent resource matching, allocation, and capacity planning.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Resource Matching](#resource-matching)
- [Capacity Planning](#capacity-planning)
- [Allocation Management](#allocation-management)
- [Contention Resolution](#contention-resolution)
- [Capability Development](#capability-development)
- [Dashboard & Reporting](#dashboard--reporting)

---

## Overview

The resource management system provides **intelligent, tag-based matching** of personnel to project requirements, enabling:

- **Automated matching** - Find qualified resources instantly
- **Capacity tracking** - Monitor utilization across portfolio
- **Conflict detection** - Identify over-allocation proactively
- **Gap analysis** - Discover capability shortfalls
- **Strategic planning** - Forecast future resource needs

### Key Concepts

```
Personnel Capability Tags ← matched to → Project Requirement Tags

Example:
Person: Jane Doe
  - Personnel.Developer.FrontEnd.Vue
  - Personnel.Developer.FrontEnd.React
  - Frameworks.FrontEnd.Vue
  - Tooling.CI_CD.GitHubActions

Project: Supply Chain Dashboard
  Requirements:
    - Personnel.Developer.FrontEnd.Vue
    - Personnel.Developer.BackEnd.API

Match Result:
  Jane Doe → FrontEnd requirement (95% match)
  Need to find → BackEnd developer
```

---

## Resource Matching

### Matching Algorithm

The system uses **multi-factor matching** to find qualified resources:

```python
def calculate_match_score(person, requirement):
    """
    Calculate match quality between person and requirement
    Returns: 0.0 to 1.0
    """
    
    # Factor 1: Exact tag match (40% weight)
    exact_match = 1.0 if requirement in person.capability_tags else 0.0
    
    # Factor 2: Hierarchical match (30% weight)
    # e.g., Personnel.Developer.FullStack matches Personnel.Developer.FrontEnd
    hierarchical_match = check_hierarchical_match(
        person.capability_tags,
        requirement
    )
    
    # Factor 3: Availability (20% weight)
    availability = calculate_availability(
        person.allocations,
        project.start_date,
        project.end_date
    )
    
    # Factor 4: Historical performance (10% weight)
    performance = calculate_historical_performance(
        person,
        requirement
    )
    
    total_score = (
        exact_match * 0.4 +
        hierarchical_match * 0.3 +
        availability * 0.2 +
        performance * 0.1
    )
    
    return total_score
```

### Match Score Interpretation

| Score Range | Interpretation | Recommendation |
|-------------|----------------|----------------|
| 0.90 - 1.00 | Excellent match | Strongly recommend |
| 0.75 - 0.89 | Good match | Recommend with confidence |
| 0.60 - 0.74 | Adequate match | Acceptable, may need support |
| 0.40 - 0.59 | Weak match | Consider training or pairing |
| 0.00 - 0.39 | Poor match | Find alternative resource |

### Example Match Result

```yaml
requirement: Personnel.Developer.BackEnd.Python

top_matches:
  - person: Sarah Johnson
    match_score: 0.92
    breakdown:
      exact_match: YES (Personnel.Developer.BackEnd.Python)
      availability: 60% (available)
      performance_history: Excellent (completed 4 similar projects)
    recommendation: "STRONGLY RECOMMEND - Perfect fit"
    
  - person: Mike Chen
    match_score: 0.78
    breakdown:
      exact_match: NO
      hierarchical_match: YES (Personnel.Developer.FullStack)
      availability: 40% (available)
      performance_history: Good (completed 2 related projects)
    recommendation: "GOOD MATCH - Has broader experience"
    
  - person: Emily Rodriguez
    match_score: 0.45
    breakdown:
      exact_match: NO
      hierarchical_match: NO
      availability: 80% (available)
      performance_history: Limited (no Python experience)
    recommendation: "WEAK MATCH - Would need training"
```

### Handling No Matches

When no suitable resources are found:

```yaml
matches:
  - requirement: Personnel.Developer.FrontEnd.Vue
    found: true
    candidate: Jane Doe (score: 0.95)
  
  - requirement: Personnel.Engineer.Security
    found: false
    candidates: []
    
    gap_analysis:
      severity: CRITICAL
      reason: "No personnel with Personnel.Engineer.Security available"
      current_capacity: 2 security engineers
      current_utilization: 400% (8 projects / 2 engineers)
      
      recommendations:
        option_1:
          action: "Hire security engineer"
          timeline: "3-6 months"
          cost: "$150K annually"
        
        option_2:
          action: "Contract security engineer"
          timeline: "1 month"
          cost: "$200K annually"
        
        option_3:
          action: "Defer project until Q4"
          timeline: "Immediate"
          cost: "$0"
          impact: "Project delay"
```

---

## Capacity Planning

### Utilization Tracking

The system tracks allocation percentage by time period:

```python
class ResourceAllocation:
    person_id: UUID
    project_id: UUID
    allocation_percent: Decimal  # 0.0 to 100.0
    start_date: Date
    end_date: Date
```

**Example**:
```yaml
person: Jane Doe
allocations:
  - project: PROJ-001
    allocation: 80%
    period: 2026-04-01 to 2026-06-30
  
  - project: PROJ-004
    allocation: 20%
    period: 2026-05-01 to 2026-07-31

total_utilization:
  April: 80%
  May-June: 100%
  July: 20%
```

### Capacity Queries

#### Current Utilization

```sql
-- Get current utilization for all personnel
SELECT 
  p.name,
  p.email,
  SUM(ra.allocation_percent) as total_allocation,
  COUNT(DISTINCT ra.project_id) as active_projects
FROM personnel p
LEFT JOIN resource_allocations ra 
  ON p.id = ra.personnel_id 
  AND CURRENT_DATE BETWEEN ra.start_date AND COALESCE(ra.end_date, CURRENT_DATE + INTERVAL '10 years')
GROUP BY p.id, p.name, p.email
ORDER BY total_allocation DESC;
```

#### Future Availability

```sql
-- Find available personnel for specific time period and capability
SELECT 
  p.name,
  pc.tag,
  100 - COALESCE(SUM(ra.allocation_percent), 0) as available_capacity
FROM personnel p
JOIN personnel_capabilities pc ON p.id = pc.personnel_id
LEFT JOIN resource_allocations ra 
  ON p.id = ra.personnel_id
  AND ra.start_date <= '2026-07-01'
  AND COALESCE(ra.end_date, '2099-12-31') >= '2026-06-01'
WHERE pc.tag LIKE 'Personnel.Developer.FrontEnd%'
GROUP BY p.id, p.name, pc.tag
HAVING 100 - COALESCE(SUM(ra.allocation_percent), 0) >= 40
ORDER BY available_capacity DESC;
```

### Utilization Dashboard

Visual representation:

```
Resource Utilization Heatmap (June 2026)

Person              | Week 1 | Week 2 | Week 3 | Week 4 | Avg
--------------------|--------|--------|--------|--------|-----
Jane Doe            | ████░  | ████░  | █████  | █████  | 90%
Sarah Johnson       | ███░░  | ███░░  | ███░░  | ███░░  | 60%
Mike Chen           | █████+ | █████+ | █████+ | █████  | 110% ⚠️
Emily Rodriguez     | ██░░░  | ██░░░  | ███░░  | ██░░░  | 45%
Alex Thompson       | ████░  | ████░  | █████  | ████░  | 85%

Legend:
░ = 20% capacity
█ = Utilized
+ = Over-allocated (>100%)
⚠️ = Needs attention
```

### Capacity Thresholds

```yaml
utilization_thresholds:
  optimal: 70-85%
  warning: 86-95%
  critical: >95%
  underutilized: <50%

actions:
  warning:
    - "Alert resource manager"
    - "Check for burnout risk"
    
  critical:
    - "Immediate escalation"
    - "Trigger contention resolution workflow"
    - "Consider rebalancing allocations"
    
  underutilized:
    - "Identify training opportunities"
    - "Consider for new projects"
    - "Review skill development needs"
```

---

## Allocation Management

### Creating Allocations

When a project is approved, resources are allocated:

```python
async def allocate_resources(project, matched_resources):
    allocations = []
    
    for match in matched_resources:
        allocation = ResourceAllocation(
            project_id=project.id,
            personnel_id=match.person_id,
            allocation_percent=calculate_recommended_allocation(match, project),
            start_date=project.start_date,
            end_date=project.end_date,
            status="Pending"
        )
        
        # Check for conflicts
        conflicts = check_allocation_conflicts(allocation)
        if conflicts:
            allocation.status = "Conflicted"
            allocation.conflicts = conflicts
        
        allocations.append(allocation)
    
    return allocations
```

### Allocation States

```yaml
allocation_states:
  Pending:
    description: "Awaiting resource confirmation"
    actions: ["Accept", "Decline"]
    
  Confirmed:
    description: "Resource confirmed and committed"
    can_modify: false
    
  Active:
    description: "Currently working on project"
    can_modify: true
    
  Conflicted:
    description: "Over-allocation detected"
    requires_resolution: true
    
  Completed:
    description: "Allocation ended"
    historical: true
```

### Modifying Allocations

```python
async def modify_allocation(allocation_id, new_percent, reason):
    allocation = await get_allocation(allocation_id)
    
    # Validate new allocation doesn't create conflicts
    conflicts = await check_new_allocation(
        allocation.personnel_id,
        new_percent,
        allocation.start_date,
        allocation.end_date
    )
    
    if conflicts:
        return {
            'success': False,
            'conflicts': conflicts,
            'message': 'Modification would create over-allocation'
        }
    
    # Create audit trail
    await create_allocation_history({
        'allocation_id': allocation_id,
        'old_percent': allocation.allocation_percent,
        'new_percent': new_percent,
        'reason': reason,
        'modified_by': current_user(),
        'modified_at': datetime.now()
    })
    
    allocation.allocation_percent = new_percent
    await save(allocation)
    
    return {'success': True}
```

---

## Contention Resolution

### Detection

Contention occurs when total allocations exceed 100%:

```python
def detect_contentions():
    query = """
    SELECT 
      personnel_id,
      SUM(allocation_percent) as total_allocation,
      COUNT(project_id) as project_count
    FROM resource_allocations
    WHERE status = 'Active'
      AND (end_date IS NULL OR end_date >= CURRENT_DATE)
    GROUP BY personnel_id
    HAVING SUM(allocation_percent) > 100
    """
    
    contentions = execute_query(query)
    
    for contention in contentions:
        severity = calculate_severity(contention.total_allocation)
        notify_stakeholders(contention, severity)
    
    return contentions
```

### Resolution Strategies

#### 1. Reduce Allocations Proportionally

```python
def reduce_proportionally(person_id, target_utilization=100):
    allocations = get_active_allocations(person_id)
    current_total = sum(a.allocation_percent for a in allocations)
    reduction_factor = target_utilization / current_total
    
    for allocation in allocations:
        new_allocation = allocation.allocation_percent * reduction_factor
        timeline_extension = calculate_timeline_extension(
            allocation,
            new_allocation
        )
        
        yield {
            'allocation': allocation,
            'current_percent': allocation.allocation_percent,
            'new_percent': new_allocation,
            'timeline_impact': timeline_extension,
            'project_manager': allocation.project.manager
        }
```

#### 2. Find Substitute Resources

```python
def find_substitutes(person, over_allocated_projects):
    # Get person's capabilities
    capabilities = person.capability_tags
    
    # For each over-allocated project, find alternates
    substitution_options = []
    
    for project in over_allocated_projects:
        requirements = project.requirements
        
        # Find other people with matching capabilities
        alternates = find_matching_personnel(
            requirements,
            exclude=[person.id],
            min_availability=30
        )
        
        for alt in alternates:
            substitution_options.append({
                'project': project,
                'current_person': person,
                'substitute': alt,
                'match_score': alt.match_score,
                'transition_cost': estimate_transition_cost(project, person, alt)
            })
    
    return sorted(substitution_options, key=lambda x: x['match_score'], reverse=True)
```

#### 3. Defer Lower Priority Projects

```python
def defer_low_priority(person_allocations):
    # Sort projects by priority
    sorted_projects = sorted(
        person_allocations,
        key=lambda a: get_project_priority(a.project_id)
    )
    
    deferral_options = []
    freed_capacity = 0
    
    for allocation in sorted_projects:
        project = allocation.project
        
        # Calculate impact of deferring
        impact = {
            'project': project,
            'freed_capacity': allocation.allocation_percent,
            'delay_cost': calculate_delay_cost(project),
            'strategic_impact': assess_strategic_impact(project),
            'alternative_timeline': suggest_new_timeline(project)
        }
        
        freed_capacity += allocation.allocation_percent
        deferral_options.append(impact)
        
        if freed_capacity >= 40:  # Enough to resolve contention
            break
    
    return deferral_options
```

---

## Capability Development

### Gap Identification

```python
def identify_capability_gaps():
    # Get all project requirements from active/planned projects
    all_requirements = get_all_project_requirements()
    
    # Get organizational capabilities
    org_capabilities = get_org_capabilities()
    
    gaps = []
    
    for req_tag in set(all_requirements):
        # Count how many people have this capability
        personnel_count = count_personnel_with_tag(req_tag)
        
        # Count how many projects need it
        demand_count = count_projects_needing_tag(req_tag)
        
        if personnel_count == 0:
            severity = 'CRITICAL'
        elif demand_count / personnel_count > 3:
            severity = 'HIGH'
        elif demand_count / personnel_count > 2:
            severity = 'MEDIUM'
        else:
            continue
        
        gaps.append({
            'capability': req_tag,
            'current_personnel': personnel_count,
            'demand': demand_count,
            'ratio': demand_count / personnel_count if personnel_count > 0 else float('inf'),
            'severity': severity,
            'affected_projects': get_projects_needing_tag(req_tag)
        })
    
    return sorted(gaps, key=lambda x: x['ratio'], reverse=True)
```

### Training Recommendations

```yaml
training_recommendations:
  - capability: Personnel.Developer.FrontEnd.Vue
    current_personnel: 2
    demand: 8 projects
    shortage: 2-3 people needed
    
    options:
      train_existing:
        candidates:
          - name: Emily Rodriguez
            current: Personnel.Developer.FrontEnd.React
            similarity: 0.85
            training_time: 2-4 weeks
            cost: $3,000
            
          - name: Alex Thompson
            current: Personnel.Developer.BackEnd.Python
            similarity: 0.60
            training_time: 6-8 weeks
            cost: $5,000
      
      hire_new:
        timeline: 3-6 months
        cost: $150,000 annually
        
    recommendation: "Train Emily Rodriguez immediately, plan new hire for Q3"
```

---

## Dashboard & Reporting

### Resource Utilization Dashboard

**Key Metrics**:
- Average utilization: 84%
- Over-allocated personnel: 3
- Underutilized personnel: 5
- Capability gaps: 7

**Visualizations**:
1. **Utilization Heatmap** - Color-coded calendar view
2. **Allocation Timeline** - Gantt-style resource view
3. **Capability Coverage** - Tag-based gap analysis
4. **Forecast View** - 3-6 month capacity projection

### Reports

#### Monthly Resource Report

```yaml
report_period: June 2026

summary:
  total_personnel: 42
  average_utilization: 84%
  peak_utilization: 92% (week of June 10)
  contentions_detected: 2
  contentions_resolved: 2

top_utilized:
  - Mike Chen: 110% → resolved via reallocation
  - Jane Doe: 95%
  - Alex Thompson: 90%

underutilized:
  - Emily Rodriguez: 45% → assigned to 2 new projects
  - David Kim: 52% → training in Vue.js

capability_gaps:
  critical:
    - Personnel.Engineer.Security (0 available, 4 needed)
  high:
    - Personnel.Developer.BackEnd.Python (2 available, 7 needed)

actions_taken:
  - Hired 1 security engineer (start date: July 1)
  - Training Emily Rodriguez in Vue.js
  - Deferred 1 low-priority project

recommendations:
  - Hire additional Python developer by Q3
  - Cross-train 2 C# developers in Python
  - Monitor Mike Chen and Jane Doe for burnout risk
```

---

## Best Practices

### For Resource Managers

1. **Monitor daily** - Check utilization heatmap every morning
2. **Act quickly** - Address over-allocations within 48 hours
3. **Plan ahead** - Look 3-6 months forward for capacity needs
4. **Develop talent** - Invest in training to fill gaps
5. **Document skills** - Keep capability tags up-to-date

### For Project Managers

1. **Be realistic** - Don't underestimate resource needs
2. **Request early** - Allow time for resource sourcing
3. **Communicate changes** - Update allocations promptly
4. **Flexible on who** - Focus on capability, not specific people
5. **Plan for ramp-up** - New team members need time to onboard

### For Leadership

1. **Address gaps strategically** - Hire for recurring needs
2. **Invest in training** - Build internal capabilities
3. **Monitor trends** - Watch utilization patterns quarterly
4. **Balance portfolio** - Don't overload high-performers
5. **Celebrate capacity** - Recognize good resource management

---

## Related Documentation

- [Governance Workflows](Governance-Workflows) - How resources are allocated through workflows
- [Analytics & Intelligence](Analytics-Intelligence) - Strategic capacity planning
- [API Reference](API-Reference) - Resource management API endpoints

---

*Last Updated: 2026-07-01*
