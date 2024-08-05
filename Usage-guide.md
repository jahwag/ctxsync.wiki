# ClaudeSync Quick Reference

### Commands

| Task                | Command                                      |
|---------------------|----------------------------------------------|
| **Login**           | `claudesync api login claude.ai`             |
| **Select Org**      | `claudesync organization select`             |
| **Select Project**  | `claudesync project select`                  |
| **Create Project**  | `claudesync project create`                  |
| **Sync Files**      | `claudesync sync`                            |
| **Check Status**    | `claudesync status`                          |
| **List Files**      | `claudesync ls`                              |

For more, see [Advanced Features](link-to-advanced-features).

### Configuration

| Task                      | Command                                |
|---------------------------|----------------------------------------|
| **View Config**           | `claudesync config ls`                 |
| **Set Config**            | `claudesync config set <key> <value>`  |
| **Get Config**            | `claudesync config get <key>`          |

**Key Options:**
- `upload_delay` (seconds)
- `max_file_size` (bytes)
- `two_way_sync` (true/false)

**Example:**
```
claudesync config set upload_delay 0.5
```

### Ignore Rules
Create a `.claudeignore` file to specify files/patterns to ignore (similar to `.gitignore`).

**Example `.claudeignore`:**
```
*.log
temp/
secrets.txt
```

For more, see [Advanced Features](advanced-features).