# API Reference

Complete REST API documentation for the Project Governance & Tagging System.

**Base URL**: `https://api.governance.eucom.mil/api` (Production)  
**Base URL**: `https://localhost:5001/api` (Development)

**Version**: 2.0  
**Authentication**: Bearer token (JWT)

---

## 📋 Table of Contents

- [Authentication](#authentication)
- [Projects API](#projects-api)
- [Personnel API](#personnel-api)
- [Resource Allocations API](#resource-allocations-api)
- [Governance API](#governance-api)
- [Analytics API](#analytics-api)
- [Tags & Ontology API](#tags--ontology-api)
- [Error Handling](#error-handling)

---

## Authentication

All API requests require authentication via JWT bearer token.

### Obtain Token

```http
POST /auth/login
Content-Type: application/json
```

**Request Body**:
```json
{
  "username": "john.doe@eucom.mil",
  "password": "your-password"
}
```

**Response** (200 OK):
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```

### Using Token

Include the token in the `Authorization` header:

```http
GET /projects
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

---

## Projects API

### List Projects

```http
GET /projects
```

**Query Parameters**:
- `status` (optional): Filter by status (Active, Completed, etc.)
- `fiscal_year` (optional): Filter by fiscal year
- `tags` (optional): Comma-separated list of tags
- `page` (optional): Page number (default: 1)
- `pageSize` (optional): Items per page (default: 20, max: 100)

**Response** (200 OK):
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "name": "Fleet Workflow Modernization",
      "description": "Modernize fleet management workflows",
      "sponsor_office": "N4",
      "status": "Active",
      "fiscal_year": 2026,
      "tags": [
        "Project.Modernization.Workflow",
        "Frameworks.FrontEnd.Vue",
        "Frameworks.BackEnd.FastAPI"
      ],
      "created_at": "2026-01-15T00:00:00Z",
      "updated_at": "2026-06-20T14:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 42,
    "totalPages": 3
  }
}
```

### Get Project Details

```http
GET /projects/{id}
```

**Response** (200 OK):
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "Fleet Workflow Modernization",
  "description": "Modernize fleet management workflows using Vue 3 and FastAPI",
  "sponsor_office": "N4",
  "status": "Active",
  "fiscal_year": 2026,
  "budget": 450000.00,
  "timeline": {
    "start_date": "2026-02-01",
    "end_date": "2026-08-31",
    "current_phase": "Development"
  },
  "tags": [
    "Project.Modernization.Workflow",
    "Frameworks.FrontEnd.Vue",
    "Frameworks.BackEnd.FastAPI",
    "Process.Methodology.Agile.Scrum"
  ],
  "resources": [
    {
      "person_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "name": "Jane Doe",
      "role": "Frontend Developer",
      "allocation_percent": 80
    }
  ],
  "created_at": "2026-01-15T00:00:00Z",
  "updated_at": "2026-06-20T14:30:00Z"
}
```

### Create Project

```http
POST /projects
Content-Type: application/json
```

**Request Body**:
```json
{
  "name": "Supply Chain Dashboard",
  "description": "Real-time supply chain visibility dashboard",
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
    "Frameworks.BackEnd.FastAPI",
    "Frameworks.Database.PostgreSQL"
  ],
  "requirements": [
    "Personnel.Developer.FrontEnd.Vue",
    "Personnel.Developer.BackEnd.API"
  ]
}
```

**Response** (201 Created):
```json
{
  "id": "a1b2c3d4-e5f6-4a5b-8c7d-9e0f1a2b3c4d",
  "name": "Supply Chain Dashboard",
  "status": "Submitted",
  "assessment": {
    "feasibility_score": 0.88,
    "resource_availability": 0.75,
    "risk_score": 0.32,
    "overall_score": 0.82,
    "recommendation": "Approve - Excellent match with organizational capabilities"
  },
  "workflow_status": "Technical Review",
  "created_at": "2026-06-20T15:00:00Z"
}
```

### Update Project

```http
PUT /projects/{id}
Content-Type: application/json
```

**Request Body**:
```json
{
  "status": "Active",
  "tags": [
    "Project.NewDevelopment.Dashboard",
    "Frameworks.FrontEnd.Vue3",
    "Frameworks.BackEnd.FastAPI"
  ]
}
```

**Response** (200 OK): Updated project object

### Delete Project

```http
DELETE /projects/{id}
```

**Response** (204 No Content)

---

## Personnel API

### List Personnel

```http
GET /personnel
```

**Query Parameters**:
- `tags` (optional): Filter by capability tags
- `available` (optional): Only show available personnel
- `office` (optional): Filter by office

**Response** (200 OK):
```json
{
  "data": [
    {
      "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "name": "Jane Doe",
      "email": "jane.doe@eucom.mil",
      "office": "J6",
      "capability_tags": [
        "Personnel.Developer.FrontEnd.Vue",
        "Personnel.Developer.FrontEnd.React",
        "Frameworks.FrontEnd.Vue3",
        "Tooling.CI_CD.GitLabCI"
      ],
      "current_utilization": 0.85,
      "created_at": "2025-01-10T00:00:00Z"
    }
  ]
}
```

### Get Personnel Details

```http
GET /personnel/{id}
```

**Response** (200 OK):
```json
{
  "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "name": "Jane Doe",
  "email": "jane.doe@eucom.mil",
  "office": "J6",
  "capability_tags": [
    "Personnel.Developer.FrontEnd.Vue",
    "Personnel.Developer.FrontEnd.React"
  ],
  "current_allocations": [
    {
      "project_id": "550e8400-e29b-41d4-a716-446655440000",
      "project_name": "Fleet Workflow Modernization",
      "allocation_percent": 80,
      "start_date": "2026-02-01",
      "end_date": "2026-08-31"
    }
  ],
  "current_utilization": 0.85,
  "availability_forecast": [
    { "month": "2026-07", "available_capacity": 0.20 },
    { "month": "2026-08", "available_capacity": 0.20 },
    { "month": "2026-09", "available_capacity": 1.00 }
  ]
}
```

### Create Personnel Record

```http
POST /personnel
Content-Type: application/json
```

**Request Body**:
```json
{
  "name": "John Smith",
  "email": "john.smith@eucom.mil",
  "office": "J6",
  "capability_tags": [
    "Personnel.Developer.BackEnd.Python",
    "Frameworks.BackEnd.FastAPI",
    "Frameworks.Database.PostgreSQL"
  ]
}
```

**Response** (201 Created): Created personnel object

---

## Resource Allocations API

### List Allocations

```http
GET /allocations
```

**Query Parameters**:
- `personnel_id` (optional): Filter by person
- `project_id` (optional): Filter by project
- `active` (optional): Only active allocations

**Response** (200 OK):
```json
{
  "data": [
    {
      "id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "project_id": "550e8400-e29b-41d4-a716-446655440000",
      "project_name": "Fleet Workflow Modernization",
      "personnel_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "personnel_name": "Jane Doe",
      "allocation_percent": 80,
      "start_date": "2026-02-01",
      "end_date": "2026-08-31",
      "status": "Active",
      "created_at": "2026-01-20T00:00:00Z"
    }
  ]
}
```

### Create Allocation

```http
POST /allocations
Content-Type: application/json
```

**Request Body**:
```json
{
  "project_id": "550e8400-e29b-41d4-a716-446655440000",
  "personnel_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "allocation_percent": 80,
  "start_date": "2026-02-01",
  "end_date": "2026-08-31"
}
```

**Response** (201 Created):
```json
{
  "id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "status": "Active",
  "conflicts": [],
  "created_at": "2026-01-20T10:30:00Z"
}
```

---

## Governance API

### Assess Proposal

```http
POST /governance/assess
Content-Type: application/json
```

**Request Body**:
```json
{
  "project": {
    "name": "New Dashboard",
    "tags": [
      "Project.NewDevelopment.Dashboard",
      "Frameworks.FrontEnd.Vue"
    ],
    "timeline": {
      "start_date": "2026-09-01",
      "end_date": "2027-02-28"
    },
    "budget": 400000
  }
}
```

**Response** (200 OK):
```json
{
  "assessment": {
    "overall_score": 0.82,
    "recommendation": "Approve with Resource Allocation",
    "routing": "Technical Review Committee",
    "technical_feasibility": 0.88,
    "resource_availability": 0.75,
    "risk_score": 0.32,
    "strategic_alignment": 0.85
  },
  "matched_resources": [
    {
      "requirement": "Personnel.Developer.FrontEnd.Vue",
      "match": {
        "person": "Jane Doe",
        "match_score": 0.95,
        "availability": 0.90
      }
    }
  ],
  "similar_projects": [
    {
      "id": "abc123",
      "name": "Supply Chain Dashboard",
      "similarity": 0.87,
      "outcome": "Completed Successfully"
    }
  ]
}
```

### Check Compliance

```http
POST /governance/compliance/check
Content-Type: application/json
```

**Request Body**:
```json
{
  "projectId": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Response** (200 OK):
```json
{
  "projectId": "550e8400-e29b-41d4-a716-446655440000",
  "isCompliant": false,
  "violations": [
    {
      "type": "MissingRequiredTag",
      "severity": "High",
      "description": "Missing required STIG compliance tag",
      "remediation": "Add Environment.Security.STIG.RHEL8"
    }
  ]
}
```

---

## Analytics API

### Get Bottlenecks

```http
GET /analytics/bottlenecks
```

**Response** (200 OK):
```json
{
  "resourceBottlenecks": [
    {
      "capability": "Personnel.Engineer.Security",
      "demand": 8,
      "supply": 2,
      "utilization": "400%",
      "severity": "CRITICAL",
      "affectedProjects": 8
    }
  ],
  "generated_at": "2026-06-20T17:00:00Z"
}
```

### Get Patterns

```http
GET /analytics/patterns
```

**Response** (200 OK):
```json
{
  "patterns": [
    {
      "pattern": "Vue + FastAPI + PostgreSQL",
      "projects": 12,
      "success_rate": 0.92,
      "avg_completion_days": 145
    }
  ]
}
```

---

## Tags & Ontology API

### Get Ontology

```http
GET /tags/ontology
```

**Response** (200 OK):
```json
{
  "version": "2.0",
  "roots": [
    {
      "name": "Personnel",
      "description": "People, roles, skills, and competencies",
      "children": ["Developer", "Security", "Leadership"]
    }
  ]
}
```

### Validate Tag

```http
POST /tags/validate
Content-Type: application/json
```

**Request Body**:
```json
{
  "tag": "Personnel.Developer.FrontEnd.Vue"
}
```

**Response** (200 OK):
```json
{
  "isValid": true,
  "exists": true,
  "isDeprecated": false
}
```

---

## Error Handling

### Error Response Format

```json
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Project with ID '123' not found",
    "details": {
      "projectId": "123"
    }
  },
  "timestamp": "2026-06-20T15:30:00Z",
  "path": "/api/projects/123"
}
```

### HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK - Success |
| 201 | Created - Resource created |
| 204 | No Content - Success, no body |
| 400 | Bad Request - Invalid input |
| 401 | Unauthorized - Authentication required |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource doesn't exist |
| 409 | Conflict - Resource conflict |
| 429 | Too Many Requests - Rate limit exceeded |
| 500 | Internal Server Error |

---

## Rate Limiting

API requests are limited to:
- 1000 requests per hour per user
- 100 requests per minute per user

Rate limit headers included in responses:
```http
X-Rate-Limit-Limit: 1000
X-Rate-Limit-Remaining: 847
X-Rate-Limit-Reset: 1624291200
```

---

## Pagination

List endpoints support pagination via query parameters:

```http
GET /projects?page=2&pageSize=50
```

Response includes pagination metadata:

```json
{
  "data": [ /* ... */ ],
  "pagination": {
    "page": 2,
    "pageSize": 50,
    "totalItems": 156,
    "totalPages": 4
  }
}
```

---

## Related Documentation

- [Implementation Guide](Implementation-Guide) - Setting up the API
- [Examples & Templates](Examples-Templates) - Code examples
- [Governance Workflows](Governance-Workflows) - Workflow behavior

---

*Last Updated: 2026-07-01 | API Version: 2.0*
