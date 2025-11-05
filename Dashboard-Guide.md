# Dashboard Guide

Complete guide to using the Project Governance Dashboard for portfolio management and monitoring.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Dashboard Tabs](#dashboard-tabs)
- [Key Widgets](#key-widgets)
- [Filtering and Search](#filtering-and-search)
- [Exporting Data](#exporting-data)
- [User Roles and Permissions](#user-roles-and-permissions)
- [Best Practices](#best-practices)

---

## Overview

The governance dashboard provides real-time visibility into:
- Portfolio health and performance
- Resource utilization and capacity
- Compliance status
- Strategic analytics and recommendations

**Access**: `https://governance.eucom.mil`

**Authentication**: Uses CAC or PKI certificate

---

## Dashboard Tabs

### 1. Portfolio Tab

**Purpose**: Overview of all projects and portfolio health

**Key Metrics**:
- Total Active Projects: 24
- On-Time Delivery Rate: 82%
- Budget Performance: 96%
- Resource Utilization: 84%

**Widgets**:
- Project Status Distribution (pie chart)
- Projects by Category (bar chart)
- Timeline Gantt Chart
- Budget vs Actual (trend line)

**Actions**:
- View project details
- Filter by status, office, fiscal year
- Export project list

### 2. Resources Tab

**Purpose**: Resource allocation and capacity planning

**Key Metrics**:
- Total Personnel: 42
- Average Utilization: 84%
- Over-Allocated: 3 people
- Underutilized: 5 people

**Widgets**:
- Utilization Heatmap
- Resource Allocation Timeline
- Capability Coverage Map
- Availability Forecast (3-6 months)

**Actions**:
- View person details
- Adjust allocations
- Identify gaps
- Plan hiring

### 3. Governance Tab

**Purpose**: Workflow status and decision tracking

**Key Metrics**:
- Pending Approvals: 5
- Compliance Violations: 2
- SLA Performance: 94%
- Avg Approval Time: 4.2 days

**Widgets**:
- Approval Pipeline (kanban)
- Compliance Status Dashboard
- Decision History
- Active Alerts

**Actions**:
- Review pending items
- Approve/reject proposals
- View decision rationale
- Escalate issues

### 4. Analytics Tab

**Purpose**: Strategic insights and recommendations

**Key Metrics**:
- Bottlenecks Detected: 4
- Consolidation Opportunities: $150K savings
- Success Patterns: 12 identified
- Predicted Delays: 2 projects

**Widgets**:
- Bottleneck Analysis
- Pattern Mining Results
- ROI Opportunities
- Predictive Analytics

**Actions**:
- Review recommendations
- Prioritize action items
- Export reports
- Drill into details

---

## Key Widgets

### Portfolio Health Widget

```
┌──────────────────────────────────────────────────────────┐
│  Portfolio Health                              Score: 82  │
├──────────────────────────────────────────────────────────┤
│                                                            │
│  ████████████████████░░░░░  82/100                       │
│                                                            │
│  ✓ On-Time Delivery: 82%                                 │
│  ✓ Budget Performance: 96%                                │
│  ⚠ Resource Utilization: 92% (High)                      │
│  ✓ Compliance: 91%                                        │
│                                                            │
│  [View Details]                                           │
│                                                            │
└──────────────────────────────────────────────────────────┘
```

### Utilization Heatmap Widget

```
┌──────────────────────────────────────────────────────────┐
│  Resource Utilization Heatmap                     June '26│
├──────────────────────────────────────────────────────────┤
│                                                            │
│  Person           | W1 | W2 | W3 | W4 | Avg              │
│  ----------------|----|----|----|----|-----              │
│  Jane Doe        | 🟢 | 🟢 | 🟠 | 🟠 | 85%              │
│  Mike Chen       | 🔴 | 🔴 | 🔴 | 🟠 | 105% ⚠️         │
│  Sarah Johnson   | 🟢 | 🟢 | 🟢 | 🟢 | 60%              │
│  Alex Thompson   | 🟢 | 🟢 | 🟠 | 🟠 | 80%              │
│                                                            │
│  Legend: 🟢 <75% 🟠 75-95% 🔴 >95%                       │
│                                                            │
└──────────────────────────────────────────────────────────┘
```

### Approval Pipeline Widget

```
┌──────────────────────────────────────────────────────────┐
│  Project Approval Pipeline                                │
├──────────────────────────────────────────────────────────┤
│                                                            │
│  Submitted    Tech Review    Committee    Approved        │
│  ┌─────┐     ┌─────┐        ┌─────┐     ┌─────┐        │
│  │  3  │ →   │  2  │   →    │  1  │  →  │  8  │        │
│  └─────┘     └─────┘        └─────┘     └─────┘        │
│                                                            │
│  [Fleet Portal] - Tech Review - Due: 2 days               │
│  [Asset Track] - Committee - Due: 5 days                  │
│  [Supply Chain] - Submitted - Due: 3 days                 │
│                                                            │
│  [View All]                                               │
│                                                            │
└──────────────────────────────────────────────────────────┘
```

### Bottleneck Alert Widget

```
┌──────────────────────────────────────────────────────────┐
│  Active Bottlenecks                              🔴 HIGH  │
├──────────────────────────────────────────────────────────┤
│                                                            │
│  🚨 Security Engineer Shortage                           │
│     Demand: 8 projects | Supply: 2 engineers             │
│     Utilization: 400%                                     │
│     Impact: 8 projects delayed avg 45 days               │
│     [View Details] [View Recommendations]                │
│                                                            │
│  ⚠️ IL6 Environment Capacity                             │
│     Utilization: 100%                                     │
│     Waiting: 3 projects                                   │
│     [View Details]                                        │
│                                                            │
└──────────────────────────────────────────────────────────┘
```

---

## Filtering and Search

### Global Search

Located in top navigation bar:

**Search by**:
- Project name
- Personnel name
- Tag (e.g., "Vue", "FastAPI")
- Office (e.g., "N4", "J6")

**Examples**:
- `"Fleet"` → Finds all projects with "Fleet" in name
- `tag:Vue` → Finds all projects using Vue framework
- `office:N4` → Finds all N4 projects
- `status:Active` → Filters to active projects only

### Advanced Filters

**Filter Panel** (left sidebar):

**Project Filters**:
- Status: Active, Completed, Delayed, etc.
- Fiscal Year: 2024, 2025, 2026
- Office: N4, J6, J2, etc.
- Budget Range: $0-100K, $100K-500K, $500K+
- Tags: Multi-select from ontology

**Personnel Filters**:
- Office
- Capability Tags
- Availability: Available, Partially Available, Fully Allocated
- Utilization: <50%, 50-85%, >85%

**Date Range Filters**:
- Custom date range picker
- Presets: This Month, This Quarter, This FY

---

## Exporting Data

### Export Project List

**Steps**:
1. Navigate to Portfolio tab
2. Apply desired filters
3. Click "Export" button
4. Select format: Excel, CSV, or PDF
5. Choose fields to include
6. Click "Download"

**Available Formats**:
- **Excel** (.xlsx): Full data with formatting
- **CSV**: Raw data for analysis
- **PDF**: Formatted report for presentations

**Included Fields** (customizable):
- Project name, description
- Status, fiscal year
- Budget, timeline
- Tags
- Assigned resources
- Progress metrics

### Export Reports

**Quarterly Reports**:
1. Navigate to Analytics tab
2. Select "Quarterly Reports"
3. Choose quarter/year
4. Click "Export Report"
5. PDF report generated with:
   - Executive summary
   - Portfolio analysis
   - Bottlenecks
   - Recommendations

**Ad-Hoc Reports**:
- Custom date ranges
- Specific projects or offices
- Filtered by tags or categories

---

## User Roles and Permissions

### Role: Executive

**Access**:
- View all tabs
- Read-only access to all projects
- Approve high-value/high-risk projects
- Export all reports

**Typical Users**: CIO, Directors, Program Managers

### Role: Project Manager

**Access**:
- View Portfolio and Resources tabs
- Edit own projects only
- Request resources
- View analytics for own projects

**Typical Users**: Project leads, team leads

### Role: Resource Manager

**Access**:
- Full access to Resources tab
- View all projects
- Manage allocations
- Resolve contentions
- Approve resource requests

**Typical Users**: HR, Resource coordinators

### Role: Reviewer

**Access**:
- View Governance tab
- Approve/reject proposals
- Request modifications
- View compliance status

**Typical Users**: Technical Architecture Board, Security reviewers

### Role: Viewer

**Access**:
- Read-only access to Portfolio tab
- Limited to own office/projects
- Cannot export

**Typical Users**: Stakeholders, interested parties

---

## Best Practices

### For Executives

1. **Focus on Portfolio and Analytics tabs**
2. **Review active alerts weekly**
3. **Check SLA performance monthly**
4. **Use trend charts for decision-making**
5. **Export monthly reports for leadership meetings**

### For Resource Managers

1. **Monitor utilization heatmap daily**
2. **Address over-allocations immediately**
3. **Plan 3-6 months ahead using forecasts**
4. **Track capability gaps**
5. **Use resource allocation timeline for planning**

### For Project Managers

1. **Keep project details updated**
2. **Monitor team utilization**
3. **Address compliance violations promptly**
4. **Update risks regularly**
5. **Use similar project insights for planning**

---

## Troubleshooting

### Common Issues

**Dashboard not loading?**
- Clear browser cache
- Check network connection
- Verify CAC/PKI certificate is valid
- Try different browser (Chrome, Edge recommended)

**Data seems outdated?**
- Check refresh interval (default: 5 minutes)
- Manually refresh: Click refresh icon or press F5
- Some analytics update hourly (check timestamp)

**Can't see certain projects?**
- Check active filters
- Verify you have permissions for those projects
- Some projects may be restricted by classification

**Export failing?**
- Try reducing date range
- Reduce number of included fields
- Check browser allows downloads
- Contact support if >1000 projects

---

## Support & Feedback

**Help**: Click ? icon in top-right corner  
**Support Email**: governance-support@eucom.mil  
**Feedback**: Use feedback button to suggest improvements  
**Training**: Monthly dashboard training sessions (check calendar)

**Quick Links**:
- [Video Tutorial](https://training.eucom.mil/governance-dashboard)
- [FAQ](https://wiki.eucom.mil/governance/faq)
- [Release Notes](https://wiki.eucom.mil/governance/releases)

---

## Related Documentation

- [Tagging System Overview](Tagging-System-Overview) - Understanding tags
- [Governance Workflows](Governance-Workflows) - How approvals work
- [Resource Management](Resource-Management) - Resource allocation details
- [Analytics & Intelligence](Analytics-Intelligence) - Understanding insights

---

*Last Updated: 2026-07-01 | Dashboard Version: 2.0*
