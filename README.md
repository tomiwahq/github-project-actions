# GitHub Projects Actions

A collection of reusable GitHub Actions workflows for [GitHub Projects](https://github.com/features/issues). Each action is self-contained and can be copied directly into your repository.

## Available Actions

### Project Item Management
- **[Add Issue to Project on Label](./actions/add-issue-to-project-on-label)** - Automatically adds issues to a project when a specific label is applied
- **[Update Project Item on PR Merge](./actions/update-project-on-pr-merge)** - Updates project item status when a pull request is merged
- **[Auto-Close Project Item](./actions/auto-close-project-item)** - Automatically marks project items as done when associated issues are closed

### Project Field Updates
- **[Update Project Fields from Labels](./actions/update-fields-from-labels)** - Syncs project field values based on issue/PR labels

### Project Synchronization
- **[Sync Items Between Projects](./actions/sync-items-between-projects)** - Keeps project items synchronized across multiple projects
- **[Create Project Item from Milestone](./actions/create-item-from-milestone)** - Automatically creates project items when milestones are created

## Usage

Each action includes:
- A complete workflow YAML file ready to use
- A detailed README with setup instructions
- Required configuration explained
- Example configurations

Simply copy the workflow file (and any related files) from the action folder into your repository's `.github/workflows/` directory.

## Requirements

All actions require:
- A GitHub Personal Access Token (PAT) with appropriate scopes or use `GITHUB_TOKEN`
- Target project number or ID
- Appropriate repository permissions

## Contributing

Found a useful GitHub Projects workflow pattern? Feel free to contribute!

## License

MIT License - feel free to use these workflows in your projects.
