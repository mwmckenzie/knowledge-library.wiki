# Implementation Guide

Technical guide for implementing the hierarchical tagging and governance system.

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                 Vue 3 Frontend (Port 5173)                   │
│  • Vite + TypeScript + Pinia                                 │
│  • Dashboard components • Forms • Visualizations             │
└────────────────────────┬────────────────────────────────────┘
                         │ REST API (HTTPS)
┌────────────────────────┴────────────────────────────────────┐
│            C# .NET 8 API (Port 5000/5001)                    │
│  • ASP.NET Core Web API                                      │
│  • Governance Engine • Resource Matcher • Analytics          │
└────────────────────────┬────────────────────────────────────┘
                         │ Entity Framework Core
┌────────────────────────┴────────────────────────────────────┐
│                PostgreSQL 15+ (Port 5432)                    │
│  • Projects • Personnel • Tags • Rules • History             │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│              Python Analytics (Batch/Scheduled)              │
│  • Pattern mining • ML predictions • Reports                 │
└──────────────────────────────────────────────────────────────┘
```

---

## 📋 Prerequisites

### Required Software

| Component | Version | Purpose |
|-----------|---------|---------|
| .NET SDK | 8.0+ | Backend API |
| Node.js | 18+ LTS | Frontend build |
| PostgreSQL | 15+ | Database |
| Python | 3.11+ | Analytics |
| Git | 2.40+ | Version control |

### Development Tools

- **IDE**: Visual Studio 2022, VS Code, or Rider
- **Database Tool**: pgAdmin, DBeaver, or DataGrip
- **API Testing**: Postman or Insomnia
- **Container Runtime** (optional): Docker Desktop

---

## 🚀 Quick Start

### 1. Clone Repository

```bash
git clone https://git.eucom.mil/pmo/governance-system.git
cd governance-system
```

### 2. Database Setup

```bash
# Start PostgreSQL (if using Docker)
docker run --name governance-db \
  -e POSTGRES_PASSWORD=yourpassword \
  -e POSTGRES_DB=governance \
  -p 5432:5432 \
  -d postgres:15

# Or configure existing PostgreSQL instance
# Edit: backend/appsettings.Development.json
```

### 3. Backend Setup

```bash
cd backend
dotnet restore
dotnet ef database update
dotnet run
```

API will be available at: `https://localhost:5001`

### 4. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend will be available at: `http://localhost:5173`

### 5. Python Analytics Setup

```bash
cd analytics
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

---

## 🗄️ Database Schema

### Core Tables

```sql
-- Projects table
CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(200) NOT NULL,
    description TEXT,
    sponsor_office VARCHAR(100),
    status VARCHAR(50) NOT NULL,
    fiscal_year INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Project tags (many-to-many)
CREATE TABLE project_tags (
    project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
    tag VARCHAR(200) NOT NULL,
    PRIMARY KEY (project_id, tag)
);

CREATE INDEX idx_project_tags_tag ON project_tags(tag);

