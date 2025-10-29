# Create Project Item from Milestone

Automatically creates project items when milestones are created or when issues are added to milestones.

## What It Does

When an issue or pull request is added to a milestone, this workflow automatically adds it to your project. You can also set milestone-specific field values.

## Setup

1. Copy `.github/workflows/create-from-milestone.yml` to your repository
2. Configure your project ID
3. Optionally configure milestone-to-field mappings

## Configuration

```yaml
const projectId = 'YOUR_PROJECT_ID';
const milestoneMappings = {
  'v1.0.0': { status: 'Active Sprint', team: 'Frontend' },
  'Bug Fixes': { status: 'In Progress', priority: 'High' }
};
```

## Features

- Automatically adds items when added to milestone
- Optional: Set project field values based on milestone name
- Works with all milestone types
- Can configure different mappings per milestone

## Use Cases

- Sprint planning automation
- Release tracking
- Milestone-based project organization
