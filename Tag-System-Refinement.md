[Home](https://github.com/mwmckenzie/knowledge-library/wiki/Modernization-Project-Management-Tagging-System)

# Hierarchical Tagging System - Current Model

**Version**: 2.1  
**Last Updated**: 2024-11-12  
**Status**: Design Phase - In Active Refinement

---

## Core Architecture

### Overall Structure Pattern

```
[Lifecycle].[Phase].[RelationType].[OntologyTag]
```

**Components:**
- **Lifecycle**: Proposal → Blueprint → Implementation
- **Phase**: Development, Testing, Deployment, etc.
- **RelationType**: Resource, Input, Deliverable, Governance
- **OntologyTag**: The 6-root semantic ontology (this document's focus)

**Example:**
```
Implementation.Phase.Development.Resource.Personnel.Development.FrontEnd.Vue3
└────────────┘ └───┘ └─────────┘ └──────┘ └────────────────────────────────┘
  Lifecycle   Phase    Phase    Relation        Ontology Tag
                       Context    Type          (6 roots)
```

---

## The 6 Canonical Roots

### Fundamental Questions Answered

```
Personnel    → WHO we need to do the work
Frameworks   → HOW things will be done
Environment  → WHERE things will be done
Governance   → CONTROL over the work
Knowledge    → WHAT we know/learn/need to know
Data         → WHAT inputs/outputs flow through the work
```

### Root Characteristics

**Design Principles:**
- ✅ Activity-based classification (not job titles)
- ✅ Self-documenting through hierarchical paths
- ✅ No descriptions needed (if path requires explanation, it's poorly designed)
- ✅ Parallel structures where semantically appropriate
- ✅ Context-free (usable in any RelationType)

**Key Eliminated:**
- ❌ Project root (projects are containers, not classification dimensions)
- ❌ Tooling root (absorbed into Frameworks)
- ❌ System root (under evaluation - may become part of another root)

---

## Parallel Structure: Personnel ↔ Frameworks

### Core Principle

Personnel capabilities and Framework technologies maintain **identical hierarchical paths** for direct mapping:

```
Personnel.[Domain].[SubDomain].[Technology]
    ↔
Frameworks.[Domain].[SubDomain].[Technology]
```

### Examples

```
Personnel.Development.FrontEnd.Vue3
    ↔
Frameworks.Development.FrontEnd.Vue3

Personnel.Testing.E2E.Cypress
    ↔
Frameworks.Testing.E2E.Cypress

Personnel.Data.Processing.Pandas
    ↔
Frameworks.Data.Processing.Pandas

Personnel.Infrastructure.Orchestration.Kubernetes
    ↔
Frameworks.Infrastructure.Orchestration.Kubernetes
```

### Validation Rule

```typescript
// Automatic consistency checking
if (tag.startsWith('Personnel.')) {
  const frameworkTag = tag.replace('Personnel.', 'Frameworks.');
  if (!ontology.exists(frameworkTag)) {
    warn(`Personnel capability without matching framework`);
  }
}
```

---

## Tag Types: Static vs Dynamic

### Static Tags (Explicit Assignment)

**Definition:** Direct assertions that are manually assigned to entities

**Examples:**
```
Personnel.Development.FrontEnd.Vue3
Personnel.Development.BackEnd.FastAPI
Frameworks.Testing.Unit.Jest
Environment.Deployment.Cloud.AWS
```

**Storage:** Stored in database/files as actual tags

### Dynamic Tags (Computed/Derived)

**Definition:** Tags derived from rules evaluated against static tags

**Examples:**
```
Personnel.Development.FullStack
  ← Rule: Has both FrontEnd.* AND BackEnd.* tags

Personnel.Development.FrontEnd.Expert
  ← Rule: Has 3+ FrontEnd framework tags

Project.Risk.UnderStaffed
  ← Rule: Required personnel > Available personnel
```

**Storage:** Never stored, always computed at query time

**Rule Definition Pattern:**
```yaml
dynamic_tags:
  - tag: Personnel.Development.FullStack
    requires_all:
      - Personnel.Development.FrontEnd.*
      - Personnel.Development.BackEnd.*
    description: "Full-stack capability with both frontend and backend"
```

---

## Relationship Types (Lifecycle Context)

### How Ontology Tags Appear in Context

The 6 roots can appear in different relationship contexts within the project lifecycle:

### Resource (Things Needed/Used)
```
*.*.Resource.Personnel.*
*.*.Resource.Frameworks.*
*.*.Resource.Environment.*
*.*.Resource.Hardware.*
*.*.Resource.Knowledge.*       (existing docs/training needed)
*.*.Resource.Data.*            (existing data sources needed)
```

### Input (Things Flowing Into a Phase)
```
*.*.Input.Data.*
*.*.Input.Knowledge.*          (prior documentation)
*.*.Input.System.*             (existing systems to integrate)
```

### Deliverable (Things Produced/Output)
```
*.*.Deliverable.Knowledge.*
*.*.Deliverable.Data.*
*.*.Deliverable.System.*       (new application/service)
*.*.Deliverable.Environment.*  (infrastructure delivered)
```

### Governance (Control/Oversight)
```
*.Governance.Compliance.*
*.Governance.Review.*
*.Governance.Approval.*
```

---

## Ontology Structure (In Progress)

### 1. Personnel → WHO

**Focus:** What work is being done (not job titles)

**Structure Pattern:**
```
Personnel.[Domain].[SubDomain].[Technology]
```

**Example Domains:**
```
Personnel.Development.*
Personnel.Testing.*
Personnel.Data.*
Personnel.Infrastructure.*
Personnel.Security.*
Personnel.Design.*
Personnel.Documentation.*
```

**Example Full Paths:**
```
Personnel.Development.FrontEnd.Vue3
Personnel.Development.BackEnd.FastAPI
Personnel.Testing.Unit.Jest
Personnel.Data.Processing.Pandas
Personnel.Infrastructure.Orchestration.Kubernetes
```

**Special Cases:**
- Leadership/Management roles (under evaluation)
- Non-technical roles without framework parallels (ISSO, ProductOwner)

### 2. Frameworks → HOW

**Focus:** Technologies, libraries, and frameworks used

**Structure Pattern:** (Identical to Personnel)
```
Frameworks.[Domain].[SubDomain].[Technology]
```

**Example Domains:**
```
Frameworks.Development.*
Frameworks.Testing.*
Frameworks.Data.*
Frameworks.Infrastructure.*
Frameworks.Security.*
Frameworks.Design.*
Frameworks.Documentation.*
```

**Example Full Paths:**
```
Frameworks.Development.FrontEnd.Vue3
Frameworks.Development.BackEnd.FastAPI
Frameworks.Testing.Unit.Jest
Frameworks.Data.Processing.Pandas
Frameworks.Infrastructure.Orchestration.Kubernetes
```

### 3. Environment → WHERE

**Focus:** Deployment contexts, security classifications, infrastructure

**Structure Pattern:** (Under design)
```
Environment.[Context].[Specification].*
```

**Example Categories:**
```
Environment.Deployment.Cloud.AWS
Environment.Deployment.Cloud.Azure
Environment.Deployment.OnPremise
Environment.Security.Classification.CUI
Environment.Security.Classification.Secret
Environment.Security.STIG.RHEL8
Environment.Container.Docker
Environment.Container.Kubernetes
```

### 4. Governance → CONTROL

**Focus:** Methodologies, compliance, oversight, approvals

**Structure Pattern:** (Under design)
```
Governance.[Domain].[Type].*
```

**Example Categories:**
```
Governance.Methodology.Agile.Scrum
Governance.Methodology.Agile.Kanban
Governance.Compliance.ATO.NIST_800_53
Governance.Compliance.Security.STIG
Governance.Review.TechnicalLead
Governance.Approval.Executive
Governance.Budget.Under500K
```

### 5. Knowledge → WHAT We Know/Learn

**Focus:** Documentation, lessons learned, training, institutional knowledge

**Structure Pattern:** (Under design)
```
Knowledge.[Type].[Domain].*
```

**Example Categories:**
```
Knowledge.Documentation.Architecture.SystemDesign
Knowledge.Documentation.API.OpenAPI
Knowledge.LessonsLearned.Migration.Database
Knowledge.Training.Security.STIG
Knowledge.Policy.Coding.Standards
```

### 6. Data → WHAT Flows Through Work

**Focus:** Data inputs, outputs, schemas, standards, formats

**Structure Pattern:** (Under design)
```
Data.[Direction].[Type].*
Data.[Aspect].[Specification].*
```

**Example Categories:**
```
Data.Input.Legacy.CSV
Data.Output.API.REST
Data.Schema.Standard.ISO8601
Data.Schema.Standard.FHIR
Data.Format.JSON
Data.Format.XML
```

---

## Design Decisions & Rationale

### Why Activity-Based (Not Job Titles)?

**Problem with job titles:**
```
Personnel.Developer
Personnel.DataEngineer
Personnel.DataScientist
```
→ Ambiguous, overlapping, doesn't specify what they DO

**Solution with activities:**
```
Personnel.Development.FrontEnd.Vue3
Personnel.Data.Processing.Pandas
Personnel.Data.MachineLearning.TensorFlow
```
→ Clear, specific, maps directly to work being done

### Why No Descriptions?

**Core principle:** If a tag needs explanation, the tag is poorly designed.

**Example:**
```
❌ Bad:
Tag: Personnel.Dev.FE.V3
Description: "Frontend developer with Vue 3 expertise"

✅ Good:
Tag: Personnel.Development.FrontEnd.Vue3
Description: (none needed - path is self-documenting)
```

### Why Parallel Personnel/Frameworks Structure?

**Enables automatic validation:**
- If capability exists, corresponding framework should exist
- If framework exists, someone should have the capability
- Direct 1:1 mapping simplifies resource matching

**Enables simple queries:**
```typescript
// Find all people who can use Vue3
const capability = "Personnel.Development.FrontEnd.Vue3";
const framework = capability.replace("Personnel.", "Frameworks.");
// framework = "Frameworks.Development.FrontEnd.Vue3"
```

### Why Static vs Dynamic Tags?

**Efficiency:** Don't store derived information
**Flexibility:** Rules can evolve without data migration
**Clarity:** Separation between facts and inferences

---

## Implementation Status

### ✅ Completed
- [x] Root selection and fundamental questions mapping
- [x] Parallel structure design (Personnel ↔ Frameworks)
- [x] Static vs Dynamic tag concept
- [x] Activity-based classification principle
- [x] Description-free design principle

### 🔄 In Progress
- [ ] Complete structure definition for all 6 roots
- [ ] Parallel path validation for Personnel + Frameworks
- [ ] Dynamic tag rule system design

### 📋 To Do
- [ ] Build complete ontology YAML (100-200 tags)
- [ ] Validate with real-world scenarios
- [ ] Implement validation logic
- [ ] Define dynamic tag rules
- [ ] Test resource matching algorithms
- [ ] Build project/personnel registry
- [ ] Create query engine

---

## Open Questions

### Structure Questions
1. **Leadership representation:** How to handle TechnicalLeads, ProductOwners, etc.?
2. **Non-technical roles:** Where do ISSO, compliance officers fit if no framework parallel?
3. **System root:** Eliminated or integrated elsewhere?
4. **Hardware resources:** Part of Environment or separate?

### Design Questions
1. **Granularity:** How deep should hierarchies go? (currently 3-4 levels seems right)
2. **Versioning:** How to handle framework version specificity? (Vue2 vs Vue3)
3. **Specializations:** Should we have Personnel.Development.BackEnd.API.REST or keep flatter?
4. **Cross-domain tags:** How to handle people/frameworks spanning multiple domains?

### Implementation Questions
1. **Dynamic tag storage:** Separate file or embedded in ontology.yaml?
2. **Validation triggers:** When to check Personnel ↔ Frameworks consistency?
3. **Migration path:** How to evolve ontology without breaking existing tags?
4. **Query performance:** In-memory vs database for tag validation?

---

## Next Steps

### Immediate Priorities
1. **Build out Personnel + Frameworks together** (maintain parallel structure)
2. **Define 2-3 levels deep** for both roots with real examples
3. **Test parallel structure** with 20-30 real scenarios
4. **Validate activity-based approach** works for government context

### Subsequent Phases
1. Define remaining 4 roots (Environment, Governance, Knowledge, Data)
2. Create complete ontology.yaml with 100-200 tags
3. Implement validation logic
4. Build dynamic tag rule system
5. Test with project/personnel registry

---

## Examples in Context

### Complete Project Tag Example

```
Project: "Fleet Workflow Modernization"

Proposal Phase - Development:
  - Proposal.Phase.Development.Resource.Personnel.Development.FrontEnd.Vue3
  - Proposal.Phase.Development.Resource.Frameworks.Development.FrontEnd.Vue3

Blueprint Phase - Development:
  - Blueprint.Phase.Development.Resource.Personnel.Development.FrontEnd.Vue3
  - Blueprint.Phase.Development.Resource.Personnel.Development.BackEnd.FastAPI
  - Blueprint.Phase.Development.Resource.Frameworks.Development.FrontEnd.Vue3
  - Blueprint.Phase.Development.Resource.Frameworks.Development.BackEnd.FastAPI
  - Blueprint.Phase.Development.Resource.Environment.Deployment.Cloud.AWS

Implementation Phase - Development:
  - Implementation.Phase.Development.Resource.Personnel.Development.FrontEnd.Vue3.AlexJohnson_DEV_445
  - Implementation.Phase.Development.Resource.Frameworks.Development.FrontEnd.Vue3
  - Implementation.Governance.Review.Approved_SarahChen_TechLead_001_20261110
```

### Dynamic Tag Example

```
Static tags assigned to Alex Johnson:
  - Personnel.Development.FrontEnd.Vue3
  - Personnel.Development.FrontEnd.React
  - Personnel.Development.BackEnd.Node

Dynamic tags computed:
  - Personnel.Development.FullStack (has both FrontEnd + BackEnd)
  - Personnel.Development.FrontEnd.Expert (has 2+ FrontEnd frameworks)
```

---

## Validation Rules

### Ontology Consistency Rules

```typescript
// Format validation
✓ Must match: ^[A-Z][a-zA-Z0-9]*(\.[A-Z][a-zA-Z0-9]*)*$
✓ Must start with one of 6 valid roots
✓ Parent tag must exist (no orphans)

// Parallel structure validation
✓ Personnel.* should have matching Frameworks.*
✓ Frameworks.* should have matching Personnel.*

// Hierarchy validation
✓ Cannot delete tag with children
✓ Cannot create tag without parent existing
✓ Root must be one of: Personnel, Frameworks, Environment, 
    Governance, Knowledge, Data
```

### Dynamic Tag Rules

```typescript
// FullStack rule
if (hasTag("Personnel.Development.FrontEnd.*") && 
    hasTag("Personnel.Development.BackEnd.*")) {
  addDynamicTag("Personnel.Development.FullStack");
}

// Expert rule
if (countTags("Personnel.Development.FrontEnd.*") >= 3) {
  addDynamicTag("Personnel.Development.FrontEnd.Expert");
}
```

---

## References

- **Prototype Location:** `/ontology-prototype`
- **Ontology File:** `/ontology-prototype/ontology/ontology.yaml`
- **Dynamic Rules:** `/ontology-prototype/ontology/dynamic-tags.yaml` (planned)
- **Implementation Docs:** See project documentation wiki

---

*This is a living document. Updates reflect ongoing design refinements and learning.*