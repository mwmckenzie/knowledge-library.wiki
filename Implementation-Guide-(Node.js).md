# Implementation Guide (Node.js)

Technical guide for implementing the hierarchical tagging and governance system using Node.js.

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
│          Node.js Express API (Port 3000)                     │
│  • Express + TypeScript                                      │
│  • Governance Engine • Resource Matcher • Analytics          │
└────────────────────────┬────────────────────────────────────┘
                         │ Sequelize ORM
┌────────────────────────┴────────────────────────────────────┐
│                PostgreSQL 15+ (Port 5432)                    │
│  • Projects • Personnel • Tags • Rules • History             │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│            Node.js Analytics (Batch/Scheduled)               │
│  • Pattern mining • ML predictions • Reports                 │
└──────────────────────────────────────────────────────────────┘
```

---

## 📋 Prerequisites

### Required Software

| Component | Version | Purpose |
|-----------|---------|---------|
| Node.js | 20+ LTS | Backend & Analytics |
| npm/pnpm | 9+/8+ | Package management |
| PostgreSQL | 15+ | Database |
| Git | 2.40+ | Version control |

### Development Tools

- **IDE**: VS Code (recommended), WebStorm, or Cursor
- **Database Tool**: pgAdmin, DBeaver, or DataGrip
- **API Testing**: Postman, Insomnia, or Thunder Client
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
# Edit: backend/.env
```

### 3. Backend Setup

```bash
cd backend
npm install
npm run db:migrate
npm run dev
```

API will be available at: `http://localhost:3000`

### 4. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend will be available at: `http://localhost:5173`

### 5. Analytics Setup

```bash
cd analytics
npm install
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

### Node.js API Structure

```
backend/
├── src/
│   ├── controllers/
│   │   ├── projectsController.ts
│   │   ├── personnelController.ts
│   │   ├── governanceController.ts
│   │   └── analyticsController.ts
│   ├── services/
│   │   ├── tagService.ts
│   │   ├── resourceMatchingService.ts
│   │   ├── governanceEngine.ts
│   │   └── analyticsService.ts
│   ├── models/
│   │   ├── Project.ts
│   │   ├── Personnel.ts
│   │   ├── ResourceAllocation.ts
│   │   └── GovernanceRule.ts
│   ├── routes/
│   │   ├── projects.ts
│   │   ├── personnel.ts
│   │   └── governance.ts
│   ├── middleware/
│   │   ├── auth.ts
│   │   ├── errorHandler.ts
│   │   └── validation.ts
│   ├── database/
│   │   ├── config.ts
│   │   ├── migrations/
│   │   └── seeders/
│   └── app.ts
├── package.json
├── tsconfig.json
└── .env
```

### Example: Tag Service

```typescript
import { Sequelize } from 'sequelize';
import NodeCache from 'node-cache';
import { Ontology } from '../models';

export class TagService {
  private cache: NodeCache;
  
  constructor() {
    this.cache = new NodeCache({ stdTTL: 3600 }); // 1 hour cache
  }
  
  async validateTag(tag: string): Promise<boolean> {
    const ontology = await this.getOntology();
    return ontology.has(tag);
  }
  
  async getChildTags(parentTag: string): Promise<string[]> {
    const ontology = await this.getOntology();
    const children: string[] = [];
    
    for (const [tag, data] of ontology.entries()) {
      if (data.parentTag === parentTag) {
        children.push(tag);
      }
    }
    
    return children;
  }
  
  getAllAncestors(tag: string): string[] {
    const ancestors: string[] = [];
    let current = tag;
    
    while (current.includes('.')) {
      const lastDotIndex = current.lastIndexOf('.');
      current = current.substring(0, lastDotIndex);
      ancestors.push(current);
    }
    
    return ancestors;
  }
  
  isHierarchicalMatch(entityTag: string, queryTag: string): boolean {
    // Example: "Personnel.Developer.FrontEnd.Vue" matches "Personnel.Developer"
    return entityTag.startsWith(queryTag);
  }
  
