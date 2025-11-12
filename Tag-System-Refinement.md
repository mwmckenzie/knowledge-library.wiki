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