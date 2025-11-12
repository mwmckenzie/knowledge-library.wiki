# Deprecated

```yaml
# Deprecated Tags

Track tags that have been deprecated, their replacements, and sunset dates.

# ============================================================================
# DEPRECATION POLICY
# ============================================================================
#
# Process:
# 1. Add tag to this file with deprecation date
# 2. Specify replacement tag
# 3. Set sunset date (typically 6-12 months after deprecation)
# 4. Communicate to all users
# 5. Support migration during grace period
# 6. Remove from ontology.yaml after sunset
# 7. Keep in this file for historical reference
#
# Tags in this file will generate warnings when validated but remain valid
# until sunset date.

deprecated: []

# ============================================================================
# EXAMPLE FORMAT (for future use)
# ============================================================================
#
# - tag: "Frameworks.FrontEnd.AngularJS"
#   deprecated_date: "2024-01-15"
#   replacement: "Frameworks.Development.FrontEnd.Angular"
#   sunset_date: "2025-01-15"
#   reason: "AngularJS reached end of life in January 2022"
#   migration_notes: |
#     Migrate to modern Angular (v16+). Key differences:
#     - Component-based architecture
#     - TypeScript required
#     - Different module system
#   affected_projects: 3
#   contact: "tech-lead@example.com"
#
# - tag: "Personnel.Developer"
#   deprecated_date: "2024-11-12"
#   replacement: "Personnel.Development.*"
#   sunset_date: "2025-05-12"
#   reason: "Changed to activity-based classification"
#   migration_notes: |
#     Replace with specific activity:
#     - Personnel.Developer → Personnel.Development.FrontEnd.* (for frontend)
#     - Personnel.Developer → Personnel.Development.BackEnd.* (for backend)
#     - Personnel.Developer → Personnel.Development.FullStack (for both)
#   affected_projects: 12
#   migration_script: "scripts/migrate-developer-tags.sh"

# ============================================================================
# VERSION 1.0 DEPRECATED TAGS (Migration from 9-root to 6-root)
# ============================================================================
#
# These tags were deprecated in the v2.0.0 major version change.
# They are no longer valid and should not be used.
# This section is for historical reference only.
#
# Root-Level Changes:
# - Project.* → Removed (projects are containers, not classification)
# - Tooling.* → Moved to Frameworks.Infrastructure.*
# - System.* → Under evaluation
# - Process.* → Renamed to Governance.*
# - DataModel.* → Renamed to Data.*

# ============================================================================
# SUNSET SCHEDULE
# ============================================================================
#
# Upcoming sunsets (tags will be removed from this file):
# - None scheduled
#
# Recently sunset (removed from active use):
# - Project.* (sunset 2024-11-12, major version change)
# - Tooling.* (sunset 2024-11-12, absorbed into Frameworks.Infrastructure)

# ============================================================================
# MIGRATION SUPPORT
# ============================================================================
#
# Automated Migration Tools:
# - None currently (clean slate with v2.0.0)
#
# Manual Migration Guides:
# - See docs/Migration-Guide.md (when needed)
#
# Support Contact:
# - Email: ontology-support@example.com
# - Documentation: /docs/Current-Tag-Model.md

# ============================================================================
# STATISTICS
# ============================================================================
#
# Currently Deprecated: 0 tags
# Pending Sunset: 0 tags
# Historical Deprecations: ~20 tags (from v1.0 → v2.0 migration)
# Average Deprecation Duration: 6 months
```