  private async getOntology(): Promise<Map<string, any>> {
    const cacheKey = 'ontology';
    const cached = this.cache.get<Map<string, any>>(cacheKey);
    
    if (cached) {
      return cached;
    }
    
    const ontologyRecords = await Ontology.findAll({
      where: { isDeprecated: false }
    });
    
    const ontologyMap = new Map();
    ontologyRecords.forEach(record => {
      ontologyMap.set(record.tag, {
        description: record.description,
        parentTag: record.parentTag
      });
    });
    
    this.cache.set(cacheKey, ontologyMap);
    return ontologyMap;
  }
}
```

### Example: Resource Matching Service

```typescript
import { Op } from 'sequelize';
import { Personnel, PersonnelCapability, ResourceAllocation } from '../models';
import { TagService } from './tagService';

interface ResourceMatchResult {
  personnelId: string;
  name: string;
  matchScore: number;
  availabilityPercent: number;
  matchingTags: string[];
}

export class ResourceMatchingService {
  private tagService: TagService;
  
  constructor() {
    this.tagService = new TagService();
  }
  
  async findMatchingPersonnel(
    requiredTags: string[],
    startDate: Date,
    endDate: Date
  ): Promise<ResourceMatchResult[]> {
    const allPersonnel = await Personnel.findAll({
      include: [
        { model: PersonnelCapability, as: 'capabilities' },
        { model: ResourceAllocation, as: 'allocations' }
      ]
    });
    
    const results: ResourceMatchResult[] = [];
    
    for (const person of allPersonnel) {
      const capabilities = person.capabilities?.map(c => c.tag) || [];
      const matchScore = this.calculateMatchScore(capabilities, requiredTags);
      
      if (matchScore > 0) {
        const availability = this.calculateAvailability(
          person.allocations || [],
          startDate,
          endDate
        );
        
        results.push({
          personnelId: person.id,
          name: person.name,
          matchScore,
          availabilityPercent: availability,
          matchingTags: this.getMatchingTags(capabilities, requiredTags)
        });
      }
    }
    
    return results.sort((a, b) => 
      (b.matchScore * b.availabilityPercent) - (a.matchScore * a.availabilityPercent)
    );
  }
  
  private calculateMatchScore(
    capabilities: string[],
    requirements: string[]
  ): number {
    let totalWeight = 0;
    
    for (const req of requirements) {
      let bestMatch = 0;
      
      for (const cap of capabilities) {
        if (cap === req) {
          bestMatch = 1.0;  // Exact match
          break;
        } else if (this.tagService.isHierarchicalMatch(cap, req)) {
          bestMatch = Math.max(bestMatch, 0.7);  // Hierarchical match
        }
      }
      
      totalWeight += bestMatch;
    }
    
    return requirements.length > 0 ? totalWeight / requirements.length : 0;
  }
  
  private calculateAvailability(
    allocations: any[],
    startDate: Date,
    endDate: Date
  ): number {
    let totalUtilization = 0;
    
    for (const allocation of allocations) {
      const allocStart = new Date(allocation.startDate);
      const allocEnd = allocation.endDate ? new Date(allocation.endDate) : new Date('2099-12-31');
      
      // Check for overlap
      if (allocStart <= endDate && allocEnd >= startDate) {
        totalUtilization += allocation.allocationPercent;
      }
    }
    
    return Math.max(0, 100 - totalUtilization);
  }
  
  private getMatchingTags(capabilities: string[], requirements: string[]): string[] {
    const matching: string[] = [];
    
    for (const req of requirements) {
      for (const cap of capabilities) {
        if (cap === req || this.tagService.isHierarchicalMatch(cap, req)) {
          matching.push(cap);
          break;
        }
      }
    }
    
    return matching;
  }
}
```

### Example: Express App Setup

```typescript
import express, { Application, Request, Response, NextFunction } from 'express';
import cors from 'cors';
import helmet from 'helmet';
import compression from 'compression';
import morgan from 'morgan';
import { Sequelize } from 'sequelize';

