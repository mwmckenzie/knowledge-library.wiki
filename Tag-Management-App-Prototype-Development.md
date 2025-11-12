[Home](https://github.com/mwmckenzie/knowledge-library/wiki/Modernization-Project-Management-Tagging-System)

# Ontology Prototype

Hierarchical tagging ontology system for government project governance.

## Overview

This prototype implements a 6-root semantic ontology system designed for classifying and managing government modernization projects. The system uses activity-based classification with parallel structures to enable intelligent resource matching and project governance.

## Pages

I'll create artifacts for all the key files we've developed. Let me organize them by category:Perfect! I've created all the updated artifacts. Here's what's been generated:

### 📄 Documentation Pages

1. **[[Ontology Prototype README.md]]** - Complete user guide with 6-root structure, updated commands, and examples

2. **[[Ontology Prototype SETUP.md]]** - Step-by-step installation instructions for recreating the prototype on any system

3. **[[Ontology Prototype Current-Tag-Model.md]]** - Comprehensive design document we created earlier (already in artifacts)

### 🔧 Configuration Pages

4. **[[Ontology Prototype package.json]]** - Updated with correct Commander version (14.0.2) and all dependencies

5. **[[Ontology Prototype tsconfig.json]]** - Fixed with NodeNext module settings to support import.meta

### 📊 Ontology Pages

6. **[[Ontology Prototype ontology.yaml]]** - Complete 6-root ontology with ~280 tags, parallel Personnel/Frameworks structure, detailed comments

7. **[[Ontology Prototype dynamic-tags.yaml]]** - Template for dynamic tag rules (FullStack, Expert, risk indicators, etc.)

8. **[[Ontology Prototype changelog.yaml]]** - Complete version history from 1.0 (9 roots) to 2.0 (6 roots)

9. **[[Ontology Prototype deprecated.yaml]]** - Template for tracking deprecated tags (currently empty but ready for future use)

### 🚀 Scripts

10. **[[Ontology Prototype init.sh]]** - Automated setup script with color output and error handling

### Key Features in These Pages

✅ **6-root structure** throughout (Personnel, Frameworks, Environment, Governance, Knowledge, Data)  
✅ **Parallel structure** maintained between Personnel and Frameworks  
✅ **Activity-based classification** (not job titles)  
✅ **~280 tags** across all domains  
✅ **Self-documenting** with extensive comments  
✅ **Ready to use** - all files are production-ready


## The 6 Canonical Roots

```
Personnel    → WHO we need to do the work
Frameworks   → HOW things will be done
Environment  → WHERE things will be done
Governance   → CONTROL over the work
Knowledge    → WHAT we know/learn/need to know
Data         → WHAT inputs/outputs flow through the work
```

## Key Features

- **Activity-Based Classification**: Tags describe what is being done, not job titles
- **Parallel Structures**: Personnel capabilities map 1:1 with Framework technologies
- **Self-Documenting**: Hierarchical paths require no separate descriptions
- **Static & Dynamic Tags**: Support both explicit assignments and computed derivations
- **Context-Free Design**: Ontology tags work in any project lifecycle phase

## Quick Start

### Prerequisites

- Node.js 18+ LTS
- npm 9+

### Installation

```bash
# Clone repository
git clone <repository-url>
cd ontology-prototype

# Install dependencies
npm install

# Build the project
npm run build
```

### Usage

```bash
# Run CLI in development mode (no build needed)
npm run cli -- validate Personnel.Development.FrontEnd.Vue3

# Or after building, use the compiled version
node dist/cli.js validate Personnel.Development.FrontEnd.Vue3

# Or install globally
npm install -g .
ontology validate Personnel.Development.FrontEnd.Vue3
```

## Commands

### Validate a tag
```bash
npm run cli -- validate <tag>

# Examples
npm run cli -- validate Personnel.Development.FrontEnd.Vue3
npm run cli -- validate Frameworks.Testing.Unit.Jest
```

### Get tag information
```bash
npm run cli -- info <tag>

# Example
npm run cli -- info Personnel.Development.FrontEnd
```

### List all tags
```bash
npm run cli -- list
npm run cli -- list --root Personnel
npm run cli -- list --level 2
```

### Search tags
```bash
npm run cli -- search Vue
npm run cli -- search Testing
```

### Check ontology consistency
```bash
npm run cli -- check
```

## Development

### Run tests
```bash
npm test              # Watch mode
npm run test:once     # Run once
npm run test:ui       # Visual UI
```

### Build
```bash
npm run build         # Compile TypeScript
npm run clean         # Remove dist/
```

### Development workflow
```bash
# Use tsx for fast iteration (no build needed)
npm run cli -- <command>

# Build for production
npm run build
```

## Project Structure

```
ontology-prototype/
├── src/                    # TypeScript source
│   ├── ontology.ts        # Core Ontology class
│   ├── types.ts           # Type definitions
│   └── cli.ts             # CLI interface
├── ontology/              # YAML ontology files
│   ├── ontology.yaml      # Tag definitions (source of truth)
│   ├── deprecated.yaml    # Deprecated tags with replacements
│   └── changelog.yaml     # Version history
├── test/                  # Test files
│   └── ontology.test.ts   # Unit tests
└── dist/                  # Compiled output (gitignored)
```

## Ontology Format

### Static Tags (ontology.yaml)
```yaml
version: "1.0.0"
last_updated: "2024-11-12"

tags:
  # Roots
  - Personnel
  - Frameworks
  - Environment
  - Governance
  - Knowledge
  - Data
  
  # Personnel branch
  - Personnel.Development
  - Personnel.Development.FrontEnd
  - Personnel.Development.FrontEnd.Vue3
  
  # Frameworks branch (parallel to Personnel)
  - Frameworks.Development
  - Frameworks.Development.FrontEnd
  - Frameworks.Development.FrontEnd.Vue3
```

### Dynamic Tags (planned)
Dynamic tags are computed from rules, not stored:
```yaml
dynamic_tags:
  - tag: Personnel.Development.FullStack
    requires_all:
      - Personnel.Development.FrontEnd.*
      - Personnel.Development.BackEnd.*
```

## Design Principles

### 1. Activity-Based, Not Job Titles
❌ Don't: `Personnel.Developer`, `Personnel.DataEngineer`  
✅ Do: `Personnel.Development.FrontEnd.Vue3`, `Personnel.Data.Processing.Pandas`

### 2. Self-Documenting Paths
❌ Don't: Add descriptions to explain poorly designed tags  
✅ Do: Design tag paths that are inherently clear

### 3. Parallel Structures
```
Personnel.Development.FrontEnd.Vue3
    ↔
Frameworks.Development.FrontEnd.Vue3
```

### 4. No Premature Specificity
❌ Don't: `Personnel.Development.FrontEnd.Vue.Vue3.CompositionAPI.TypeScript`  
✅ Do: `Personnel.Development.FrontEnd.Vue3`

## Example Usage

### Tagging a Project
```yaml
project:
  name: "Fleet Workflow Modernization"
  tags:
    # WHO
    - Personnel.Development.FrontEnd.Vue3
    - Personnel.Development.BackEnd.FastAPI
    
    # HOW
    - Frameworks.Development.FrontEnd.Vue3
    - Frameworks.Development.BackEnd.FastAPI
    
    # WHERE
    - Environment.Deployment.Cloud.AWS
    - Environment.Security.Classification.CUI
    
    # CONTROL
    - Governance.Methodology.Agile.Scrum
    - Governance.Compliance.ATO.Required
```

### Resource Matching
```typescript
// Find personnel with Vue3 capability
const matches = findPersonnel("Personnel.Development.FrontEnd.Vue3");

// Automatic framework validation
const framework = "Frameworks.Development.FrontEnd.Vue3";
if (!ontology.exists(framework)) {
  warn("Personnel capability exists without matching framework");
}
```

## Testing

The prototype includes comprehensive tests:

```bash
# Run all tests
npm test

# Run specific test
npm test -- ontology.test.ts

# Watch mode for development
npm test -- --watch
```

## Validation Rules

### Format Rules
- Tags must start with a capital letter
- Use dot notation for hierarchy
- Each component must start with a capital letter
- Pattern: `^[A-Z][a-zA-Z0-9]*(\.[A-Z][a-zA-Z0-9]*)*$`

### Hierarchy Rules
- Parent tags must exist (no orphans)
- Root must be one of 6 valid roots
- Cannot delete tags with children

### Consistency Rules
- Personnel tags should have matching Framework tags
- Framework tags should have matching Personnel tags

## Roadmap

### Phase 1: Foundation (Current)
- [x] 6-root structure design
- [x] File-based ontology system
- [x] CLI tool for validation
- [x] Basic test suite
- [ ] Complete ontology (100-200 tags)

### Phase 2: Enhancement
- [ ] Dynamic tag rule system
- [ ] Project/Personnel registry
- [ ] Resource matching algorithms
- [ ] Web-based ontology browser

### Phase 3: Integration
- [ ] Database backend option
- [ ] API endpoints
- [ ] Dashboard integration
- [ ] Governance workflow automation

## Documentation

- [Tagging System Overview](../docs/Tagging-System-Overview.md) - Core concepts
- [Current Model Summary](../docs/Current-Tag-Model.md) - Latest design decisions
- [Implementation Guide](../docs/Implementation-Guide.md) - Technical details

