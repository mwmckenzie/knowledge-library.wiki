# Dynamic Tags YAML

```yaml
# Dynamic Tag Rules
# 
# Dynamic tags are computed from rules, not stored explicitly.
# These tags are derived from combinations of static tags.
#
# Version: 2.0.0
# Last Updated: 2024-11-12

# ============================================================================
# PERSONNEL DYNAMIC TAGS
# ============================================================================

dynamic_tags:
  
  # Full-Stack Developer
  - tag: Personnel.Development.FullStack
    requires_all:
      - Personnel.Development.FrontEnd.*
      - Personnel.Development.BackEnd.*
    description: "Has both frontend and backend development capabilities"
    
  # Frontend Expert
  - tag: Personnel.Development.FrontEnd.Expert
    requires_count:
      pattern: Personnel.Development.FrontEnd.*
      minimum: 3
    description: "Proficient in 3 or more frontend frameworks"
    
  # Backend Expert
  - tag: Personnel.Development.BackEnd.Expert
    requires_count:
      pattern: Personnel.Development.BackEnd.*
      minimum: 3
    description: "Proficient in 3 or more backend frameworks"
    
  # Specialist
  - tag: Personnel.Specialist
    requires_count:
      pattern: Personnel.Development.*
      maximum: 2
    description: "Focused specialist in 1-2 technologies"
    
  # Generalist
  - tag: Personnel.Generalist
    requires_count:
      pattern: Personnel.Development.*
      minimum: 5
    description: "Generalist with experience across 5+ technologies"
    
  # Polyglot Developer
  - tag: Personnel.Development.Polyglot
    requires_count_unique:
      patterns:
        - Personnel.Development.*.Python
        - Personnel.Development.*.JavaScript
        - Personnel.Development.*.TypeScript
        - Personnel.Development.*.CSharp
        - Personnel.Development.*.Go
        - Personnel.Development.*.Rust
      minimum: 3
    description: "Proficient in 3 or more programming languages"
    
  # T-Shaped Developer
  - tag: Personnel.Development.TShaped
    requires:
      deep_expertise:
        pattern: Personnel.Development.*
        minimum: 3  # Deep in one area
      breadth:
        unique_domains: 3  # Exposure to 3+ different domains
    description: "Deep expertise in one area plus breadth across multiple domains"

  # Cloud Expert
  - tag: Personnel.Infrastructure.CloudExpert
    requires_count:
      patterns:
        - Personnel.Infrastructure.*.AWS
        - Personnel.Infrastructure.*.Azure
        - Personnel.Infrastructure.*.GCP
      minimum: 2
    description: "Experience with 2 or more cloud platforms"

# ============================================================================
# PROJECT RISK INDICATORS (Dynamic)
# ============================================================================

  # Under-staffed Project
  - tag: Project.Risk.UnderStaffed
    condition: |
      required_personnel_count > assigned_personnel_count
    description: "Project has insufficient personnel resources"
    
  # No Security Review
  - tag: Project.Risk.NoSecurityReview
    requires_all:
      - Environment.Security.Classification.Secret
    requires_none:
      - Personnel.Security.*
    description: "Classified project without assigned security personnel"
    
  # Single Point of Failure
  - tag: Project.Risk.SinglePointOfFailure
    condition: |
      critical_capability_has_only_one_person
    description: "Critical technology has only 1 person with capability"
    
  # Tech Stack Mismatch
  - tag: Project.Risk.TechStackMismatch
    condition: |
      required_frameworks_not_in_personnel_capabilities
    description: "Required frameworks don't match available personnel capabilities"

# ============================================================================
# RESOURCE UTILIZATION (Dynamic)
# ============================================================================

  # Optimal Utilization
  - tag: Personnel.Utilization.Optimal
    condition: |
      allocation_percent >= 70 AND allocation_percent <= 85
    description: "Personnel at optimal utilization (70-85%)"
    
  # Over-allocated
  - tag: Personnel.Utilization.Overallocated
    condition: |
      allocation_percent > 95
    description: "Personnel over-allocated (>95%)"
    severity: high
    
  # Available
  - tag: Personnel.Utilization.Available
    condition: |
      allocation_percent < 50
    description: "Personnel has significant available capacity (<50%)"
    
  # Burnout Risk
  - tag: Personnel.Risk.Burnout
    condition: |
      allocation_percent > 95 AND duration_weeks > 8
    description: "Personnel over-allocated for extended period"
    severity: critical

# ============================================================================
# GOVERNANCE COMPLIANCE (Dynamic)
# ============================================================================

  # ATO Ready
  - tag: Governance.Compliance.ATOReady
    requires_all:
      - Governance.Compliance.ATO.NIST_800_53
      - Personnel.Security.Compliance.ISSO
      - Knowledge.Documentation.Architecture.SystemDesign
      - Environment.Security.STIG.*
    description: "Project meets all ATO prerequisites"
    
  # Compliance Gap
  - tag: Governance.Risk.ComplianceGap
    requires_any:
      - Environment.Security.Classification.Secret
    requires_none:
      - Governance.Compliance.Security.*
    description: "Classified project missing required compliance tags"

# ============================================================================
# SUCCESS PATTERNS (Dynamic - Based on Historical Data)
# ============================================================================

  # Proven Stack
  - tag: Project.Pattern.ProvenStack
    requires_all:
      - Frameworks.Development.FrontEnd.Vue3
      - Frameworks.Development.BackEnd.FastAPI
      - Frameworks.Development.Database.PostgreSQL
    metadata:
      historical_success_rate: 0.92
      avg_completion_days: 145
    description: "Vue3 + FastAPI + PostgreSQL - 92% historical success rate"
    
  # High-Risk Combination
  - tag: Project.Risk.UnprovenStack
    condition: |
      no_historical_projects_with_tag_combination
    description: "Technology combination has no historical success data"

# ============================================================================
# IMPLEMENTATION NOTES
# ============================================================================
#
# Rule Evaluation:
# - Dynamic tags are computed at query time, never stored
# - Rules are evaluated against current static tags
# - Performance: Cache rule evaluations for entities
#
# Rule Types:
# - requires_all: All patterns must match
# - requires_any: At least one pattern must match
# - requires_none: No patterns can match
# - requires_count: Count of matching tags meets threshold
# - condition: Custom logic (language-specific)
#
# Pattern Matching:
# - Wildcards: Personnel.Development.*
# - Exact match: Personnel.Development.FrontEnd.Vue3
# - Multiple patterns: OR logic within requires_any
#
# Future Enhancements:
# - Time-based rules (tags valid only in date ranges)
# - Conditional chains (tag X implies need for tag Y)
# - Machine learning derived rules from historical data
# - Confidence scores for dynamic tag assignments
```