import projectsRouter from './routes/projects';
import personnelRouter from './routes/personnel';
import governanceRouter from './routes/governance';
import analyticsRouter from './routes/analytics';
import { errorHandler } from './middleware/errorHandler';
import { sequelize } from './database/config';

const app: Application = express();

// Middleware
app.use(helmet());
app.use(cors({
  origin: process.env.FRONTEND_URL || 'http://localhost:5173',
  credentials: true
}));
app.use(compression());
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
app.use(morgan('combined'));

// Routes
app.use('/api/projects', projectsRouter);
app.use('/api/personnel', personnelRouter);
app.use('/api/governance', governanceRouter);
app.use('/api/analytics', analyticsRouter);

// Health check
app.get('/health', (req: Request, res: Response) => {
  res.json({ status: 'ok', timestamp: new Date().toISOString() });
});

// Error handling
app.use(errorHandler);

// Database connection
const PORT = process.env.PORT || 3000;

async function startServer() {
  try {
    await sequelize.authenticate();
    console.log('✅ Database connected successfully');
    
    app.listen(PORT, () => {
      console.log(`🚀 Server running on http://localhost:${PORT}`);
    });
  } catch (error) {
    console.error('❌ Unable to start server:', error);
    process.exit(1);
  }
}

startServer();

export default app;
```

### Example: Sequelize Models

```typescript
// src/models/Project.ts
import { DataTypes, Model, Optional } from 'sequelize';
import { sequelize } from '../database/config';

interface ProjectAttributes {
  id: string;
  name: string;
  description?: string;
  sponsorOffice?: string;
  status: string;
  fiscalYear?: number;
  createdAt?: Date;
  updatedAt?: Date;
}

interface ProjectCreationAttributes extends Optional<ProjectAttributes, 'id' | 'createdAt' | 'updatedAt'> {}

class Project extends Model<ProjectAttributes, ProjectCreationAttributes> implements ProjectAttributes {
  public id!: string;
  public name!: string;
  public description?: string;
  public sponsorOffice?: string;
  public status!: string;
  public fiscalYear?: number;
  public readonly createdAt!: Date;
  public readonly updatedAt!: Date;
}

Project.init(
  {
    id: {
      type: DataTypes.UUID,
      defaultValue: DataTypes.UUIDV4,
      primaryKey: true
    },
    name: {
      type: DataTypes.STRING(200),
      allowNull: false
    },
    description: {
      type: DataTypes.TEXT,
      allowNull: true
    },
    sponsorOffice: {
      type: DataTypes.STRING(100),
      allowNull: true,
      field: 'sponsor_office'
    },
    status: {
      type: DataTypes.STRING(50),
      allowNull: false
    },
    fiscalYear: {
      type: DataTypes.INTEGER,
      allowNull: true,
      field: 'fiscal_year'
    },
    createdAt: {
      type: DataTypes.DATE,
      defaultValue: DataTypes.NOW,
      field: 'created_at'
    },
    updatedAt: {
      type: DataTypes.DATE,
      defaultValue: DataTypes.NOW,
      field: 'updated_at'
    }
  },
  {
    sequelize,
    tableName: 'projects',
    timestamps: true,
    underscored: true
  }
);

export default Project;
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

### Example: API Service

```typescript
// src/services/api.ts
import axios, { AxiosInstance } from 'axios';

const apiClient: AxiosInstance = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL || 'http://localhost:3000/api',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json'
  }
});

// Request interceptor for auth tokens
apiClient.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('authToken');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// Response interceptor for error handling
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Handle unauthorized
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default apiClient;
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

<style scoped>
.tag-autocomplete {
  position: relative;
  width: 100%;
}

.tag-input {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #cbd5e0;
  border-radius: 0.375rem;
  font-size: 0.875rem;
}

.suggestions {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  max-height: 300px;
  overflow-y: auto;
  background: white;
  border: 1px solid #cbd5e0;
  border-radius: 0.375rem;
  margin-top: 0.25rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  z-index: 1000;
}

.suggestion-item {
  padding: 0.75rem;
  cursor: pointer;
  border-bottom: 1px solid #e2e8f0;
}

.suggestion-item:hover,
.suggestion-item.active {
  background-color: #edf2f7;
}

.tag-value {
  font-weight: 600;
  color: #2d3748;
  display: block;
}

.tag-description {
  font-size: 0.75rem;
  color: #718096;
  display: block;
  margin-top: 0.25rem;
}
</style>
```

