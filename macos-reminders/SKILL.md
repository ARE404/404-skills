---
name: macos-reminders
description: Manage macOS Apple Reminders using natural language. Supports creating, listing, completing, and deleting reminders via remindctl.
version: 1.0.0
author: User
license: MIT
platforms: [macos]
metadata:
  hermes:
    tags: [Reminders, Tasks, Todo, macOS, Apple, Natural-Language]
prerequisites:
  commands: [remindctl]
---

# macOS Reminders - Natural Language Interface

Use natural language to manage Apple Reminders through `remindctl`. All reminders sync across your Apple devices via iCloud.

## Prerequisites

- **macOS** with Reminders.app
- Install: `brew install steipete/tap/remindctl`
- Grant Reminders permission when prompted
- Check: `remindctl status` / Request: `remindctl authorize`

## When to Use

- User wants to create reminders with natural language (e.g., "remind me tomorrow at 3pm")
- User wants to view today's/this week's reminders
- User wants to complete or delete existing reminders
- User wants tasks to appear on iPhone/iPad via iCloud sync

## When NOT to Use

- Scheduling agent alerts → use the `cronjob` tool instead
- Calendar events → use Apple Calendar or Google Calendar
- Project task management → use GitHub Issues, Notion, or Linear
- If user says "remind me" but means an agent alert → clarify first

---

## Natural Language to Command Mapping

### Creating Reminders

| User Says | Execute Command |
|-----------|-----------------|
| "Remind me to buy milk tomorrow" | `remindctl add "Buy milk" --due tomorrow` |
| "Meeting next Monday at 10am" | `remindctl add "Meeting" --due "next monday 10:00"` |
| "Call mom tonight at 8pm" | `remindctl add "Call mom" --due "20:00"` |
| "Return book in 3 days" | `remindctl add "Return book" --due "3 days"` |
| "Submit weekly report every Monday" | `remindctl add "Submit weekly report" --due "next monday" --repeat weekly` |
| "Doctor appointment on May 15th at 2pm" | `remindctl add "Doctor appointment" --due "2026-05-15 14:00"` |

**Date/Time Parsing Rules:**
- `today`, `tomorrow`, `yesterday` → use directly
- `next monday`, `next tuesday` → use directly
- `in X days`, `in X hours` → calculate and format as `YYYY-MM-DD HH:mm`
- `tonight`, `this afternoon`, `this morning` → map to appropriate hours (20:00, 15:00, 09:00)
- Specific dates → ISO 8601 format `YYYY-MM-DD HH:mm`

### Viewing Reminders

| User Says | Execute Command |
|-----------|-----------------|
| "What do I have today?" | `remindctl today` |
| "Show me tomorrow's schedule" | `remindctl tomorrow` |
| "What's on this week?" | `remindctl week` |
| "List all my reminders" | `remindctl all` |
| "Any overdue tasks?" | `remindctl overdue` |
| "Show my Work list" | `remindctl list Work` |

### Completing Reminders

| User Says | Execute Command |
|-----------|-----------------|
| "Mark the first one as done" | `remindctl complete 1` |
| "Complete the second task" | `remindctl complete 2` |
| "I finished buy milk" | Search for task, then `remindctl complete <id>` |
| "Uncomplete item 3" | `remindctl uncomplete 3` |

**Note:** Get task IDs using `remindctl today --json` first

### Deleting Reminders

| User Says | Execute Command |
|-----------|-----------------|
| "Delete the second one" | `remindctl delete 2 --force` |
| "Remove buy milk task" | Search for task ID, then `remindctl delete <id> --force` |
| "Clear completed reminders" | Filter completed tasks, then batch delete |

### Managing Lists

| User Says | Execute Command |
|-----------|-----------------|
| "What lists do I have?" | `remindctl list` |
| "Create a Work list" | `remindctl list Work --create` |
| "Delete the Work list" | `remindctl list Work --delete` |

---

## Quick Reference (Direct Commands)

### View Reminders
```bash
remindctl                    # Today's reminders
remindctl today              # Today
remindctl tomorrow           # Tomorrow
remindctl week               # This week
remindctl overdue            # Past due
remindctl all                # All reminders
remindctl 2026-01-04         # Specific date
```

### Create Reminders
```bash
remindctl add "Buy milk"
remindctl add "Call mom" --due tomorrow
remindctl add "Meeting" --due "2026-05-15 14:00"
remindctl add "Workout" --list Personal --due "18:00"
```

### Complete / Delete
```bash
remindctl complete 1           # Complete by ID
remindctl complete 1 2 3       # Complete multiple
remindctl delete 4A83 --force  # Delete by ID
remindctl uncomplete 1         # Uncomplete
```

### Output Formats
```bash
remindctl today --json         # JSON format
remindctl today --plain        # TSV format
remindctl list                 # List all lists
```

---

## Common Workflows

### Quick Daily Task Entry
```bash
# User: "Today I need to submit report, have a meeting at 3pm, and workout"
remindctl add "Submit report" --due today
remindctl add "Meeting" --due "15:00"
remindctl add "Workout" --due "20:00"
```

### Batch Operations
```bash
# Get JSON output for processing
remindctl today --json

# Parse and batch complete/delete as needed
```

---

## Error Handling

- **Task not found:** Prompt user to list reminders first to confirm ID
- **Permission denied:** Guide user to run `remindctl authorize`
- **Invalid date format:** Try multiple date formats before failing
- **Duplicate task:** Ask for confirmation before creating

---

## Best Practices

1. **Confirm before modifying:** Show task content before complete/delete operations
2. **Provide feedback after creation:** Display full reminder details after adding
3. **Fuzzy matching:** Support fuzzy search for task names; let user choose if multiple matches
4. **Safe deletion:** Default to confirmation for deletes unless user explicitly says "force delete"
5. **Natural language flexibility:** Understand variations like:
   - "Remind me to..." / "Create a reminder to..." / "Add task to..."
   - "Tomorrow" / "Next day" / "In 1 day"
   - "Done" / "Complete" / "Finish" / "Mark as done"