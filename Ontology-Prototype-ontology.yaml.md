# ontology.yaml

```yaml
version: "2.0.0"
last_updated: "2024-11-12"

# Hierarchical Tagging Ontology - 6 Canonical Roots
# 
# Design Principles:
# - Activity-based classification (not job titles)
# - Parallel structure between Personnel and Frameworks
# - Self-documenting paths (no descriptions needed)
# - Context-free (usable in any project lifecycle phase)

tags:
  # ============================================================================
  # THE 6 CANONICAL ROOTS
  # ============================================================================
  
  - Personnel      # WHO we need to do the work
  - Frameworks     # HOW things will be done
  - Environment    # WHERE things will be done
  - Governance     # CONTROL over the work
  - Knowledge      # WHAT we know/learn/need to know
  - Data           # WHAT inputs/outputs flow through the work
  
  # ============================================================================
  # PERSONNEL → WHO
  # Activity-based classification (what is being done, not job titles)
  # Parallel structure with Frameworks for direct mapping
  # ============================================================================
  
  # Personnel.Development
  - Personnel.Development
  - Personnel.Development.FrontEnd
  - Personnel.Development.FrontEnd.Vue3
  - Personnel.Development.FrontEnd.Vue2
  - Personnel.Development.FrontEnd.React
  - Personnel.Development.FrontEnd.Angular
  - Personnel.Development.FrontEnd.Svelte
  
  - Personnel.Development.BackEnd
  - Personnel.Development.BackEnd.Python
  - Personnel.Development.BackEnd.FastAPI
  - Personnel.Development.BackEnd.Django
  - Personnel.Development.BackEnd.CSharp
  - Personnel.Development.BackEnd.Node
  - Personnel.Development.BackEnd.Express
  - Personnel.Development.BackEnd.NestJS
  
  - Personnel.Development.Mobile
  - Personnel.Development.Mobile.iOS
  - Personnel.Development.Mobile.Android
  - Personnel.Development.Mobile.ReactNative
  - Personnel.Development.Mobile.Flutter
  
  - Personnel.Development.Database
  - Personnel.Development.Database.PostgreSQL
  - Personnel.Development.Database.MySQL
  - Personnel.Development.Database.MongoDB
  - Personnel.Development.Database.Redis
  
  # Personnel.Testing
  - Personnel.Testing
  - Personnel.Testing.Unit
  - Personnel.Testing.Unit.Jest
  - Personnel.Testing.Unit.Pytest
  - Personnel.Testing.Unit.JUnit
  
  - Personnel.Testing.Integration
  - Personnel.Testing.Integration.Cypress
  - Personnel.Testing.Integration.Selenium
  
  - Personnel.Testing.E2E
  - Personnel.Testing.E2E.Cypress
  - Personnel.Testing.E2E.Playwright
  
  - Personnel.Testing.Performance
  - Personnel.Testing.Performance.JMeter
  - Personnel.Testing.Performance.K6
  
  # Personnel.Data
  - Personnel.Data
  - Personnel.Data.Processing
  - Personnel.Data.Processing.Pandas
  - Personnel.Data.Processing.Spark
  
  - Personnel.Data.MachineLearning
  - Personnel.Data.MachineLearning.TensorFlow
  - Personnel.Data.MachineLearning.PyTorch
  
  - Personnel.Data.Visualization
  - Personnel.Data.Visualization.D3
  - Personnel.Data.Visualization.Plotly
  
  # Personnel.Infrastructure
  - Personnel.Infrastructure
  - Personnel.Infrastructure.Orchestration
  - Personnel.Infrastructure.Orchestration.Kubernetes
  - Personnel.Infrastructure.Orchestration.Docker
  
  - Personnel.Infrastructure.IaC
  - Personnel.Infrastructure.IaC.Terraform
  - Personnel.Infrastructure.IaC.Ansible
  
  - Personnel.Infrastructure.CI_CD
  - Personnel.Infrastructure.CI_CD.GitLabCI
  - Personnel.Infrastructure.CI_CD.GitHubActions
  
  # Personnel.Security
  - Personnel.Security
  - Personnel.Security.Compliance
  - Personnel.Security.Compliance.ISSO
  - Personnel.Security.Compliance.ISSM
  
  - Personnel.Security.Engineering
  - Personnel.Security.Engineering.ApplicationSecurity
  - Personnel.Security.Engineering.NetworkSecurity
  
  - Personnel.Security.Testing
  - Personnel.Security.Testing.PenetrationTesting
  - Personnel.Security.Testing.VulnerabilityScanning
  
  # Personnel.Design
  - Personnel.Design
  - Personnel.Design.CSS
  - Personnel.Design.CSS.TailwindCSS
  - Personnel.Design.CSS.Bootstrap
  
  - Personnel.Design.ComponentLibrary
  - Personnel.Design.ComponentLibrary.MaterialUI
  - Personnel.Design.ComponentLibrary.ShadcnUI
  
  # Personnel.Documentation
  - Personnel.Documentation
  - Personnel.Documentation.API
  - Personnel.Documentation.API.OpenAPI
  - Personnel.Documentation.API.Swagger
  
  - Personnel.Documentation.Static
  - Personnel.Documentation.Static.MkDocs
  - Personnel.Documentation.Static.Docusaurus
  
  # ============================================================================
  # FRAMEWORKS → HOW
  # Parallel structure to Personnel for direct 1:1 mapping
  # Technologies, libraries, and frameworks organized by activity domain
  # ============================================================================
  
  # Frameworks.Development (mirrors Personnel.Development)
  - Frameworks.Development
  - Frameworks.Development.FrontEnd
  - Frameworks.Development.FrontEnd.Vue3
  - Frameworks.Development.FrontEnd.Vue2
  - Frameworks.Development.FrontEnd.React
  - Frameworks.Development.FrontEnd.Angular
  - Frameworks.Development.FrontEnd.Svelte
  
  - Frameworks.Development.BackEnd
  - Frameworks.Development.BackEnd.Python
  - Frameworks.Development.BackEnd.FastAPI
  - Frameworks.Development.BackEnd.Django
  - Frameworks.Development.BackEnd.CSharp
  - Frameworks.Development.BackEnd.Node
  - Frameworks.Development.BackEnd.Express
  - Frameworks.Development.BackEnd.NestJS
  
  - Frameworks.Development.Mobile
  - Frameworks.Development.Mobile.iOS
  - Frameworks.Development.Mobile.Android
  - Frameworks.Development.Mobile.ReactNative
  - Frameworks.Development.Mobile.Flutter
  
  - Frameworks.Development.Database
  - Frameworks.Development.Database.PostgreSQL
  - Frameworks.Development.Database.MySQL
  - Frameworks.Development.Database.MongoDB
  - Frameworks.Development.Database.Redis
  
  # Frameworks.Testing (mirrors Personnel.Testing)
  - Frameworks.Testing
  - Frameworks.Testing.Unit
  - Frameworks.Testing.Unit.Jest
  - Frameworks.Testing.Unit.Pytest
  - Frameworks.Testing.Unit.JUnit
  
  - Frameworks.Testing.Integration
  - Frameworks.Testing.Integration.Cypress
  - Frameworks.Testing.Integration.Selenium
  
  - Frameworks.Testing.E2E
  - Frameworks.Testing.E2E.Cypress
  - Frameworks.Testing.E2E.Playwright
  
  - Frameworks.Testing.Performance
  - Frameworks.Testing.Performance.JMeter
  - Frameworks.Testing.Performance.K6
  
  # Frameworks.Data (mirrors Personnel.Data)
  - Frameworks.Data
  - Frameworks.Data.Processing
  - Frameworks.Data.Processing.Pandas
  - Frameworks.Data.Processing.Spark
  
  - Frameworks.Data.MachineLearning
  - Frameworks.Data.MachineLearning.TensorFlow
  - Frameworks.Data.MachineLearning.PyTorch
  
  - Frameworks.Data.Visualization
  - Frameworks.Data.Visualization.D3
  - Frameworks.Data.Visualization.Plotly
  
  # Frameworks.Infrastructure (mirrors Personnel.Infrastructure)
  - Frameworks.Infrastructure
  - Frameworks.Infrastructure.Orchestration
  - Frameworks.Infrastructure.Orchestration.Kubernetes
  - Frameworks.Infrastructure.Orchestration.Docker
  
  - Frameworks.Infrastructure.IaC
  - Frameworks.Infrastructure.IaC.Terraform
  - Frameworks.Infrastructure.IaC.Ansible
  
  - Frameworks.Infrastructure.CI_CD
  - Frameworks.Infrastructure.CI_CD.GitLabCI
  - Frameworks.Infrastructure.CI_CD.GitHubActions
  
  # Frameworks.Security (mirrors Personnel.Security)
  - Frameworks.Security
  - Frameworks.Security.Scanning
  - Frameworks.Security.Scanning.Snyk
  - Frameworks.Security.Scanning.SonarQube
  
  - Frameworks.Security.Auth
  - Frameworks.Security.Auth.Keycloak
  - Frameworks.Security.Auth.OAuth
  
  # Frameworks.Design (mirrors Personnel.Design)
  - Frameworks.Design
  - Frameworks.Design.CSS
  - Frameworks.Design.CSS.TailwindCSS
  - Frameworks.Design.CSS.Bootstrap
  
  - Frameworks.Design.ComponentLibrary
  - Frameworks.Design.ComponentLibrary.MaterialUI
  - Frameworks.Design.ComponentLibrary.ShadcnUI
  
  # Frameworks.Documentation (mirrors Personnel.Documentation)
  - Frameworks.Documentation
  - Frameworks.Documentation.API
  - Frameworks.Documentation.API.OpenAPI
  - Frameworks.Documentation.API.Swagger
  
  - Frameworks.Documentation.Static
  - Frameworks.Documentation.Static.MkDocs
  - Frameworks.Documentation.Static.Docusaurus
  
  # ============================================================================
  # ENVIRONMENT → WHERE
  # Deployment contexts, security classifications, infrastructure contexts
  # ============================================================================
  
  - Environment.Deployment
  - Environment.Deployment.Cloud
  - Environment.Deployment.Cloud.AWS
  - Environment.Deployment.Cloud.Azure
  - Environment.Deployment.Cloud.GCP
  - Environment.Deployment.OnPremise
  
  - Environment.Security
  - Environment.Security.Classification
  - Environment.Security.Classification.Unclassified
  - Environment.Security.Classification.CUI
  - Environment.Security.Classification.Secret
  - Environment.Security.Classification.TopSecret
  
  - Environment.Security.STIG
  - Environment.Security.STIG.RHEL8
  - Environment.Security.STIG.Windows_Server_2022
  
  - Environment.Security.Compliance
  - Environment.Security.Compliance.NIST_800_53
  - Environment.Security.Compliance.FedRAMP
  - Environment.Security.Compliance.FISMA
  
  - Environment.Container
  - Environment.Container.Docker
  - Environment.Container.Kubernetes
  - Environment.Container.OpenShift
  
  # ============================================================================
  # GOVERNANCE → CONTROL
  # Methodologies, compliance, review processes, approvals
  # ============================================================================
  
  - Governance.Methodology
  - Governance.Methodology.Agile
  - Governance.Methodology.Agile.Scrum
  - Governance.Methodology.Agile.Kanban
  - Governance.Methodology.Agile.SAFe
  - Governance.Methodology.Waterfall
  
  - Governance.Compliance
  - Governance.Compliance.ATO
  - Governance.Compliance.ATO.NIST_800_53
  - Governance.Compliance.ATO.Required
  
  - Governance.Compliance.Security
  - Governance.Compliance.Security.STIG
  - Governance.Compliance.Security.VulnerabilityManagement
  
  - Governance.Review
  - Governance.Review.TechnicalLead
  - Governance.Review.SecurityReview
  - Governance.Review.ArchitectureReview
  
  - Governance.Approval
  - Governance.Approval.Technical
  - Governance.Approval.Executive
  - Governance.Approval.Committee
  
  - Governance.Budget
  - Governance.Budget.Under50K
  - Governance.Budget.Under500K
  - Governance.Budget.Over500K
  
  # ============================================================================
  # KNOWLEDGE → WHAT We Know/Learn
  # Documentation, lessons learned, training, institutional knowledge
  # ============================================================================
  
  - Knowledge.Documentation
  - Knowledge.Documentation.Architecture
  - Knowledge.Documentation.Architecture.SystemDesign
  - Knowledge.Documentation.Architecture.C4_Model
  - Knowledge.Documentation.Architecture.NetworkDiagram
  
  - Knowledge.Documentation.API
  - Knowledge.Documentation.API.OpenAPI
  - Knowledge.Documentation.API.Swagger
  - Knowledge.Documentation.API.Postman
  
  - Knowledge.Documentation.User
  - Knowledge.Documentation.User.UserGuide
  - Knowledge.Documentation.User.AdminGuide
  - Knowledge.Documentation.User.FAQ
  
  - Knowledge.LessonsLearned
  - Knowledge.LessonsLearned.Migration
  - Knowledge.LessonsLearned.Migration.Database
  - Knowledge.LessonsLearned.Migration.Cloud
  
  - Knowledge.LessonsLearned.PostMortem
  - Knowledge.LessonsLearned.SuccessStory
  
  - Knowledge.Training
  - Knowledge.Training.Security
  - Knowledge.Training.Security.STIG
  - Knowledge.Training.Security.ComplianceBasics
  
  - Knowledge.Training.Technical
  - Knowledge.Training.Technical.Vue3
  - Knowledge.Training.Technical.Kubernetes
  
  - Knowledge.Policy
  - Knowledge.Policy.Coding
  - Knowledge.Policy.Coding.Standards
  - Knowledge.Policy.Security
  - Knowledge.Policy.Architecture
  
  # ============================================================================
  # DATA → WHAT Flows Through Work
  # Data inputs, outputs, schemas, standards, formats
  # ============================================================================
  
  - Data.Input
  - Data.Input.Legacy
  - Data.Input.Legacy.CSV
  - Data.Input.Legacy.FlatFile
  - Data.Input.Legacy.Excel
  
  - Data.Input.API
  - Data.Input.API.REST
  - Data.Input.API.GraphQL
  
  - Data.Input.Database
  - Data.Input.Database.SQL
  - Data.Input.Database.NoSQL
  
  - Data.Output
  - Data.Output.API
  - Data.Output.API.REST
  - Data.Output.API.GraphQL
  
  - Data.Output.Report
  - Data.Output.Report.PDF
  - Data.Output.Report.Excel
  
  - Data.Output.Dashboard
  - Data.Output.Dashboard.RealTime
  - Data.Output.Dashboard.Static
  
  - Data.Schema
  - Data.Schema.Standard
  - Data.Schema.Standard.ISO8601
  - Data.Schema.Standard.FHIR
  - Data.Schema.Standard.NIEM
  
  - Data.Schema.Custom
  - Data.Schema.JSON_Schema
  - Data.Schema.XML_Schema
  
  - Data.Format
  - Data.Format.JSON
  - Data.Format.XML
  - Data.Format.CSV
  - Data.Format.YAML
  - Data.Format.Protobuf

# ============================================================================
# NOTES
# ============================================================================
#
# Parallel Structure Validation:
# - Every Personnel.* tag should have matching Frameworks.* tag
# - Every Frameworks.* tag should have matching Personnel.* tag
#
# Dynamic Tags (computed, not stored):
# - Personnel.Development.FullStack (has FrontEnd.* AND BackEnd.*)
# - Personnel.Development.FrontEnd.Expert (has 3+ FrontEnd frameworks)
# - Personnel.Specialist (1-2 technologies)
# - Personnel.Generalist (5+ technologies)
#
# Tag Naming Rules:
# - PascalCase for multi-word components
# - Underscores for compound terms (CI_CD, NIST_800_53)
# - Hyphens avoided (use underscores)
# - Numbers allowed (Vue3, RHEL8)
#
# Hierarchy Rules:
# - Maximum practical depth: 4-5 levels
# - Deeper = more specific, but harder to maintain
# - Balance specificity with usability
```