---

## 📊 Node.js Analytics

### Analytics Structure

```
analytics/
├── src/
│   ├── patternMining.ts
│   ├── bottleneckDetection.ts
│   ├── consolidationAnalysis.ts
│   └── predictiveModeling.ts
├── scripts/
│   ├── runQuarterlyReview.ts
│   └── generateReports.ts
├── package.json
└── tsconfig.json
```

### Example: Pattern Mining

```typescript
import { Pool } from 'pg';

interface Pattern {
  pattern: string;
  count: number;
  successRate: number;
  support: number;
}

export class PatternMiner {
  private pool: Pool;
  
  constructor(pool: Pool) {
    this.pool = pool;
  }
  
  async findSuccessfulTagPatterns(minSupport: number = 0.3): Promise<Pattern[]> {
    // Load completed projects with their tags
    const query = `
      SELECT p.id, p.status, array_agg(pt.tag) as tags
      FROM projects p
      JOIN project_tags pt ON p.id = pt.project_id
      WHERE p.status IN ('Completed', 'Deployed')
      GROUP BY p.id, p.status
    `;
    
    const result = await this.pool.query(query);
    const projects = result.rows;
    
    // Mine frequent itemsets
    const patterns = new Map<string, { count: number; successCount: number }>();
    
    for (const project of projects) {
      const tags: string[] = project.tags;
      const isSuccess = project.status === 'Completed';
      
      // Generate all tag combinations (up to 4 tags)
      for (let r = 2; r <= Math.min(4, tags.length); r++) {
        const combinations = this.getCombinations(tags.sort(), r);
        
        for (const combo of combinations) {
          const patternKey = combo.join(' + ');
          const existing = patterns.get(patternKey) || { count: 0, successCount: 0 };
          
          existing.count += 1;
          if (isSuccess) {
            existing.successCount += 1;
          }
          
          patterns.set(patternKey, existing);
        }
      }
    }
    
    // Calculate success rates and filter by support
    const totalProjects = projects.length;
    const minCount = totalProjects * minSupport;
    
    const results: Pattern[] = [];
    
    for (const [pattern, stats] of patterns.entries()) {
      if (stats.count >= minCount) {
        results.push({
          pattern,
          count: stats.count,
          successRate: stats.successCount / stats.count,
          support: stats.count / totalProjects
        });
      }
    }
    
    return results.sort((a, b) => b.successRate - a.successRate);
  }
  
  private getCombinations<T>(arr: T[], size: number): T[][] {
    if (size === 0) return [[]];
    if (arr.length === 0) return [];
    
    const [first, ...rest] = arr;
    const withoutFirst = this.getCombinations(rest, size);
    const withFirst = this.getCombinations(rest, size - 1).map(combo => [first, ...combo]);
    
    return [...withFirst, ...withoutFirst];
  }
}

// Usage example
async function runPatternAnalysis() {
  const pool = new Pool({
    host: process.env.DB_HOST || 'localhost',
    database: process.env.DB_NAME || 'governance',
    user: process.env.DB_USER || 'postgres',
    password: process.env.DB_PASSWORD,
    port: parseInt(process.env.DB_PORT || '5432')
  });
  
  const miner = new PatternMiner(pool);
  const patterns = await miner.findSuccessfulTagPatterns();
  
  console.log('\nTop Successful Tag Patterns:\n');
  patterns.slice(0, 10).forEach((p, i) => {
    console.log(`${i + 1}. ${p.pattern}`);
    console.log(`   Success Rate: ${(p.successRate * 100).toFixed(1)}%`);
    console.log(`   Support: ${(p.support * 100).toFixed(1)}%\n`);
  });
  
  await pool.end();
}
```

