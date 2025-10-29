# Add Issue to Project on Label

Automatically adds issues to a GitHub Project when a specific label is applied.

## What It Does

When an issue receives a specific label (e.g., `project-ready`), this workflow automatically adds the issue to your GitHub Project and optionally sets field values.

## Setup

1. Copy `.github/workflows/add-to-project.yml` to your repository
2. Configure the workflow with your project number and label trigger
3. Set the `GITHUB_TOKEN` or use a PAT with project write permissions

## Configuration

```yaml
on:
  issues:
    types: [labeled]

jobs:
  add-to-project:
    runs-on: ubuntu-latest
    if: github.event.label.name == 'project-ready'
    steps:
      - uses: actions/github-script@v7
        with:
          script: |
            const projectId = 'PROJECT_NUMBER'; // Your project number
            const organization = context.repo.owner;
            const fieldValues = {
              Status: 'Todo' // Optional: set project field values
            };
            
            // Add issue to project
            await octokit.graphql(`
              mutation addIssueToProject($issueId: ID!, $projectId: ID!) {
                addProjectV2ItemById(input: {projectId: $projectId, contentId: $issueId}) {
                  item {
                    id
                  }
                }
              }
            `, {
              issueId: context.payload.issue.node_id,
              projectId: projectId
            });
```

## Required Permissions

- `GITHUB_TOKEN` with write access to projects
- Repository write access to issues

## Customization

- Change the trigger label by modifying the `if` condition
- Add field values by querying project fields and setting values after adding the item
- Support for multiple projects by adding additional steps
