# Second Brain - Repository Analysis Report

**Generated:** 2026-01-14
**Version:** 1.1.0
**License:** MIT

---

## Executive Summary

Second Brain is a **personal knowledge management automation system** that captures thoughts via iMessage and automatically classifies and routes them to an Obsidian vault. It implements a local-first approach to the "Second Brain" workflow popularized by Nate B. Jones, using:

- **iMessage** instead of Slack for capture
- **Obsidian** instead of Notion for storage
- **Claude Code** instead of Zapier + Claude API for classification

The system is mature and functional, with comprehensive tooling for setup, diagnostics, and maintenance.

---

## Project Overview

### Purpose

Provide a frictionless way to capture thoughts in 5 seconds (via iMessage to self), then have AI automatically classify and organize them into appropriate categories (Projects, Ideas, People, Tasks) within an Obsidian knowledge base.

### Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   iMessage  │────▶│   Inbox/    │────▶│ Claude Code │────▶│ Destination │
│  to self    │     │  (capture)  │     │ (classify)  │     │   folder    │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
       │                                                            │
       │                    ┌─────────────┐                        │
       └───────────────────▶│  fix: xxx   │────────────────────────┘
           (corrections)    └─────────────┘
```

### Technology Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3 |
| Classification | Claude Code (LLM) |
| Storage | Obsidian (Markdown vault) |
| Capture | iMessage (Messages.app database) |
| Automation | macOS launchd |
| Platform | macOS only (uses system APIs) |

---

## Repository Structure

```
second_brain/
├── CLAUDE.md              # AI assistant instructions
├── README.md              # Project documentation
├── LICENSE                # MIT License
├── config.yaml            # Base configuration (placeholder values)
├── config.local.yaml      # Personal overrides (gitignored)
├── scripts/
│   ├── setup.py           # Interactive setup wizard (8 steps)
│   ├── upgrade.py         # Post-git-pull upgrade handler
│   ├── diagnose.py        # Diagnostic tool (colored output)
│   ├── uninstall.py       # Clean uninstall (preserves data)
│   ├── imessage_capture.py    # Core capture script (612 lines)
│   ├── process_inbox.py       # Classification processor (798 lines)
│   ├── send_feedback.py       # iMessage feedback utility
│   ├── generate_plists.py     # Launchd plist generator
│   └── audit_log.py           # Security audit logging
├── .claude/commands/
│   ├── process-inbox.md   # Classification command
│   ├── daily-digest.md    # Daily summary command
│   └── weekly-review.md   # Weekly review command
└── docs/
    └── installation.md    # Detailed installation guide