### Example: Bottleneck Detection

```typescript
import { Pool } from 'pg';
import { TagService } from './tagService';

interface Bottleneck {
  tag: string;
  demandCount: number;
  supplyCount: number;
  gapPercent: number;
  affectedProjects: string[];
}

export class BottleneckDetector {
  private pool: Pool;
  private tagService: TagService;
  
  constructor(pool: Pool) {
    this.pool = pool;
    this.tagService = new TagService();
  }
  
  async detectResourceBottlenecks(): Promise<Bottleneck[]> {
    // Get all active project requirements
    const demandQuery = `
      SELECT pt.tag, COUNT(DISTINCT p.id) as project_count, array_agg(p.name) as projects
      FROM project_tags pt
      JOIN projects p ON pt.project_id = p.id
      WHERE p.status IN ('Planning', 'Active')
      GROUP BY pt.tag
    `;
    
    const demandResult = await this.pool.query(demandQuery);
    const demand = new Map(
      demandResult.rows.map(row => [row.tag, { count: row.project_count, projects: row.projects }])
    );
    
    // Get available personnel capabilities
    const supplyQuery = `
      SELECT pc.tag, COUNT(DISTINCT p.id) as personnel_count
      FROM personnel_capabilities pc
      JOIN personnel p ON pc.personnel_id = p.id
      GROUP BY pc.tag
    `;
    
    const supplyResult = await this.pool.query(supplyQuery);
    const supply = new Map(
      supplyResult.rows.map(row => [row.tag, row.personnel_count])
    );
    
    // Calculate gaps
    const bottlenecks: Bottleneck[] = [];
    
    for (const [tag, demandData] of demand.entries()) {
      const supplyCount = supply.get(tag) || 0;
      const demandCount = demandData.count;
      
      if (supplyCount < demandCount) {
        const gapPercent = ((demandCount - supplyCount) / demandCount) * 100;
        
        bottlenecks.push({
          tag,
          demandCount,
          supplyCount,
          gapPercent,
          affectedProjects: demandData.projects
        });
      }
    }
    
    return bottlenecks.sort((a, b) => b.gapPercent - a.gapPercent);
  }
}
```

---

## 🔧 Configuration

### Backend Configuration (.env)

```env
# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=governance
DB_USER=postgres
DB_PASSWORD=yourpassword

# Server
PORT=3000
NODE_ENV=development

# JWT
JWT_SECRET=your-secret-key-change-in-production
JWT_EXPIRES_IN=7d

# CORS
FRONTEND_URL=http://localhost:5173

# Governance Settings
AUTO_APPROVAL_THRESHOLD=0.8
RESOURCE_UTILIZATION_WARNING=0.85
RESOURCE_UTILIZATION_CRITICAL=0.95
QUARTERLY_REVIEW_DAY=15

# Authentication
AUTH_DOMAIN=auth.eucom.mil
AUTH_CLIENT_ID=governance-system
```

### Frontend Configuration (.env)

```env
VITE_API_BASE_URL=http://localhost:3000/api
VITE_AUTH_DOMAIN=auth.eucom.mil
VITE_AUTH_CLIENT_ID=governance-system-spa
```

### Package.json (Backend)

