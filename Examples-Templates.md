# Examples & Templates

Practical examples and ready-to-use templates for the Project Governance & Tagging System.

---

## 📋 Table of Contents

- [Project Proposal Templates](#project-proposal-templates)
- [Tag Usage Examples](#tag-usage-examples)
- [API Integration Examples](#api-integration-examples)
- [Workflow Scenarios](#workflow-scenarios)

---

## Project Proposal Templates

### Template 1: Web Application Modernization

```yaml
---
project_name: "Fleet Workflow Portal Modernization"
sponsor_office: "N4"
fiscal_year: 2026

summary: >
  Modernize legacy fleet management system to web-based portal
  with real-time data visualization and mobile access.

tags:
  - Project.Modernization.Legacy.WebApp
  - Frameworks.FrontEnd.Vue3
  - Frameworks.BackEnd.FastAPI
  - Frameworks.Database.PostgreSQL
  - Environment.Deployment.Cloud.AWS
  - Process.Methodology.Agile.Scrum

requirements:
  personnel:
    - Personnel.Developer.FrontEnd.Vue: 1 (80%)
    - Personnel.Developer.BackEnd.API: 1 (80%)
    - Personnel.Engineer.Security: 1 (40%)
    - Personnel.Design.UX: 1 (20%)
  
  infrastructure:
    - Environment.Deployment.Cloud.AWS
    - Environment.Security.Classification.CUI

timeline:
  start_date: "2026-07-01"
  end_date: "2027-01-31"
  duration_weeks: 30

budget:
  total: "$450,000"
  breakdown:
    - personnel: "$350,000"
    - infrastructure: "$50,000"
    - licenses: "$30,000"
    - training: "$20,000"

business_case:
  problem: "Current system is desktop-only, requires VPN, limited reporting"
  solution: "Modern web portal accessible from any device"
  benefits:
    - "40% reduction in workflow completion time"
    - "Mobile access for field personnel"
    - "Real-time dashboards and reporting"
  roi: "Payback in 18 months"
---
```

### Template 2: API Integration

```yaml
---
project_name: "Supply Chain Data Integration"
sponsor_office: "N4"
fiscal_year: 2026

summary: >
  Integrate supply chain management system with asset tracking
  via REST APIs for real-time inventory visibility.

tags:
  - Project.Integration.API
  - Frameworks.BackEnd.NestJS
  - Frameworks.Database.PostgreSQL
  - System.Application.ERP.SAP
  - Environment.Security.Classification.Unclassified

requirements:
  personnel:
    - Personnel.Developer.BackEnd.API: 1 (60%)
    - Personnel.Data.Integration: 1 (40%)
  
  systems:
    - System.Application.ERP.SAP (source)
    - System.Application.AssetTracking (target)

timeline:
  start_date: "2026-08-15"
  end_date: "2026-11-30"
  duration_weeks: 15

budget:
  total: "$180,000"

risks:
  - risk: "SAP API limitations"
    mitigation: "Validate API capabilities in discovery phase"
  - risk: "Data quality issues"
    mitigation: "Implement data validation layer"
---
```

### Template 3: Security Enhancement

```yaml
---
project_name: "Multi-Factor Authentication Implementation"
sponsor_office: "J6"
fiscal_year: 2026

summary: >
  Implement MFA across all web applications to meet
  NIST 800-53 compliance requirements.

tags:
  - Project.Security.Enhancement
  - System.Service.Authentication.MFA
  - Environment.Security.Compliance.NIST_800-53
  - Process.Compliance.ATO

requirements:
  personnel:
    - Personnel.Engineer.Security: 2 (80%)
    - Personnel.Developer.BackEnd: 1 (40%)
  
  compliance:
    - Process.Compliance.ATO.NIST_800-53
    - Environment.Security.Classification.CUI

timeline:
  start_date: "2026-09-01"
  end_date: "2027-03-31"
  duration_weeks: 30

budget:
  total: "$320,000"

compliance_requirements:
  - "IA-2 (NIST 800-53): Multi-factor authentication"
  - "AC-7 (NIST 800-53): Session locking"
---
```

---

## Tag Usage Examples

### Example 1: Full Stack Developer

```yaml
person:
  name: "Jane Doe"
  email: "jane.doe@eucom.mil"
  office: "J6"
  
capability_tags:
  # Primary skills
  - Personnel.Developer.FullStack
  - Personnel.Developer.FrontEnd.Vue
  - Personnel.Developer.BackEnd.Python
  
  # Framework expertise
  - Frameworks.FrontEnd.Vue3
  - Frameworks.FrontEnd.TailwindCSS
  - Frameworks.BackEnd.FastAPI
  - Frameworks.Database.PostgreSQL
  
  # Tools
  - Tooling.CI_CD.GitLabCI
  - Tooling.IDE.VSCode
  - Tooling.VersionControl.Git
  
  # Processes
  - Process.Methodology.Agile.Scrum
  - Process.Quality.CodeReview
  
proficiency_levels:
  Vue3: "Expert"
  FastAPI: "Advanced"
  PostgreSQL: "Intermediate"
```

### Example 2: Modernization Project

```yaml
project:
  name: "Intelligence Dashboard Modernization"
  
tags:
  # Project category
  - Project.Modernization.Legacy.Dashboard
  
  # Technology stack
  - Frameworks.FrontEnd.React
  - Frameworks.BackEnd.ASP_NET_Core
  - Frameworks.Database.SQLServer
  
  # Infrastructure
  - Environment.Deployment.Cloud.Azure
  - Environment.Container.Kubernetes
  
  # Security
  - Environment.Security.Classification.Secret
  - Environment.Security.STIG.RHEL8
  - Process.Compliance.ATO.NIST_800-53
  
  # Methodology
  - Process.Methodology.Agile.SAFe
  - Process.DevOps.CI_CD
  
  # Documentation
  - Knowledge.Documentation.Architecture.C4_Model
  - Knowledge.Documentation.API.OpenAPI
```

---

## API Integration Examples

### Example 1: List Projects (cURL)

```bash
curl -X GET "https://api.governance.eucom.mil/api/projects?status=Active&fiscal_year=2026" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json"
```

### Example 2: Create Project (Python)

```python
import requests

API_BASE = "https://api.governance.eucom.mil/api"
TOKEN = "your-jwt-token-here"

headers = {
    "Authorization": f"Bearer {TOKEN}",
    "Content-Type": "application/json"
}

new_project = {
    "name": "Supply Chain Dashboard",
    "description": "Real-time supply chain visibility",
    "sponsor_office": "N4",
    "fiscal_year": 2026,
    "budget": 350000.00,
    "timeline": {
        "start_date": "2026-07-01",
        "end_date": "2026-12-31"
    },
    "tags": [
        "Project.NewDevelopment.Dashboard",
        "Frameworks.FrontEnd.Vue",
        "Frameworks.BackEnd.FastAPI"
    ],
    "requirements": [
        "Personnel.Developer.FrontEnd.Vue",
        "Personnel.Developer.BackEnd.API"
    ]
}

response = requests.post(
    f"{API_BASE}/projects",
    headers=headers,
    json=new_project
)

if response.status_code == 201:
    project = response.json()
    print(f"Project created: {project['id']}")
    print(f"Status: {project['workflow_status']}")
else:
    print(f"Error: {response.status_code}")
    print(response.json())
```

### Example 3: Find Matching Personnel (JavaScript)

```javascript
const API_BASE = 'https://api.governance.eucom.mil/api';
const TOKEN = 'your-jwt-token-here';

async function findMatchingPersonnel() {
  const requirements = {
    requiredTags: [
      'Personnel.Developer.FrontEnd.Vue',
      'Personnel.Engineer.Security'
    ],
    timeline: {
      startDate: '2026-08-01',
      endDate: '2027-01-31'
    },
    minMatchQuality: 0.7
  };
  
  const response = await fetch(`${API_BASE}/governance/resources/match`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${TOKEN}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(requirements)
  });
  
  const data = await response.json();
  
  data.matches.forEach(match => {
    console.log(`Requirement: ${match.requirement}`);
    match.candidates.forEach(candidate => {
      console.log(`  - ${candidate.person.name}: ${candidate.matchScore} match`);
      console.log(`    Availability: ${candidate.availability.averageAvailability * 100}%`);
    });
  });
  
  data.gaps.forEach(gap => {
    console.log(`GAP: ${gap.requirement}`);
    console.log(`  Severity: ${gap.severity}`);
    console.log(`  Recommendations: ${gap.recommendations.join(', ')}`);
  });
}

findMatchingPersonnel();
```

### Example 4: Check Compliance (C#)

```csharp
using System;
using System.Net.Http;
using System.Text;
using System.Text.Json;
using System.Threading.Tasks;

public class GovernanceApiClient
{
    private readonly HttpClient _client;
    private const string ApiBase = "https://api.governance.eucom.mil/api";
    
    public GovernanceApiClient(string token)
    {
        _client = new HttpClient();
        _client.DefaultRequestHeaders.Add("Authorization", $"Bearer {token}");
    }
    
    public async Task<ComplianceResult> CheckComplianceAsync(Guid projectId)
    {
        var request = new { projectId = projectId };
        var json = JsonSerializer.Serialize(request);
        var content = new StringContent(json, Encoding.UTF8, "application/json");
        
        var response = await _client.PostAsync(
            $"{ApiBase}/governance/compliance/check",
            content
        );
        
        response.EnsureSuccessStatusCode();
        
        var result = await response.Content.ReadAsStringAsync();
        return JsonSerializer.Deserialize<ComplianceResult>(result);
    }
}

public record ComplianceResult(
    Guid ProjectId,
    bool IsCompliant,
    int ComplianceScore,
    ComplianceViolation[] Violations
);

public record ComplianceViolation(
    string Type,
    string Severity,
    string Description,
    string Remediation
);
```

---

## Workflow Scenarios

### Scenario 1: New Project Submission

**Steps**:

1. **Submit proposal**
```bash
curl -X POST "https://api.governance.eucom.mil/api/projects" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @proposal.json
```

2. **System automatically assesses**
- Technical feasibility: 88%
- Resource availability: 75%
- Risk score: 32%
- Overall score: 82%

3. **Routes to Technical Review Committee**
- Automated notification sent
- Review SLA: 3 business days

4. **Committee approves**
- Resources automatically allocated
- Project moves to Active status

5. **Project kickoff**
- Team members notified
- Dashboard access granted

### Scenario 2: Resource Contention Detection

**Steps**:

1. **System detects over-allocation**
- Jane Doe: 140% allocated
- Alert triggered

2. **Generate resolution options**
- Option 1: Reduce allocations proportionally
- Option 2: Find substitute resources
- Option 3: Defer lower priority project

3. **Resource manager selects option**
```bash
curl -X POST "https://api.governance.eucom.mil/api/allocations/resolve" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"contention_id": "123", "resolution": "substitute", "substitute_id": "456"}'
```

4. **System implements resolution**
- Updates allocations
- Notifies affected project managers

### Scenario 3: Quarterly Review

**Steps**:

1. **System generates quarterly report**
- Runs on 15th of first month of quarter
- Analyzes all projects from previous quarter

2. **Pattern mining**
- Discovers: Vue + FastAPI = 92% success rate
- Identifies bottlenecks: Security engineers at 400% capacity

3. **Consolidation analysis**
- Recommends: Sunset 3 of 5 frontend frameworks
- ROI: $150K annual savings, 16-month payback

4. **Executive review meeting**
- Leadership reviews recommendations
- Approves action items

5. **Implementation tracking**
- Action items added to governance system
- Progress monitored quarterly

---

## Best Practices

### For API Users

1. **Always validate tags** before submission
2. **Handle rate limits** gracefully with exponential backoff
3. **Cache ontology** locally to reduce API calls
4. **Use pagination** for large result sets
5. **Implement retry logic** for transient failures

### For Project Managers

1. **Submit early** - Allow time for assessment and resource allocation
2. **Be realistic** with timeline and budget estimates
3. **Tag accurately** - Better matching depends on accurate tags
4. **Update regularly** - Keep project status and tags current
5. **Learn from similar projects** - Review historical outcomes

### For Developers

1. **Use SDK libraries** when available
2. **Implement proper error handling**
3. **Log API interactions** for debugging
4. **Respect rate limits**
5. **Keep tokens secure** - Never commit to version control

---

## Related Documentation

- [API Reference](API-Reference) - Complete API documentation
- [Tagging System Overview](Tagging-System-Overview) - Understanding tags
- [Implementation Guide](Implementation-Guide) - Technical setup

---

*Last Updated: 2026-07-01*
