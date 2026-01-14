# CLAUDE.md

This file provides guidance to Claude Code when working with the Second Brain system.

## Project Overview

Second Brain is a **personal knowledge management automation system** that:
1. Captures thoughts via iMessage to self
2. Classifies captures using Claude Code
3. Routes to appropriate Obsidian folders (Projects, Ideas, People, Tasks)
4. Provides daily/weekly digests with iMessage notifications

**Version:** 1.1.0
**License:** MIT
**Platform:** macOS only

## Repository Structure

```
second_brain/
├── CLAUDE.md              # AI assistant instructions (this file)
├── README.md              # User-facing documentation
├── UPDATES.md             # Repository analysis report
├── LICENSE                # MIT License
├── config.yaml            # Base configuration (placeholder values)
├── config.local.yaml      # Personal overrides (gitignored)
├── scripts/
│   ├── imessage_capture.py    # Core: monitors iMessage, writes captures
│   ├── process_inbox.py       # Core: classifies and routes captures
│   ├── send_feedback.py       # Sends iMessage for unclear captures
│   ├── generate_plists.py     # Generates launchd plist files
│   ├── audit_log.py           # Security audit logging module
│   ├── setup.py               # Interactive setup wizard
│   ├── upgrade.py             # Post-git-pull upgrade handler
│   ├── diagnose.py            # System diagnostics tool
│   └── uninstall.py           # Clean uninstall script
├── .claude/commands/
│   ├── process-inbox.md       # /process-inbox command
│   ├── daily-digest.md        # /daily-digest command
│   └── weekly-review.md       # /weekly-review command
└── docs/
    └── installation.md        # Detailed installation guide
```

## Configuration

### Config Files

- **`config.yaml`** - Base configuration with placeholder values (committed)
- **`config.local.yaml`** - Personal overrides with actual values (gitignored)

Scripts load both files using `deep_merge()`, with local overrides taking precedence.

### Key Config Sections

| Section | Purpose |
|---------|---------|
| `handles` | Phone numbers and emails to monitor for self-messages |
| `paths.vault` | Obsidian vault root path |
| `paths.inbox` | Inbox folder (relative to vault) |
| `categories` | Category definitions with path, keywords, description |
| `frequencies` | Capture and processor intervals (seconds) |
| `schedule` | Daily digest and weekly review times |
| `user` | macOS username and home directory |
| `claude` | Claude executable path |
| `feedback` | Enable/disable feedback messages |

### Example Local Config

```yaml
handles:
  - "+15551234567"
  - "your.email@icloud.com"

paths:
  vault: "~/Library/Mobile Documents/iCloud~md~obsidian/Documents/YourVault"

user:
  username: "yourusername"
  home: "/Users/yourusername"
```

## Classification Categories

Categories are defined in `config.yaml` under the `categories` section with:
- `path`: Destination folder relative to vault
- `keywords`: Trigger words for fix commands
- `description`: What belongs in this category (used by Claude)

| Category | Default Path | Description |
|----------|--------------|-------------|
| `people` | `Second Brain/People/` | Info about a person, relationship updates |
| `projects` | `Second Brain/Projects/` | Multi-step work, ongoing tasks |
| `ideas` | `Second Brain/Ideas/` | Thoughts, insights, concepts |
| `admin` | `Second Brain/Admin/` | Simple errands, one-off items (alias: "tasks") |
| `needs_review` | Stays in Inbox | Unclear classification, low confidence |

## Core Scripts

### imessage_capture.py

**Purpose:** Monitor iMessage database, capture messages to self, write to Obsidian Inbox.

**Key Functions:**
- `fetch_new_messages()` - Query Messages.db for new messages
- `extract_message_text()` - Handle both `text` and `attributedBody` columns
- `write_capture()` - Create markdown file with YAML frontmatter
- `write_fix_command()` - Create fix command file for reclassification
- `sanitize_content()` - Remove prompt injection patterns
- `parse_category_from_text()` - Natural language category parsing

**State:** Tracks last processed timestamp in `~/.imessage-capture/last_processed`

### process_inbox.py

**Purpose:** Classify and route captures from Inbox to destination folders.

