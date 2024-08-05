# Basic Usage

## Logging In

Log in to your Claude.ai account:
```
claudesync api login claude.ai
```
Follow the prompts to enter your credentials.

## Selecting an Organization

Select your desired organization:
```
claudesync organization select
```

## Selecting or Creating a Project

Choose or create a project:
```
claudesync project select
```
or
```
claudesync project create
```

## Syncing Files

Sync files:
```
claudesync sync
```

## Viewing Sync Status

Check sync status:
```
claudesync status
```

## Listing Remote Files

List files in your Claude.ai project:
```
claudesync ls
```

For advanced options, see [Advanced Features](link-to-advanced-features).

# Configuration

## Global Configuration

View current configuration:
```
claudesync config ls
```

Set a configuration value:
```
claudesync config set <key> <value>
```

Get a specific configuration value:
```
claudesync config get <key>
```

### Important Configuration Options

- `upload_delay`: Delay between file uploads (in seconds)
- `max_file_size`: Maximum file size for syncing (in bytes)
- `two_way_sync`: Enable/disable two-way sync (true/false)

Example:
```
claudesync config set upload_delay 0.5
```

## Custom Ignore Rules

Use a `.claudeignore` file to specify files/patterns to ignore. Syntax is similar to `.gitignore`.

Example `.claudeignore`:
```
*.log
temp/
secrets.txt
```

For detailed configuration options, see [Advanced Features](advanced-features).