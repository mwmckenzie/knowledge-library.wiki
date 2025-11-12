# Change Log

```yaml
# Ontology Changelog

Track all changes to the ontology structure, tag additions, deprecations, and design decisions.

## Version 2.0.0 - 2024-11-12

### Major Changes
- **BREAKING**: Restructured from 9 roots to 6 canonical roots
- **REMOVED**: Project root (projects are containers, not a classification dimension)
- **REMOVED**: Tooling root (absorbed into Frameworks)
- **REMOVED**: System root (under evaluation for future inclusion)
- **ADDED**: Data root for input/output classification
- **CHANGED**: Personnel and Frameworks now have parallel structure
- **CHANGED**: Activity-based classification (not job titles)

### Design Decisions
- Tags are self-documenting; no separate descriptions needed
- Parallel structure: Personnel.[path] ↔ Frameworks.[path]
- Static tags (stored) vs Dynamic tags (computed from rules)
- Context-free ontology usable in any lifecycle phase

### The 6 Roots
1. **Personnel** - WHO we need to do the work
2. **Frameworks** - HOW things will be done
3. **Environment** - WHERE things will be done
4. **Governance** - CONTROL over the work
5. **Knowledge** - WHAT we know/learn/need to know
6. **Data** - WHAT inputs/outputs flow through the work

### Tags Added (Major Categories)
- Personnel.Development.* (46 tags)
- Personnel.Testing.* (13 tags)
- Personnel.Data.* (9 tags)
- Personnel.Infrastructure.* (9 tags)
- Personnel.Security.* (8 tags)
- Personnel.Design.* (6 tags)
- Personnel.Documentation.* (6 tags)

- Frameworks.Development.* (46 tags - parallel to Personnel)
- Frameworks.Testing.* (13 tags - parallel to Personnel)
- Frameworks.Data.* (9 tags - parallel to Personnel)
- Frameworks.Infrastructure.* (9 tags - parallel to Personnel)
- Frameworks.Security.* (4 tags - parallel to Personnel)
- Frameworks.Design.* (6 tags - parallel to Personnel)
- Frameworks.Documentation.* (6 tags - parallel to Personnel)

- Environment.Deployment.* (6 tags)
- Environment.Security.* (13 tags)
- Environment.Container.* (4 tags)

- Governance.Methodology.* (5 tags)
- Governance.Compliance.* (7 tags)
- Governance.Review.* (3 tags)
- Governance.Approval.* (3 tags)
- Governance.Budget.* (3 tags)

- Knowledge.Documentation.* (13 tags)
- Knowledge.LessonsLearned.* (5 tags)
- Knowledge.Training.* (5 tags)
- Knowledge.Policy.* (4 tags)

- Data.Input.* (9 tags)
- Data.Output.* (7 tags)
- Data.Schema.* (8 tags)
- Data.Format.* (5 tags)

### Total Tags
- **Total**: ~280 tags
- **Roots**: 6
- **Average Depth**: 3-4 levels

### Migration Notes
- Old Project.* tags should be removed from entities
- Old Tooling.* tags should be mapped to Frameworks.Infrastructure.*
- System.* tags need case-by-case evaluation

---

## Version 1.0.0 - 2024-11-08

### Initial Release
- Established 9-root structure
- Created initial tag hierarchy
- Defined validation rules

### The Original 9 Roots
1. Personnel
2. Frameworks
3. Environment
4. Project
5. Process
6. Tooling
7. Knowledge
8. DataModel
9. System

### Design Decisions
- Dot-notation hierarchy
- Self-documenting tag paths
- Hierarchical inheritance
- Multi-dimensional tagging

### Initial Tag Count
- **Total**: ~150 tags
- **Roots**: 9
- **Average Depth**: 2-3 levels

---

## Future Versions

### Planned for 2.1.0
- [ ] Complete all 6 roots to 3-4 levels deep
- [ ] Implement dynamic tag rule system
- [ ] Add versioning for frameworks (Vue2 vs Vue3 handled consistently)
- [ ] Define leadership/management tag structure

### Planned for 2.2.0
- [ ] Add Hardware resource classification
- [ ] Expand Data root with more schema types
- [ ] Add certification/credential tags for Personnel
- [ ] Implement tag deprecation workflow

### Under Consideration
- System root reintroduction (for existing applications)
- Experience level qualifiers (Junior, Senior, Expert)
- Certification tracking (CISSP, AWS Certified, etc.)
- Geographic/organizational tags
- Temporal tags (effective dates, expiration)

---

## Deprecation Policy

### Process
1. **Announce**: Add to deprecated.yaml with reason
2. **Grace Period**: 6-12 months before sunset
3. **Migration Support**: Provide replacement path
4. **Sunset**: Remove from active ontology
5. **Archive**: Keep in historical records

### Currently Deprecated
None (new major version, clean slate)

### Sunset Schedule
None scheduled

---

## Breaking Changes Policy

### Major Version (X.0.0)
- Root structure changes
- Hierarchy restructuring
- Renaming of core concepts
- Migration required

### Minor Version (0.X.0)
- New tags added
- New branches in hierarchy
- Backward compatible
- No migration needed

### Patch Version (0.0.X)
- Corrections and clarifications
- Documentation updates
- No structural changes
- No migration needed

---

## Change Request Process

### Proposing Changes
1. Identify need (gap, redundancy, inconsistency)
2. Draft proposed tag structure
3. Validate against existing tags
4. Check for conflicts
5. Submit for review

### Review Criteria
- Consistency with existing structure
- Necessity (is this needed?)
- Clarity (is it self-documenting?)
- Parallel structure maintained (Personnel ↔ Frameworks)
- No ambiguity or overlap

### Approval Process
1. Technical review
2. Stakeholder review
3. Approval decision
4. Documentation update
5. Implementation
6. Communication

---

## Statistics

### Version 2.0.0 Metrics
- Tags added: ~130
- Tags removed: ~20 (old Project, Tooling roots)
- Tags restructured: ~100
- Parallel Personnel/Frameworks pairs: ~90
- Validation rules: 5
- Dynamic tag rules: 15 (planned)

### Growth Projection
- Target for v2.1: 350 tags
- Target for v3.0: 500+ tags
- Expected stability: v3.0+ (mature structure)

---

## References

- Design Document: `/docs/Current-Tag-Model.md`
- Validation Rules: `/src/ontology.ts`
- Dynamic Tag Rules: `/ontology/dynamic-tags.yaml`
- Migration Guide: `/docs/Migration-Guide.md` (when needed)

---

*Changelog maintained by: Government Modernization Team*  
*Last Updated: 2024-11-12*
```