```

### Key Files by Lines of Code

| File | Lines | Purpose |
|------|-------|---------|
| `process_inbox.py` | 798 | Main classification engine |
| `setup.py` | 595 | Interactive setup wizard |
| `imessage_capture.py` | 612 | iMessage monitoring and capture |
| `diagnose.py` | 426 | System health diagnostics |
| `installation.md` | 444 | Installation documentation |

---

## What's Been Done

### Core Features (Complete)

1. **iMessage Capture System**
   - Monitors Messages.app SQLite database
   - Extracts both `text` and `attributedBody` columns (recent fix)
   - Writes captures to Obsidian Inbox as markdown with YAML frontmatter
   - Stores `imessage_guid` for reply-based fix targeting
   - Runs every 60 seconds via launchd

2. **AI Classification**
   - Claude Code classifies captures into configurable categories
   - Returns structured JSON with category, confidence, name, tags
   - Files routed to appropriate destination folders
   - Archives processed captures to `Inbox/Processed/`

3. **Fix Command System**
   - **Reply-based fixes:** Reply to any message with category name
   - **Legacy prefix fixes:** `fix: category` for most recent item
   - Natural language parsing: "move to tasks", "should be people"
   - GUID-based targeting for reply-to-feedback corrections

4. **Feedback Loop**
   - Low-confidence items marked `needs_review`
   - Sends iMessage with `[SB:GUID]` marker for clarification
   - User reply triggers reclassification

5. **Scheduled Reports**
   - Daily digest at 7:00 AM (configurable)
   - Weekly review at Sunday 4:00 PM (configurable)
   - iMessage notifications with Obsidian deep links

6. **Security Improvements (Recent)**
   - Input sanitization for prompt injection defense
   - Audit logging to `~/.second_brain-audit/`
   - Pre-commit hook for sensitive data detection

### Tooling (Complete)

1. **Setup Wizard** (`setup.py`)
   - 8-step interactive installer
   - Auto-detects Obsidian vault and Claude path
   - Creates config, folders, plists, permissions guidance

2. **Diagnostic Tool** (`diagnose.py`)
   - Checks: config, folders, permissions, launchd, Claude, logs
   - Colored pass/fail output

3. **Upgrade Script** (`upgrade.py`)
   - Detects new config options
   - Regenerates and reinstalls plists
   - Updates Claude commands
   - Runs diagnostics

4. **Uninstall Script** (`uninstall.py`)
   - Removes automation components
   - Preserves all user data and notes

---

## What's Working

| Feature | Status | Notes |
|---------|--------|-------|
| iMessage capture | Working | Fixed for app/extension messages |
| Classification | Working | Python handles I/O, Claude returns JSON |
| Fix commands (reply) | Working | GUID-based targeting |
| Fix commands (legacy) | Working | Fixes most recent item |
| Feedback loop | Working | `[SB:GUID]` format |
| Daily digest | Working | Configurable time |
| Weekly review | Working | Configurable day/time |
| Setup wizard | Working | 8-step interactive |
| Diagnostics | Working | Comprehensive checks |
| Audit logging | Working | Weekly rotation |
| Input sanitization | Working | Defense-in-depth |

---

## What's Not Working / Known Issues

### Potential Issues

1. **Claude Code Authentication Expiration**
   - Launchd jobs may fail if OAuth expires
   - Workaround: Run `claude setup-token` for long-lived token
   - Documented in troubleshooting section

2. **Messages Automation Permission**
   - First-run may fail silently if permission not granted
   - User must manually enable Terminal → Messages in Privacy settings

3. **Full Disk Access**
   - Automator app must be explicitly granted FDA
   - Can be confusing for users unfamiliar with macOS security

4. **iCloud Sync Delays**
   - 10-second delay added to processor to wait for file sync
   - May still miss items during heavy sync activity

### Not Implemented / Out of Scope

1. **PDF/Image Content Extraction**
   - Only handles text captures
   - Rich attachments not processed

2. **Cross-Platform Support**
   - macOS only (uses Messages.app, launchd, osascript)

3. **Multi-User Support**
   - Single-user system

4. **Web Interface**
   - CLI/automation only

---

## Recent Changes (Last 10 Commits)

| Date | Commit | Summary |
|------|--------|---------|
| Jan 13 | `4aac41f` | Support iMessage app/extension messages via attributedBody |
| Jan 13 | `aa598bb` | Security: input sanitization, audit logging, pre-commit hook |
| Jan 12 | `0dc89af` | Fix Inbox-Log path to use config setting |
| Jan 11 | `a1a6057` | Add MIT license badge to README |
| Jan 11 | `e3caabf` | Add MIT license |
| Jan 11 | `e33623a` | Major refactor: Python file ops, Claude classification only |
| Jan 11 | `778852d` | Read command file directly instead of skill discovery |
| Jan 11 | `c1f7581` | Clarify Inbox captures are not commands |
| Jan 11 | `cb0f985` | Add upgrade script and dependency checks |
| Jan 11 | `d335bee` | Update documentation for setup wizard |

---

## What's Left to Do

### Recommended Improvements

1. **Testing**
   - No automated tests currently
   - Add pytest test suite for critical paths
   - Test classification edge cases

2. **Error Handling**
   - Add retry logic for transient failures
   - Better error messages in logs

3. **Configuration Validation**
   - Validate config.local.yaml on load
   - Provide clear error messages for missing/invalid values

4. **Documentation**
   - Add examples of custom category configurations
   - Document audit log review process

### Nice to Have

1. **Statistics Dashboard**
   - Track classification accuracy over time
   - Capture volume trends

2. **Batch Fix Commands**
   - Allow fixing multiple items at once

3. **Custom Classification Models**
   - Allow fine-tuning prompts per category

4. **Notification Preferences**
   - Option to disable iMessage notifications

---

## Next Steps

### Immediate (This Session)

1. Update CLAUDE.md with comprehensive documentation
2. Commit and push changes

### Short Term

1. Add basic pytest test suite
2. Add config validation on startup
3. Review and clean up any TODO comments in code

### Medium Term

1. Consider adding a simple web status page
2. Add classification accuracy tracking
3. Document the audit log analysis process

---

## Development Notes

### How Classification Works

1. `imessage_capture.py` monitors Messages.db every 60 seconds
2. New messages to self are written to `Inbox/` as markdown
3. `process_inbox.py` (launchd WatchPaths) detects new files
4. Python reads file, extracts body text
5. Sends text to Claude with category descriptions from config
6. Claude returns JSON: `{category, confidence, name, tags}`
7. Python moves file to destination, archives original
8. Updates `Inbox-Log.md` with entry

### Configuration Hierarchy

```
config.yaml (base, committed) → config.local.yaml (overrides, gitignored)
```

All scripts use `deep_merge()` to combine configs.

### Important Paths

| Path | Purpose |
|------|---------|
| `~/.imessage-capture/` | State files, logs |
| `~/.second_brain-audit/` | Audit logs |
| `~/Library/LaunchAgents/` | Launchd plists |
| `~/Applications/iMessageCapture.app` | Automator wrapper |

### Launchd Jobs

| Job | Trigger | Script |
|-----|---------|--------|
| `imessage-capture` | Every 60s | Automator app |
| `inbox-processor` | WatchPaths + 30min fallback | `process_inbox.py` |
| `daily-digest` | Calendar (7:00 AM) | Claude `/daily-digest` |
| `weekly-review` | Calendar (Sun 4 PM) | Claude `/weekly-review` |

---

## Security Considerations

### Implemented

- Input sanitization (prompt injection defense)
- Audit logging (forensics capability)
- Pre-commit hook (sensitive data detection)
- System message filtering (`[SB` prefix)

### Not Protected

- Sophisticated injection bypassing patterns
- PDF prompt injection
- Web search result poisoning
- Slow data exfiltration via small commits

### Recommendations

- Review audit logs periodically: `python scripts/audit_log.py 7`
- Keep Claude Code updated
- Monitor `~/.second_brain-audit/` for anomalies

---

## Credits

Based on the [Second Brain Build Guide](https://natesnewsletter.substack.com/p/bridge-the-ai-implementation-gap) by Nate B. Jones.

Developed with assistance from Claude (Anthropic).

---

*Report generated 2026-01-14*
