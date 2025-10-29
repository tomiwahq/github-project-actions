# Update Project Item on PR Merge

Automatically updates project item status when a pull request is merged.

## What It Does

When a pull request is merged, this workflow finds the associated project item and updates its status (e.g., moves it to "Done" column or updates status field).

## Setup

1. Copy `.github/workflows/update-on-merge.yml` to your repository
2. Configure your project ID and target status field
3. The workflow automatically handles PRs with the appropriate trigger

## Configuration

Key variables to customize:
- `PROJECT_ID`: Your GitHub Project ID (starts with PVT_kwH)
- Target status: Change the status field value to match your project (Done, Merged, Complete, etc.)

## Workflow Features

- Automatically identifies the project item linked to the merged PR
- Updates the status field to reflect the merge
- Supports both issues and pull requests linked to project items
- Optional: Add a comment or update other fields

## Customization

Update the `statusValue` in the workflow to match your project's status field options.

```yaml
const statusValue = "Done"; // Change to your desired status
```