**Key Functions:**
- `find_unprocessed_items()` - Scan for `processed: false` files
- `classify_with_claude()` - Send text to Claude, get JSON back
- `file_to_destination()` - Move file, update frontmatter, archive original
- `process_fix_command()` - Handle reclassification requests
- `append_to_inbox_log()` - Log classification results
- `send_feedback_messages()` - Notify user of unclear captures

**Flow:**
1. Check for unprocessed items (exit early if none)
2. Wait 10s for iCloud sync
3. For each file: classify with Claude, route to destination
4. Archive processed files to `Inbox/Processed/`
5. Send feedback for `needs_review` items

### audit_log.py

**Purpose:** Silent security audit logging for forensics.

**Storage:** `~/.second_brain-audit/audit-YYYY-WWW.jsonl`

**Usage:**
```python
from audit_log import audit_log
audit_log("process_inbox", "classify", file_count=5, category="projects")
```

**CLI:** `python scripts/audit_log.py [days]` for summaries

## Frontmatter Conventions

### Unprocessed Capture

```yaml
---
captured: 2026-01-10T06:33:00+00:00
source: imessage
imessage_guid: 4414CCC3-0A91-465F-A529-41620B9363CD
type: capture
processed: false
---
```

### Processed Capture

```yaml
---
captured: 2026-01-10T06:33:00+00:00
source: imessage
imessage_guid: 4414CCC3-0A91-465F-A529-41620B9363CD
type: capture
processed: true
classified_as: projects
destination: Second Brain/Projects/Q1-Report/
classified_at: 2026-01-10T06:38:00+00:00
confidence: 0.92
name: Q1 Report
---
```

### Fix Command

```yaml
---
captured: 2026-01-10T06:40:00+00:00
source: imessage
imessage_guid: ABC123...
type: fix_command
target_category: tasks
reply_to_guid: 4414CCC3-0A91-465F-A529-41620B9363CD
processed: false
---
```

### Needs Review

```yaml
---
captured: 2026-01-10T06:33:00+00:00
source: imessage
imessage_guid: XYZ789...
type: capture
processed: false
needs_review: true
classified_at: 2026-01-10T06:38:00+00:00
confidence: 0.45
review_reason: "Ambiguous content - could be task or idea"
---
```

## Fix Mechanism

Users can correct misclassifications via iMessage:

### Reply-Based Fix (Recommended)

1. Long-press or swipe on the message in iMessage
2. Reply with the target category using natural language:
   - Direct: `tasks`, `people`, `projects`, `ideas`
   - Phrases: `move to tasks`, `should be people`, `this is an idea`
3. No "fix:" prefix needed - any reply is automatically a fix command
4. The system uses `reply_to_guid` to find the matching capture by `imessage_guid`

### Reply to Feedback Fix

When unclear captures generate feedback messages like:
```
[SB:ABC123...] Unclear: "remember the thing". Reply: tasks/people/projects/ideas
```

Reply with the category. The GUID is extracted from `[SB:GUID]` to target the correct capture.

### Legacy Fix (Most Recent)

Send a new message with "fix:" prefix:
```
fix: people
fix: projects
fix: ideas
fix: admin  (or fix: tasks)
```

This fixes the most recent entry in Inbox-Log.md.

## Commands

### /process-inbox

Classify and route unprocessed captures from Obsidian Inbox.

- Reads categories from config
- Classifies using Claude (returns JSON)
- Routes to destination folders
- Archives to `Inbox/Processed/`
- Updates `Inbox-Log.md`

### /daily-digest

Generate daily summary of tasks, projects, and people follow-ups.

- Scans Tasks/, Projects/, People/ folders
- Creates `Reports/Daily-Digest-YYYYMMDD.md`
- Sends iMessage notification with Obsidian deep link

### /weekly-review

Generate weekly review analyzing captures, projects, and patterns.

- Analyzes Inbox-Log.md for last 7 days
- Identifies stalled projects
- Creates `Reports/Weekly-Review-YYYYMMDD.md`
- Sends iMessage notification with Obsidian deep link

## Date and Time Conventions

- **Frontmatter timestamps:** ISO 8601 with timezone (`2026-01-10T06:33:00+00:00`)
- **Content dates:** YYYYMMDD format (`20260110`)
- **Log headers:** YYYYMMDD format
- **Log time column:** HH:MM in local timezone
- **Report filenames:** `Daily-Digest-YYYYMMDD.md`, `Weekly-Review-YYYYMMDD.md`

## Launchd Jobs

