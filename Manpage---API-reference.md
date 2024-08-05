# API Reference

## Command Line Interface (CLI) Commands

- `claudesync api login <provider>`: Log in to Claude.ai
- `claudesync api logout`: Log out from the current session
- `claudesync organization select`: Choose an organization
- `claudesync project select`: Select a project
- `claudesync sync`: Synchronize files
- `claudesync ls`: List remote files
- `claudesync config <subcommand>`: Manage configuration

## Configuration Options

- `active_provider`: Current API provider
- `active_organization_id`: ID of the selected organization
- `active_project_id`: ID of the selected project
- `local_path`: Path to local directory for syncing
- `upload_delay`: Delay between file uploads
- `max_file_size`: Maximum file size for syncing
- `two_way_sync`: Enable/disable two-way synchronization
