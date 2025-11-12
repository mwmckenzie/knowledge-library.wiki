[Home](https://github.com/mwmckenzie/knowledge-library/wiki/Modernization-Project-Management-Tagging-System)

# Tagging System Overview

## 🎯 Purpose

The hierarchical tagging system provides a **semantic, namespace-based taxonomy** for classifying and relating all entities across project portfolios, enabling:

- **Intelligent resource matching** - Find qualified personnel automatically
- **Dependency validation** - Ensure projects have required components
- **Pattern recognition** - Learn from historical project combinations
- **Strategic analysis** - Identify consolidation and optimization opportunities
- **Consistent governance** - Apply rules uniformly across initiatives

---

## 🧩 Core Concepts

### 1. Hierarchical Namespace Structure

Tags follow a **dot-notation hierarchy** similar to namespaces in programming:

```
Root.Category.Subcategory.Specific
```

**Examples**:
- `Personnel.Developer.FrontEnd.Vue`
- `Frameworks.BackEnd.FastAPI`
- `Environment.Deployment.Cloud.AWS`

### 2. Semantic Inheritance

Each level inherits meaning from its parent:

```
Personnel.Developer.FrontEnd.Vue
  ↓ inherits from
Personnel.Developer.FrontEnd
  ↓ inherits from
Personnel.Developer
  ↓ inherits from
Personnel
```

A query for `Personnel.Developer` automatically includes all specializations (`FrontEnd`, `BackEnd`, etc.).

### 3. Multi-Dimensional Tagging

Entities can have multiple tags from different roots:

**Project Example**:
```yaml
tags:
  - Project.Modernization.Legacy.WebApp
  - Frameworks.FrontEnd.Vue
  - Frameworks.BackEnd.FastAPI
  - Environment.Deployment.Cloud.AWS
  - Process.Methodology.Agile.Scrum
```

**Person Example**:
```yaml
tags:
  - Personnel.Developer.FullStack
  - Frameworks.FrontEnd.Vue
  - Frameworks.FrontEnd.React
  - Frameworks.BackEnd.Django
  - Tooling.CI_CD.GitLabCI
  - Environment.Security.STIG.RHEL8
```

### 4. Disambiguation

Tags eliminate ambiguity. "Vue" alone could mean:
- A framework? → `Frameworks.FrontEnd.Vue`
- A skill? → `Personnel.Developer.FrontEnd.Vue`
- An environment? → `Environment.Development.Local.Vue`

---

## 🏗️ The 9 Canonical Roots

### 1. **Personnel**
Roles, skills, and competencies of people.

**Purpose**: Match people to project requirements  
**Examples**:
- `Personnel.Developer.BackEnd.Python`
- `Personnel.Security.ISSO`
- `Personnel.Leadership.ProductOwner`

### 2. **Frameworks**
Technologies, libraries, and frameworks used in development.

**Purpose**: Track tech stack dependencies  
**Examples**:
- `Frameworks.FrontEnd.React`
- `Frameworks.BackEnd.NestJS`
- `Frameworks.Database.PostgreSQL`

### 3. **Environment**
Development, deployment, and security contexts.

**Purpose**: Define where and how code runs  
**Examples**:
- `Environment.Development.Local.Docker`
- `Environment.Deployment.Cloud.AWS`
- `Environment.Security.STIG.RHEL8`

### 4. **Project**
Types and categories of initiatives.

**Purpose**: Classify and group projects  
**Examples**:
- `Project.Modernization.Legacy.Migration`
- `Project.NewDevelopment.Dashboard`
- `Project.Sustainment.Bug.CriticalFix`

### 5. **Process**
Methodologies and workflows.

**Purpose**: Track how work is done  
**Examples**:
- `Process.Methodology.Agile.Scrum`
- `Process.Compliance.ATO.NIST_800-53`
- `Process.Quality.CodeReview.PullRequest`

### 6. **Tooling**
Development and operations tools.

**Purpose**: Identify tool dependencies and standardization  
**Examples**:
- `Tooling.CI_CD.GitLabCI`
- `Tooling.Monitoring.Prometheus`
- `Tooling.IDE.VSCode`

### 7. **Knowledge**
Documentation and institutional learning.

**Purpose**: Make knowledge discoverable  
**Examples**:
- `Knowledge.Documentation.Architecture.SystemDesign`
- `Knowledge.LessonsLearned.Migration.Database`
- `Knowledge.Training.Security.STIG`

### 8. **DataModel**
Data structures and standards.

**Purpose**: Track data architecture and compatibility  
**Examples**:
- `DataModel.Schema.FHIR`
- `DataModel.Format.JSON.API`
- `DataModel.Standard.ISO8601`

### 9. **System**
Applications and infrastructure.

**Purpose**: Map dependencies and integrations  
**Examples**:
- `System.Application.ERP.SAP`
- `System.Infrastructure.Kubernetes.Cluster`
- `System.Service.Authentication.Keycloak`

---

## 🎨 Tagging Strategies

### Strategy 1: Tag at Appropriate Granularity

**Too Broad** (not useful):
```yaml
tags:
  - Personnel.Developer
  - Frameworks.FrontEnd
```

**Too Specific** (unmaintainable):
```yaml
tags:
  - Personnel.Developer.FrontEnd.Vue.Vue3.CompositionAPI.TypeScript.ExpertLevel
```

**Just Right**:
```yaml
tags:
  - Personnel.Developer.FrontEnd.Vue
  - Frameworks.FrontEnd.Vue3
  - Frameworks.Language.TypeScript
```

### Strategy 2: Use Multiple Tags

Don't try to cram everything into one tag. Use multiple tags to describe different dimensions:

```yaml
# Project requiring multiple specializations
requirements:
  - Personnel.Developer.FrontEnd.React
  - Personnel.Developer.BackEnd.Python
  - Personnel.Security.ISSO
  - Personnel.Data.DatabaseAdmin.PostgreSQL
```

### Strategy 3: Balance Inheritance and Specificity

Query broadly, tag specifically:

**Tag projects with specifics**:
```yaml
project_tags:
  - Frameworks.FrontEnd.Vue3
  - Frameworks.BackEnd.FastAPI
```

**Query for related projects**:
```
Find all projects using: Frameworks.FrontEnd
  → Returns: Vue, Vue3, React, Angular, etc.
```

---

## 🔍 Querying & Filtering

### Hierarchical Queries

```python
# Find all frontend developers
query = "Personnel.Developer.FrontEnd"
# Returns: Vue, React, Angular specialists, etc.

# Find all cloud deployments
query = "Environment.Deployment.Cloud"
# Returns: AWS, Azure, GCP, etc.
```

### Multi-Tag Queries

```python
# Find projects using Vue AND FastAPI
tags = [
    "Frameworks.FrontEnd.Vue",
    "Frameworks.BackEnd.FastAPI"
]
# Returns: Only projects with both tags
```

### Exclusion Queries

```python
# Find frontend developers NOT specialized in Angular
include = ["Personnel.Developer.FrontEnd"]
exclude = ["Personnel.Developer.FrontEnd.Angular"]
```

---

## 🔗 Cross-Root Relationships

Tags from different roots can form meaningful relationships:

### Example: Tech Stack Pattern

```yaml
pattern_name: "Modern Python Web Stack"
tags:
  - Frameworks.FrontEnd.Vue3
  - Frameworks.BackEnd.FastAPI
  - Frameworks.Database.PostgreSQL
  - Environment.Deployment.Cloud.AWS
  - Tooling.CI_CD.GitHubActions

historical_success_rate: 0.92
avg_completion_time_days: 180
```

### Example: Resource Requirements

```yaml
project: "Supply Chain Dashboard"
required_personnel:
  - Personnel.Developer.FrontEnd.Vue
  - Personnel.Developer.BackEnd.FastAPI
  - Personnel.Security.ISSO
  
required_frameworks:
  - Frameworks.FrontEnd.Vue3
  - Frameworks.BackEnd.FastAPI
  - Frameworks.Database.PostgreSQL
```

---

## 📊 Benefits

### 1. Intelligent Resource Matching

**Problem**: "We need a frontend developer for a Vue project."

**Solution**:
```python
project_requirements = ["Personnel.Developer.FrontEnd.Vue"]
available_people = find_people_with_tags(project_requirements)
# Automatically ranks by match quality and availability
```

### 2. Dependency Validation

**Problem**: "Can we start this project with our current capabilities?"

**Solution**:
```python
project_tags = [
    "Frameworks.FrontEnd.Svelte",
    "Frameworks.BackEnd.Rust"
]
org_capabilities = get_org_tag_inventory()
gaps = find_missing_tags(project_tags, org_capabilities)
# Identifies: "No personnel with Svelte or Rust experience"
```

### 3. Pattern Learning

**Problem**: "What tech combinations work well together?"

**Solution**:
```python
successful_projects = get_completed_projects(status="success")
patterns = mine_tag_patterns(successful_projects)
# Discovers: "Vue3 + FastAPI + PostgreSQL has 92% success rate"
```

### 4. Strategic Consolidation

**Problem**: "Are we using too many similar frameworks?"

**Solution**:
```python
frontend_frameworks = get_tags_matching("Frameworks.FrontEnd")
# Finds: Vue, React, Angular, Svelte, Ember
# Recommends: "Consolidate to Vue and React, migrate 3 smaller projects"
```

---

## 🛠️ Implementation Patterns

### Pattern 1: Tag Validation

```csharp
public class TagValidator
{
    private readonly Ontology _ontology;
    
    public ValidationResult ValidateTag(string tag)
    {
        if (!_ontology.Exists(tag))
            return ValidationResult.Invalid("Tag not in ontology");
        
        if (_ontology.IsDeprecated(tag))
        {
            var replacement = _ontology.GetReplacement(tag);
            return ValidationResult.Deprecated(
                $"Use {replacement} instead"
            );
        }
        
        return ValidationResult.Valid();
    }
}
```

### Pattern 2: Hierarchical Search

```python
def find_matching_entities(query_tag: str, entities: List[Entity]) -> List[Entity]:
    """
    Find entities with tags that match or inherit from query_tag
    """
    matches = []
    for entity in entities:
        for entity_tag in entity.tags:
            if is_hierarchical_match(entity_tag, query_tag):
                matches.append(entity)
                break
    return matches

def is_hierarchical_match(entity_tag: str, query_tag: str) -> bool:
    """
    Check if entity_tag is query_tag or inherits from it
    Example: 'Personnel.Developer.FrontEnd.Vue' matches 'Personnel.Developer'
    """
    return entity_tag.startswith(query_tag)
```

### Pattern 3: Auto-Tagging

```typescript
async function suggestTags(projectDescription: string): Promise<string[]> {
    // Use NLP to extract potential tags from description
    const keywords = extractKeywords(projectDescription);
    const suggestedTags: string[] = [];
    
    for (const keyword of keywords) {
        const matches = await searchOntology(keyword);
        suggestedTags.push(...matches);
    }
    
    return deduplicateAndRank(suggestedTags);
}
```

---

## 📚 Governance & Maintenance

### 1. Ontology Evolution

Tags must evolve as technology and practices change:

```yaml
changelog:
  - date: "2026-01-15"
    action: "added"
    tag: "Frameworks.FrontEnd.Svelte5"
    reason: "New major version with breaking changes"
    
  - date: "2026-02-01"
    action: "deprecated"
    tag: "Frameworks.FrontEnd.AngularJS"
    replacement: "Frameworks.FrontEnd.Angular"
    sunset_date: "2027-02-01"
```

### 2. Architecture Review Board (ARB)

Proposed changes reviewed by ARB:

**Adding Tags**:
1. **Propose** new tag with rationale
2. **Review** by ARB for consistency and necessity
3. **Approve** and add to ontology
4. **Document** in changelog
5. **Communicate** to all teams

### 3. Versioning

Ontology uses semantic versioning:

```
Version 2.1.3
  ↓
Major.Minor.Patch
```

- **Major**: Breaking changes (renamed roots, restructured hierarchy)
- **Minor**: New tags added
- **Patch**: Corrections, clarifications

### 4. Deprecation

When technology becomes obsolete:

```yaml
deprecation:
  tag: "Frameworks.FrontEnd.AngularJS"
  reason: "End of life January 2022"
  replacement: "Frameworks.FrontEnd.Angular"
  deprecation_date: "2026-01-01"
  sunset_date: "2027-01-01"  # Remove from ontology
  
  migration_path:
    - "Identify all projects using AngularJS"
    - "Create migration plan to Angular or Vue"
    - "Complete migrations by sunset date"
```

---

## 📚 Related Documentation

- [Ontology Definition](Ontology-Definition) - Complete tag hierarchy
- [Implementation Guide](Implementation-Guide) - Technical setup
- [API Reference](API-Reference) - Programmatic access
- [Examples & Templates](Examples-Templates) - Usage examples

---

*Last Updated: 2026-07-01 | Version: 2.0*