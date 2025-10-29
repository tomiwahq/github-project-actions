# Update Project Fields from Labels

Automatically updates project field values based on labels applied to issues and pull requests.

## What It Does

When labels are applied to issues or PRs, this workflow automatically updates corresponding project fields. For example, adding a `priority-high` label can update a Priority field in your project.

## Setup

1. Copy `.github/workflows/update-fields-from-labels.yml` to your repository
2. Configure the label-to-field mapping in the workflow
3. Set your project ID

## Configuration

Map labels to project fields:

```yaml
const labelMappings = {
  'priority-high': { field: 'Priority', value: 'High' },
  'priority-low': { field: 'Priority', value: 'Low' },
  'team-frontend': { field: 'Team', value: 'Frontend' },
  'team-backend': { field: 'Team', value: 'Backend' }
};
```

## Features

- Supports both issues and pull requests
- Can update multiple fields from a single label
- Automatic syncing when labels change
- Works with all project field types (text, select, date, etc.)

## Use Cases

- Team assignment from labels
- Priority setting from label names
- Category/component assignment
- Sprint or iteration tracking