```json
{
  "name": "governance-system-backend",
  "version": "2.0.0",
  "description": "Project governance and tagging system backend",
  "main": "dist/app.js",
  "scripts": {
    "dev": "ts-node-dev --respawn --transpile-only src/app.ts",
    "build": "tsc",
    "start": "node dist/app.js",
    "db:migrate": "sequelize-cli db:migrate",
    "db:seed": "sequelize-cli db:seed:all",
    "test": "jest",
    "lint": "eslint . --ext .ts",
    "format": "prettier --write \"src/**/*.ts\""
  },
  "dependencies": {
    "express": "^4.18.2",
    "sequelize": "^6.35.0",
    "pg": "^8.11.3",
    "pg-hstore": "^2.3.4",
    "dotenv": "^16.3.1",
    "cors": "^2.8.5",
    "helmet": "^7.1.0",
    "compression": "^1.7.4",
    "morgan": "^1.10.0",
    "jsonwebtoken": "^9.0.2",
    "bcrypt": "^5.1.1",
    "node-cache": "^5.1.2",
    "zod": "^3.22.4"
  },
  "devDependencies": {
    "@types/express": "^4.17.21",
    "@types/node": "^20.10.5",
    "@types/cors": "^2.8.17",
    "@types/compression": "^1.7.5",
    "@types/morgan": "^1.9.9",
    "@types/bcrypt": "^5.0.2",
    "@types/jsonwebtoken": "^9.0.5",
    "typescript": "^5.3.3",
    "ts-node-dev": "^2.0.0",
    "sequelize-cli": "^6.6.2",
    "jest": "^29.7.0",
    "@types/jest": "^29.5.11",
    "eslint": "^8.56.0",
    "prettier": "^3.1.1"
  }
}
```

---

## 🧪 Testing

### Backend Tests

```bash
cd backend
npm test
```

### Example Test

```typescript
import request from 'supertest';
import app from '../src/app';
import { sequelize } from '../src/database/config';

describe('Projects API', () => {
  beforeAll(async () => {
    await sequelize.sync({ force: true });
  });
  
  afterAll(async () => {
    await sequelize.close();
  });
  
  describe('POST /api/projects', () => {
    it('should create a new project', async () => {
      const projectData = {
        name: 'Test Project',
        description: 'A test project',
        status: 'Planning',
        fiscalYear: 2024
      };
      
      const response = await request(app)
        .post('/api/projects')
        .send(projectData)
        .expect(201);
      
      expect(response.body).toHaveProperty('id');
      expect(response.body.name).toBe(projectData.name);
    });
  });
});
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
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
  
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    environment:
      DB_HOST: database
      DB_NAME: governance
      DB_USER: postgres
      DB_PASSWORD: ${DB_PASSWORD}
      NODE_ENV: production
    ports:
      - "3000:3000"
    depends_on:
      database:
        condition: service_healthy
    command: sh -c "npm run db:migrate && npm start"
  
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "80:80"
    depends_on:
      - backend
    environment:
      VITE_API_BASE_URL: http://backend:3000/api

volumes:
  postgres_data:
```

### Backend Dockerfile

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

EXPOSE 3000

CMD ["npm", "start"]
```

Deploy:
```bash
docker-compose up -d
```

---

## 🚀 Production Considerations

### Performance Optimization

1. **Database Connection Pooling**
```typescript
const pool = new Pool({
  max: 20,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});
```

2. **Caching Strategy**
```typescript
import NodeCache from 'node-cache';
const cache = new NodeCache({ 
  stdTTL: 600,  // 10 minutes
  checkperiod: 120 
});
```

3. **Rate Limiting**
```typescript
import rateLimit from 'express-rate-limit';

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100
});

app.use('/api/', limiter);
```

### Monitoring

```typescript
import prometheus from 'prom-client';

const register = new prometheus.Registry();

// Default metrics
prometheus.collectDefaultMetrics({ register });

// Custom metrics
const httpRequestDuration = new prometheus.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code'],
  registers: [register]
});

app.get('/metrics', async (req, res) => {
  res.set('Content-Type', register.contentType);
  res.end(await register.metrics());
});
```

---

## 📚 Related Documentation

- [Tagging System Overview](Tagging-System-Overview) - Core concepts
- [API Reference](API-Reference) - API endpoints
- [Examples & Templates](Examples-Templates) - Code examples

---

*Last Updated: 2024-11-07 | Version: 2.0 (Node.js)*
