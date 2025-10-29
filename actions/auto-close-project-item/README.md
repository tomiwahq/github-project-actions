# Auto-Close Project Item

Automatically marks project items as done when their associated issues are closed.

## What It Does

When an issue is closed (by any means), this workflow automatically updates the associated project item to mark it as done or closed, keeping your project board in sync with your issues.

## Setup

1. Copy `.github/workflows/auto-close-item.yml` to your repository
2. Configure your project ID and closed status
3. Works automatically with issues linked to your project

## Configuration

Set these in your workflow:
- `PROJECT_ID`: Your GitHub Project ID
- `CLOSED_STATUS`: The status value to use when closing (e.g., "Done", "Closed", "Complete")

## Features

- Automatic triggering on issue close
- Updates project item status field
- Works with issues linked via labels or manual addition
- Supports multiple status field configurations

## Customization

Change the `CLOSED_STATUS` constant to match your project's status field options.

You can also customize this to trigger on other events like issue assignments or milestone completions.
