# Ontology Definition

Complete hierarchical tag ontology for government development and modernization projects.

**Version**: 2.0  
**Last Updated**: 2026-07-01  
**Format**: YAML

---

## 📋 Table of Contents

- [Personnel](#personnel)
- [Frameworks](#frameworks)
- [Environment](#environment)
- [Project](#project)
- [Process](#process)
- [Tooling](#tooling)
- [Knowledge](#knowledge)
- [DataModel](#datamodel)
- [System](#system)

---

## Personnel

Roles, responsibilities, and competencies of people involved in projects.

```yaml
Personnel:
  description: "People, roles, skills, and competencies"
  
  Developer:
    description: "Software development roles"
    
    FrontEnd:
      description: "Frontend/UI development"
      tags:
        - Vue
        - Vue3
        - React
        - Angular
        - Svelte
        - HTML_CSS_JavaScript
        
    BackEnd:
      description: "Backend/API development"
      tags:
        - API
        - Python
        - CSharp
        - Java
        - Node
        - Go
        - Rust
      
      API:
        description: "API development specialists"
        tags:
          - REST
          - GraphQL
          - gRPC
          
      DB:
        description: "Database development"
        tags:
          - PostgreSQL
          - MySQL
          - MongoDB
          - Redis
          
    FullStack:
      description: "Full-stack developers"
      # Inherits both FrontEnd and BackEnd capabilities
      
    Mobile:
      description: "Mobile app development"
      tags:
        - iOS
        - Android
        - ReactNative
        - Flutter
        
    DevOps:
      description: "DevOps engineers"
      tags:
        - CI_CD
        - Infrastructure
        - Kubernetes
        - Docker
        - Terraform
        
  Security:
    description: "Security roles"
    tags:
      - ISSO
      - ISSM
      - SecurityEngineer
      - PenetrationTester
      - ComplianceOfficer
      
  Leadership:
    description: "Project leadership roles"
    tags:
      - ProductOwner
      - ScrumMaster
      - TechnicalLead
      - ArchitectureLead
      - ProgramManager
      
  Quality:
    description: "Quality assurance roles"
    tags:
      - QAEngineer
      - TestAutomation
      - PerformanceTesting
      
  Data:
    description: "Data-focused roles"
    tags:
      - DataEngineer
      - DataScientist
      - DatabaseAdmin
      - DataAnalyst
      
  Design:
    description: "Design roles"
    tags:
      - UXDesigner
      - UIDesigner
      - UXResearcher
```

---

## Frameworks

Technologies, libraries, and frameworks used in development.

```yaml
Frameworks:
  description: "Technologies, libraries, and frameworks"
  
  FrontEnd:
    description: "Frontend frameworks and libraries"
    
    Vue:
      description: "Vue.js framework"
      tags:
        - Vue2
        - Vue3
        - Nuxt
        - Vuex
        - Pinia
        
    React:
      description: "React framework"
      tags:
        - React18
        - NextJS
        - Redux
        - MobX
        - ReactQuery
        
    Angular:
      description: "Angular framework"
      tags:
        - Angular15
        - Angular16
        - AngularMaterial
        - NGRX
        
    CSS:
      description: "CSS frameworks"
      tags:
        - TailwindCSS
        - Bootstrap
        - MaterialUI
        - Sass
        - StyledComponents
        
  BackEnd:
    description: "Backend frameworks and libraries"
    
    Python:
      description: "Python frameworks"
      tags:
        - Django
        - FastAPI
        - Flask
        - Celery
        
    CSharp:
      description: ".NET frameworks"
      tags:
        - ASP_NET_Core
        - Entity_Framework
        - Blazor
        - SignalR
        
    Node:
      description: "Node.js frameworks"
      tags:
        - Express
        - NestJS
        - Fastify
        - KoaJS
        
    Java:
      description: "Java frameworks"
      tags:
        - Spring_Boot
        - Quarkus
        - Micronaut
        
  Database:
    description: "Database technologies"
    
    SQL:
      description: "SQL databases"
      tags:
        - PostgreSQL
        - MySQL
        - SQLServer
        - Oracle
        
    NoSQL:
      description: "NoSQL databases"
      tags:
        - MongoDB
        - Redis
        - Cassandra
        - Elasticsearch
        
  Mobile:
    description: "Mobile development frameworks"
    tags:
      - ReactNative
      - Flutter
      - Xamarin
      - SwiftUI
      - Kotlin
      
  Testing:
    description: "Testing frameworks"
    tags:
      - Jest
      - Pytest
      - Cypress
      - Selenium
      - JUnit
```

---

## [Environment](https://claude.ai/chat/cdd9106d-dc55-4cf7-beaf-a05b6df9a206#environment)

Development, deployment, and security contexts.

```yaml
Environment:
  description: "Environments and contexts"
  
  Development:
    description: "Development environments"
    
    Local:
      description: "Local development"
      tags:
        - VSCode
        - IntelliJ
        - VisualStudio
        - Docker
        - LocalServer
        
    Cloud:
      description: "Cloud development environments"
      tags:
        - GitHubCodespaces
        - AWSCloud9
        - GitPod
        
  Deployment:
    description: "Deployment environments"
    
    Cloud:
      description: "Cloud platforms"
      tags:
        - AWS
        - Azure
        - GCP
        - DigitalOcean
        
    OnPremise:
      description: "On-premise deployments"
      tags:
        - DataCenter
        - PrivateCloud
        
    Hybrid:
      description: "Hybrid cloud deployments"
      
  Container:
    description: "Container environments"
    tags:
      - Docker
      - Kubernetes
      - OpenShift
      - Podman
      
  Security:
    description: "Security contexts and requirements"
    
    Classification:
      description: "Data classification levels"
      tags:
        - Unclassified
        - CUI
        - Secret
        - TopSecret
        
    STIG:
      description: "STIG compliance contexts"
      tags:
        - RHEL8
        - Windows_Server_2022
        - Docker
        - Kubernetes
        
    Compliance:
      description: "Compliance frameworks"
      tags:
        - NIST_800-53
        - FedRAMP
        - FISMA
        - CMMC
```

---

## [Project](https://claude.ai/chat/cdd9106d-dc55-4cf7-beaf-a05b6df9a206#project)

Types and categories of projects.

```yaml
Project:
  description: "Project types and categories"
  
  Modernization:
    description: "Modernization efforts"
    
    Legacy:
      description: "Legacy system updates"
      tags:
        - Migration
        - Replatform
        - Refactor
        - Retire
        
    WebApp:
      description: "Web application modernization"
      
    Database:
      description: "Database modernization"
      
  NewDevelopment:
    description: "New development projects"
    tags:
      - Dashboard
      - Portal
      - Mobile_App
      - API
      - Microservice
      
  Sustainment:
    description: "Sustainment and maintenance"
    tags:
      - Bug_Fix
      - Security_Patch
      - Performance_Optimization
      - Feature_Enhancement
      
  Integration:
    description: "System integration projects"
    tags:
      - API_Integration
      - Data_Integration
      - SSO_Integration
      
  Infrastructure:
    description: "Infrastructure projects"
    tags:
      - Cloud_Migration
      - Kubernetes_Deployment
      - CI_CD_Pipeline
      - Monitoring_Setup
```

---

## [Process](https://claude.ai/chat/cdd9106d-dc55-4cf7-beaf-a05b6df9a206#process)

Methodologies and workflows.

```yaml
Process:
  description: "Methodologies and workflows"
  
  Methodology:
    description: "Development methodologies"
    
    Agile:
      description: "Agile methodologies"
      tags:
        - Scrum
        - Kanban
        - SAFe
        - XP
        
    Waterfall:
      description: "Waterfall methodology"
      
  Compliance:
    description: "Compliance processes"
    
    ATO:
      description: "Authorization to Operate process"
      tags:
        - NIST_800-53
        - Risk_Management_Framework
        - Continuous_Monitoring
        
    Security:
      description: "Security processes"
      tags:
        - STIG_Compliance
        - Vulnerability_Management
        - Penetration_Testing
        
  Quality:
    description: "Quality processes"
    tags:
      - CodeReview
      - PullRequest
      - Automated_Testing
      - Performance_Testing
      
  DevOps:
    description: "DevOps processes"
    tags:
      - Continuous_Integration
      - Continuous_Deployment
      - Infrastructure_as_Code
      - GitOps
```

---

## [Tooling](https://claude.ai/chat/cdd9106d-dc55-4cf7-beaf-a05b6df9a206#tooling)

Development and operations tools.

```yaml
Tooling:
  description: "Development and operations tools"
  
  CI_CD:
    description: "CI/CD platforms"
    tags:
      - GitLabCI
      - GitHubActions
      - Jenkins
      - AzureDevOps
      - ArgoCD
      
  VersionControl:
    description: "Version control systems"
    tags:
      - Git
      - GitHub
      - GitLab
      - Bitbucket
      
  IDE:
    description: "Integrated development environments"
    tags:
      - VSCode
      - IntelliJ
      - VisualStudio
      - PyCharm
      
  ProjectManagement:
    description: "Project management tools"
    tags:
      - Jira
      - Azure_Boards
      - Trello
      - Asana
      
  Monitoring:
    description: "Monitoring and observability"
    tags:
      - Prometheus
      - Grafana
      - ELK_Stack
      - Datadog
      - Splunk
      
  Testing:
    description: "Testing tools"
    tags:
      - Selenium
      - Cypress
      - Postman
      - JMeter
      
  Security:
    description: "Security tools"
    tags:
      - SonarQube
      - Snyk
      - OWASP_ZAP
      - Fortify
```

---

## [Knowledge](https://claude.ai/chat/cdd9106d-dc55-4cf7-beaf-a05b6df9a206#knowledge)

Documentation and institutional learning.

```yaml
Knowledge:
  description: "Documentation and institutional knowledge"
  
  Documentation:
    description: "Project documentation"
    
    Architecture:
      description: "Architecture documentation"
      tags:
        - SystemDesign
        - NetworkDiagram
        - DataFlow
        - C4_Model
        
    API:
      description: "API documentation"
      tags:
        - OpenAPI
        - Swagger
        - GraphQL_Schema
        
    User:
      description: "User documentation"
      tags:
        - UserGuide
        - AdminGuide
        - FAQ
        
  LessonsLearned:
    description: "Lessons learned documentation"
    tags:
      - PostMortem
      - Success_Story
      - Failure_Analysis
      
  Training:
    description: "Training materials"
    tags:
      - Tutorial
      - Workshop
      - Video_Course
      - Certification
      
  Policy:
    description: "Policies and standards"
    tags:
      - Coding_Standards
      - Security_Policy
      - Architecture_Guidelines
```

---

## [DataModel](https://claude.ai/chat/cdd9106d-dc55-4cf7-beaf-a05b6df9a206#datamodel)

Data structures and standards.

```yaml
DataModel:
  description: "Data models and standards"
  
  Schema:
    description: "Data schemas"
    tags:
      - JSON_Schema
      - XML_Schema
      - Avro
      - Protobuf
      
  Standard:
    description: "Data standards"
    tags:
      - ISO8601  # Date/time format
      - RFC3339  # Internet date/time
      - FHIR  # Healthcare data
      - NIEM  # Justice/emergency management
      
  Format:
    description: "Data formats"
    
    Structured:
      description: "Structured data formats"
      tags:
        - JSON
        - XML
        - YAML
        - CSV
        
    API:
      description: "API data formats"
      tags:
        - REST_JSON
        - GraphQL
        - gRPC_Protobuf
```

---

## [System](https://claude.ai/chat/cdd9106d-dc55-4cf7-beaf-a05b6df9a206#system)

Applications and infrastructure systems.

```yaml
System:
  description: "Systems, applications, and infrastructure"
  
  Application:
    description: "Enterprise applications"
    tags:
      - ERP
      - CRM
      - HRM
      - Supply_Chain
      
  Infrastructure:
    description: "Infrastructure systems"
    
    Compute:
      description: "Compute infrastructure"
      tags:
        - VirtualMachine
        - Kubernetes_Cluster
        - Serverless
        
    Network:
      description: "Network infrastructure"
      tags:
        - Load_Balancer
        - API_Gateway
        - VPN
        - Firewall
        
    Storage:
      description: "Storage systems"
      tags:
        - Object_Storage
        - Block_Storage
        - File_Storage
        
  Service:
    description: "Shared services"
    tags:
      - Authentication
      - Logging
      - Monitoring
      - Message_Queue
```

---

## Governance & Maintenance

### Adding New Tags

Process for adding tags:

1. **Propose** new tag with rationale
2. **Review** by ARB for consistency and necessity
3. **Approve** and add to ontology
4. **Document** in changelog
5. **Communicate** to all teams

### Deprecating Tags

Deprecation process:

1. **Identify** obsolete or redundant tag
2. **Define** replacement path
3. **Announce** deprecation (6-12 months notice)
4. **Support** migration
5. **Sunset** after transition period
6. **Archive** for historical queries only

---

## Related Documentation

- [Tagging System Overview](Tagging-System-Overview) - Core concepts
- [Implementation Guide](Implementation-Guide) - Technical setup
- [API Reference](API-Reference) - Programmatic access

---

*Last Updated: 2026-07-01 | Ontology Version: 2.0*