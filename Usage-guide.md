
# Basic Usage

This guide will walk you through the fundamental operations of ClaudeSync.

## Logging In

Before you can start syncing, you need to log in to your Claude.ai account:

```
claudesync api login claude.ai
```

Follow the prompts to enter your credentials.

## Selecting an Organization

If you have multiple organizations, select the one you want to work with:

```
claudesync organization select
```

## Selecting or Creating a Project

Choose an existing project or create a new one:

```
claudesync project select
```
or
```
claudesync project create
```

## Syncing Files

To start syncing your files:

```
claudesync sync
```

This command will sync files between your local directory and the selected Claude.ai project.

## Viewing Sync Status

To check the current sync status:

```
claudesync status
```

## Listing Remote Files

To see files in your Claude.ai project:

```
claudesync ls
```

For more advanced usage and options, refer to our [Advanced Features](link-to-advanced-features) page.

---

# Configuration

ClaudeSync offers various configuration options to customize its behavior.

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

## Important Configuration Options

- `upload_delay`: Set delay between file uploads (in seconds)
- `max_file_size`: Maximum file size for syncing (in bytes)
- `two_way_sync`: Enable/disable experimental two-way sync (true/false)

Example:
```
claudesync config set upload_delay 0.5
```

## Custom Ignore Rules

Create a `.claudeignore` file in your project directory to specify files or patterns to ignore during sync. The syntax is similar to `.gitignore`.

Example `.claudeignore`:
```
*.log
temp/
secrets.txt
```

For more detailed configuration options, see our [Advanced Configuration](link-to-advanced-configuration) guide.
