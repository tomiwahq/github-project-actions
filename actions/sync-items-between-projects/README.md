# Sync Items Between Projects

Keeps project items synchronized across multiple GitHub Projects.

## What It Does

When an item is added to one project, this workflow automatically adds it to another project (typically a backup, archive, or organizational project).

## Setup

1. Copy `.github/workflows/sync-projects.yml` to your repository
2. Configure source and target project IDs
3. Set any field mappings if needed

## Configuration

```yaml
const sourceProjectId = 'SOURCE_PROJECT_ID'; // Main project
const targetProjectId = 'TARGET_PROJECT_ID'; // Project to sync to
const syncDirection = 'forward'; // forward, backward, or both
```

## Use Cases

- Archive completed items to a separate project
- Mirror important items to a team project
- Sync between organization and repository projects
- Create project backups

## Features

- Bidirectional sync support
- Field value mapping
- Prevents duplicate items
- Configurable sync triggers