-- Personnel table
CREATE TABLE personnel (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    office VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Personnel capabilities (tags)
CREATE TABLE personnel_capabilities (
    personnel_id UUID REFERENCES personnel(id) ON DELETE CASCADE,
    tag VARCHAR(200) NOT NULL,
    proficiency_level VARCHAR(20),
    PRIMARY KEY (personnel_id, tag)
);

CREATE INDEX idx_personnel_capabilities_tag ON personnel_capabilities(tag);

-- Resource allocations
CREATE TABLE resource_allocations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
    personnel_id UUID REFERENCES personnel(id) ON DELETE CASCADE,
    allocation_percent DECIMAL(5,2) NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Ontology (tag definitions)
CREATE TABLE ontology (
    tag VARCHAR(200) PRIMARY KEY,
    description TEXT,
    parent_tag VARCHAR(200),
    is_deprecated BOOLEAN DEFAULT FALSE,
    replacement_tag VARCHAR(200),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_ontology_parent ON ontology(parent_tag);

-- Governance rules
CREATE TABLE governance_rules (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    rule_type VARCHAR(50) NOT NULL,
    conditions JSONB NOT NULL,
    actions JSONB NOT NULL,
    priority INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Workflow history
CREATE TABLE workflow_history (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(id),
    workflow_type VARCHAR(50) NOT NULL,
    status VARCHAR(50) NOT NULL,
    data JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_workflow_history_project ON workflow_history(project_id);
CREATE INDEX idx_workflow_history_type ON workflow_history(workflow_type);
```

---

## 💻 Backend Implementation

### C# API Structure

```
backend/
├── Controllers/
│   ├── ProjectsController.cs
│   ├── PersonnelController.cs
│   ├── GovernanceController.cs
│   └── AnalyticsController.cs
├── Services/
│   ├── TagService.cs
│   ├── ResourceMatchingService.cs
│   ├── GovernanceEngine.cs
│   └── AnalyticsService.cs
├── Models/
│   ├── Project.cs
│   ├── Personnel.cs
│   ├── ResourceAllocation.cs
│   └── GovernanceRule.cs
├── Data/
│   ├── ApplicationDbContext.cs
│   └── Migrations/
└── Program.cs
```

### Example: Tag Service

```csharp
public class TagService
{
    private readonly ApplicationDbContext _context;
    private readonly IMemoryCache _cache;
    
    public async Task<bool> ValidateTag(string tag)
    {
        var ontology = await GetOntology();
        return ontology.ContainsKey(tag);
    }
    
    public async Task<List<string>> GetChildTags(string parentTag)
    {
        var ontology = await GetOntology();
        return ontology
            .Where(kv => kv.Value.ParentTag == parentTag)
            .Select(kv => kv.Key)
            .ToList();
    }
    
    public async Task<List<string>> GetAllAncestors(string tag)
    {
        var ancestors = new List<string>();
        var current = tag;
        
        while (current.Contains('.'))
        {
            var lastDot = current.LastIndexOf('.');
            current = current.Substring(0, lastDot);
            ancestors.Add(current);
        }
        
        return ancestors;
    }
    
    public bool IsHierarchicalMatch(string entityTag, string queryTag)
    {
        // Example: "Personnel.Developer.FrontEnd.Vue" matches "Personnel.Developer"
        return entityTag.StartsWith(queryTag);
    }
}
```

### Example: Resource Matching Service

```csharp
public class ResourceMatchingService
{
    private readonly ApplicationDbContext _context;
    private readonly TagService _tagService;
    
    public async Task<List<ResourceMatchResult>> FindMatchingPersonnel(
        List<string> requiredTags,
        DateTime startDate,
        DateTime endDate)
    {
        var allPersonnel = await _context.Personnel
            .Include(p => p.Capabilities)
            .Include(p => p.Allocations)
            .ToListAsync();
        
        var results = new List<ResourceMatchResult>();
        
        foreach (var person in allPersonnel)
        {
            var matchScore = CalculateMatchScore(
                person.Capabilities.Select(c => c.Tag).ToList(),
                requiredTags
            );
            
            if (matchScore > 0)
            {
                var availability = CalculateAvailability(
                    person.Allocations,
                    startDate,
                    endDate
                );
                
                results.Add(new ResourceMatchResult
                {
                    PersonnelId = person.Id,
                    Name = person.Name,
                    MatchScore = matchScore,
                    AvailabilityPercent = availability,
                    MatchingTags = GetMatchingTags(person.Capabilities, requiredTags)
                });
            }
        }
        
        return results
            .OrderByDescending(r => r.MatchScore * r.AvailabilityPercent)
            .ToList();
    }
    
    private double CalculateMatchScore(List<string> capabilities, List<string> requirements)
    {
        var matchCount = 0;
        var totalWeight = 0.0;
        
        foreach (var req in requirements)
        {
            var bestMatch = 0.0;
            
            foreach (var cap in capabilities)
            {
                if (cap == req)
                {
                    bestMatch = 1.0;  // Exact match
                    break;
                }
                else if (_tagService.IsHierarchicalMatch(cap, req))
                {
                    bestMatch = Math.Max(bestMatch, 0.7);  // Hierarchical match
                }
            }
            
            totalWeight += bestMatch;
        }
        
        return requirements.Count > 0 ? totalWeight / requirements.Count : 0;
    }
}
```

---

## 🎨 Frontend Implementation

### Vue 3 + TypeScript Structure

```
frontend/
├── src/
│   ├── components/
│   │   ├── Dashboard/
│   │   │   ├── PortfolioHealth.vue
│   │   │   ├── ResourceUtilization.vue
│   │   │   └── ComplianceStatus.vue
│   │   ├── Projects/
│   │   │   ├── ProjectForm.vue
│   │   │   ├── ProjectList.vue
│   │   │   └── ProjectDetail.vue
│   │   └── Common/
│   │       ├── TagInput.vue
│   │       └── TagAutocomplete.vue
│   ├── stores/
│   │   ├── projects.ts
│   │   ├── personnel.ts
│   │   └── tags.ts
│   ├── services/
│   │   ├── api.ts
│   │   └── tagService.ts
│   ├── types/
│   │   ├── Project.ts
│   │   └── Personnel.ts
│   └── router/
│       └── index.ts
└── package.json
```

### Example: Tag Autocomplete Component

```vue
<template>
  <div class="tag-autocomplete">
    <input
      v-model="searchQuery"
      @input="onInput"
      @keydown.down="navigateDown"
      @keydown.up="navigateUp"
      @keydown.enter="selectCurrent"
      placeholder="Type to search tags..."
      class="tag-input"
    />
    
    <div v-if="showSuggestions" class="suggestions">
      <div
        v-for="(tag, index) in filteredTags"
        :key="tag.value"
        :class="['suggestion-item', { active: index === selectedIndex }]"
        @click="selectTag(tag)"
      >
        <span class="tag-value">{{ tag.value }}</span>
        <span v-if="tag.description" class="tag-description">
          {{ tag.description }}
        </span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import { useTagStore } from '@/stores/tags';

interface Tag {
  value: string;
  label: string;
  description?: string;
  category: string;
}

const props = defineProps<{
  modelValue: string[];
  category?: string;
}>();

const emit = defineEmits<{
  (e: 'update:modelValue', value: string[]): void;
}>();

const tagStore = useTagStore();
const searchQuery = ref('');
const selectedIndex = ref(0);
const showSuggestions = ref(false);

const filteredTags = computed(() => {
  if (!searchQuery.value) return [];
  
  const query = searchQuery.value.toLowerCase();
  let tags = tagStore.allTags;
  
  if (props.category) {
    tags = tags.filter(t => t.category === props.category);
  }
  
  return tags
    .filter(t =>
      t.value.toLowerCase().includes(query) ||
      t.description?.toLowerCase().includes(query)
    )
    .slice(0, 10);
});

function onInput() {
  showSuggestions.value = true;
  selectedIndex.value = 0;
}

function selectTag(tag: Tag) {
  const newValue = [...props.modelValue, tag.value];
  emit('update:modelValue', newValue);
  searchQuery.value = '';
  showSuggestions.value = false;
}
</script>
```

---

## 🐍 Python Analytics

### Analytics Structure

```
analytics/
├── src/
│   ├── pattern_mining.py
│   ├── bottleneck_detection.py
│   ├── consolidation_analysis.py
│   └── predictive_modeling.py
├── notebooks/
│   └── exploratory_analysis.ipynb
├── scripts/
│   ├── run_quarterly_review.py
│   └── generate_reports.py
└── requirements.txt
```

### Example: Pattern Mining

```python
import pandas as pd
from itertools import combinations
from collections import defaultdict

class PatternMiner:
    def __init__(self, db_connection):
        self.conn = db_connection
        
    def find_successful_tag_patterns(self, min_support=0.3):
        """
        Find tag combinations that frequently appear in successful projects
        """
        # Load completed projects
        query = """
        SELECT p.id, p.status, array_agg(pt.tag) as tags
        FROM projects p
        JOIN project_tags pt ON p.id = pt.project_id
        WHERE p.status IN ('Completed', 'Deployed')
        GROUP BY p.id, p.status
        """
        
        df = pd.read_sql(query, self.conn)
        
        # Mine frequent itemsets
        patterns = defaultdict(lambda: {'count': 0, 'success_rate': 0})
        
        for _, row in df.iterrows():
            tags = row['tags']
            is_success = row['status'] == 'Completed'
            
            # Generate all tag combinations (up to 4 tags)
            for r in range(2, min(5, len(tags) + 1)):
                for combo in combinations(sorted(tags), r):
                    pattern_key = ' + '.join(combo)
                    patterns[pattern_key]['count'] += 1
                    if is_success:
                        patterns[pattern_key]['success_rate'] += 1
        
        # Calculate success rates and filter by support
        total_projects = len(df)
        min_count = total_projects * min_support
        
        result = []
        for pattern, stats in patterns.items():
            if stats['count'] >= min_count:
                success_rate = stats['success_rate'] / stats['count']
                result.append({
                    'pattern': pattern,
                    'count': stats['count'],
                    'success_rate': success_rate,
                    'support': stats['count'] / total_projects
                })
        
        return sorted(result, key=lambda x: x['success_rate'], reverse=True)

# Usage
miner = PatternMiner(db_connection)
patterns = miner.find_successful_tag_patterns()

for p in patterns[:10]:
    print(f"{p['pattern']}: {p['success_rate']:.1%} success rate")
```

---

## 🔧 Configuration

### Backend Configuration (appsettings.json)

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=governance;Username=postgres;Password=yourpassword"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "GovernanceSettings": {
    "AutoApprovalThreshold": 0.8,
    "ResourceUtilizationWarning": 0.85,
    "ResourceUtilizationCritical": 0.95,
    "QuarterlyReviewDay": 15
  },
  "Authentication": {
    "Authority": "https://auth.eucom.mil",
    "ClientId": "governance-system"
  }
}
```

### Frontend Configuration (.env)

```env
VITE_API_BASE_URL=https://localhost:5001/api
VITE_AUTH_DOMAIN=auth.eucom.mil
VITE_AUTH_CLIENT_ID=governance-system-spa
```

---

## 🧪 Testing

### Backend Tests

```bash
cd backend
dotnet test
```

### Frontend Tests

```bash
cd frontend
npm run test:unit
npm run test:e2e
```

---

## 📦 Deployment

### Docker Deployment

```yaml
# docker-compose.yml
version: '3.8'

services:
  database:
    image: postgres:15
    environment:
      POSTGRES_DB: governance
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
  
  backend:
    build: ./backend
    environment:
      ConnectionStrings__DefaultConnection: "Host=database;Database=governance;Username=postgres;Password=${DB_PASSWORD}"
    ports:
      - "5001:8080"
    depends_on:
      - database
  
  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - backend

volumes:
  postgres_data:
```

Deploy:
```bash
docker-compose up -d
```

---

## 📚 Related Documentation

- [Tagging System Overview](Tagging-System-Overview) - Core concepts
- [API Reference](API-Reference) - API endpoints
- [Examples & Templates](Examples-Templates) - Code examples

---

*Last Updated: 2026-07-01 | Version: 2.0*