| Job Label | Trigger | Script/Command |
|-----------|---------|----------------|
| `com.secondbrain.imessage-capture` | Every 60s, RunAtLoad | `~/Applications/iMessageCapture.app` |
| `com.secondbrain.inbox-processor` | WatchPaths, 30min fallback | `scripts/process_inbox.py` |
| `com.secondbrain.daily-digest` | Calendar 7:00 AM | `claude --print /daily-digest` |
| `com.secondbrain.weekly-review` | Calendar Sunday 4 PM | `claude --print /weekly-review` |

## Important Paths

| Path | Purpose |
|------|---------|
| `~/.imessage-capture/` | State files and capture logs |
| `~/.imessage-capture/last_processed` | Timestamp of last processed message |
| `~/.second_brain-audit/` | Security audit logs |
| `~/Library/LaunchAgents/com.secondbrain.*.plist` | Launchd job definitions |
| `~/Applications/iMessageCapture.app` | Automator wrapper for FDA |
| `~/Library/Messages/chat.db` | iMessage database (read-only) |

## Security Features

### Input Sanitization

`imessage_capture.py` applies `sanitize_content()` to filter:
- Code fences that could escape context
- Instruction override patterns ("ignore previous instructions")
- System prompt markers

Filtered content is marked visibly in captures for transparency.

### Audit Logging

All Claude invocations and file operations are logged to `~/.second_brain-audit/`:
- Weekly rotation: `audit-YYYY-WWW.jsonl`
- Includes: skill, operation, timestamps, metadata
- Review with: `python scripts/audit_log.py 7`

### System Message Filtering

Messages starting with `[SB` are treated as system messages and not captured. This prevents feedback messages from being re-ingested.

## Development Workflow

### Adding a New Category

1. Edit `config.yaml` (or `config.local.yaml`):
   ```yaml
   categories:
     new_category:
       path: "Second Brain/NewCategory"
       keywords: ['new', 'newcategory']
       description: "Description for Claude classification"
   ```

2. Create the folder in your vault

3. Regenerate plists if path changed:
   ```bash
   python3 scripts/generate_plists.py
   ```

### Testing Changes

```bash
# Run diagnostics
python3 scripts/diagnose.py

# Test capture manually
python3 scripts/imessage_capture.py

# Test classification manually
python3 scripts/process_inbox.py
```

### After Git Pull

```bash
python3 scripts/upgrade.py
```

This regenerates plists, reinstalls jobs, updates commands, and runs diagnostics.

## Troubleshooting

### Common Issues

1. **Captures not appearing**
   - Check `launchctl list | grep imessage-capture`
   - Check `~/.imessage-capture/launchd-error.log`
   - Verify Full Disk Access for Automator app

2. **Classification failing**
   - Test: `claude --print "test"`
   - Check `~/.imessage-capture/inbox-processor-error.log`
   - May need `claude setup-token` for long-lived auth

3. **Fix command not working**
   - For reply fixes: verify original has `imessage_guid` in frontmatter
   - For legacy fixes: check Inbox-Log.md has recent entry

4. **Feedback not sending**
   - Check Automation permissions in System Settings
   - Terminal needs permission to control Messages

### Diagnostic Commands

```bash
# Full system check
python3 scripts/diagnose.py

# Check launchd jobs
launchctl list | grep secondbrain

# View recent logs
tail ~/.imessage-capture/*.log

# Review audit logs
python3 scripts/audit_log.py 7
```

## Code Conventions

### Python Style

- Use `Path` from pathlib for all paths
- Use `yaml.safe_load()` for YAML parsing
- Use `datetime.now().astimezone().isoformat()` for timestamps
- Use `deep_merge()` for config combination
- Functions should have docstrings

### Markdown Files

- YAML frontmatter with `---` delimiters
- ISO 8601 timestamps in frontmatter
- YYYYMMDD dates in content
- Wiki-links for Obsidian (`[[path/to/file]]`)

### Error Handling

- Log errors but don't crash the pipeline
- Use `audit_log()` for security-relevant events
- Print to stderr for launchd error logs

## Credits

Based on the [Second Brain Build Guide](https://natesnewsletter.substack.com/p/bridge-the-ai-implementation-gap) by Nate B. Jones.

Adapted for a local-first approach using iMessage, Obsidian, and Claude Code.
