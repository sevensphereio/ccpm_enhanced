# Acceptance Criteria as Sub-Issues

Enhanced acceptance criteria tracking with hybrid checkbox and sub-issue system.

## Overview

The Claude Code PM system now supports three modes for managing acceptance criteria:

1. **Checkbox Mode** (Traditional) - Simple checkboxes in task descriptions
2. **Issues Mode** - Each criterion becomes a separate GitHub issue
3. **Hybrid Mode** (Recommended) - Checkboxes with linked sub-issues

## Why Hybrid Mode?

The hybrid approach combines the best of both worlds:

- ✅ **Quick Visual Tracking** - See progress at a glance with checkboxes
- 🔗 **Detailed Management** - Each criterion has its own issue for discussion
- 👥 **Team Collaboration** - Different people can own different criteria
- 📊 **Automatic Progress** - GitHub tracks completion percentage
- 🔄 **Bidirectional Sync** - Keep checkboxes and issues in sync

## Configuration

Configure the system in `.claude/config/pm.yaml`:

```yaml
acceptance_criteria:
  mode: hybrid  # Options: checkbox, issues, hybrid
  sync:
    default_direction: bidirectional
    auto_sync_on_close: true
```

## Workflow

### 1. Create Epic with Criteria Mode

```bash
# Decompose with specific mode
/pm:epic-decompose user-auth --criteria-mode hybrid

# Or use default from config
/pm:epic-decompose user-auth
```

### 2. Task File Structure

Tasks now include structured acceptance criteria:

```yaml
---
name: JWT Token Implementation
criteria_mode: hybrid
acceptance_criteria:
  - id: "ac-001"
    text: "Generate JWT tokens on login"
    description: "Tokens with user ID, email, roles"
    test_approach: "Unit test token generation"
    github_issue: null  # Populated after sync
---
```

### 3. Sync to GitHub

```bash
/pm:epic-sync user-auth
```

This creates:
- Epic issue #100
- Task issue #101 with checkboxes
- Criterion sub-issues #102-106
- Linked checkboxes: `- [ ] Generate tokens [→ #102]`

### 4. Visual Result

**Task Issue #101:**
```markdown
## Acceptance Criteria
- [ ] Generate JWT tokens on login [→ #102](link)
- [ ] Tokens expire after 24 hours [→ #103](link)
- [x] Refresh token mechanism [→ #104](link) ✓
- [ ] Token blacklist for logout [→ #105](link)
```

## New Commands

### `/pm:criteria-sync`

Synchronize checkbox states with sub-issue states:

```bash
# Default bidirectional sync
/pm:criteria-sync 101

# One-way sync options
/pm:criteria-sync 101 --direction checkbox-to-issue
/pm:criteria-sync 101 --direction issue-to-checkbox
```

### `/pm:criteria-status`

Get detailed status of acceptance criteria:

```bash
/pm:criteria-status 101
```

Output:
```
📋 Acceptance Criteria Status for Task #101
═══════════════════════════════════════════
Progress: 2/5 completed (40%)
[████████░░░░░░░░░░░░] 40%

┌─────┬─────────┬──────────────────┬──────────┬─────────┐
│ ✓   │ Issue # │ Criterion        │ Assignee │ Status  │
├─────┼─────────┼──────────────────┼──────────┼─────────┤
│ ✅  │ #102    │ Generate tokens  │ alice    │ CLOSED  │
│ ✅  │ #103    │ Token expiry     │ bob      │ CLOSED  │
│ ⬜  │ #104    │ Refresh tokens   │ alice    │ OPEN    │
└─────┴─────────┴──────────────────┴──────────┴─────────┘
```

## Enhanced Commands

### `/pm:issue-show`

Now displays acceptance criteria with sub-issue details:

```bash
/pm:issue-show 101
```

Shows:
- Checkbox states
- Linked sub-issue numbers
- Assignees for each criterion
- Visual progress bar

### `/pm:epic-decompose`

Enhanced with structured criteria support:

```bash
# Specify mode via command line
/pm:epic-decompose feature --criteria-mode hybrid

# Uses default from config if not specified
/pm:epic-decompose feature
```

### `/pm:epic-sync`

Automatically creates criterion sub-issues when in hybrid/issues mode:

1. Creates task issues
2. Creates criterion sub-issues for each task
3. Updates task bodies with linked checkboxes
4. Maps all relationships locally

## Benefits

### For Solo Developers
- Never lose track of what's done
- Clear progress visualization
- Detailed history of completion

### For Teams
- Assign different criteria to different people
- Parallel work on acceptance criteria
- Comments and discussion per criterion
- Clear ownership and accountability

### For Managers
- Real-time progress tracking
- Automatic completion percentages
- No manual status updates needed
- Full audit trail

## Configuration Options

Full configuration in `.claude/config/pm.yaml`:

```yaml
acceptance_criteria:
  mode: hybrid
  create_descriptions: true
  require_test_approach: true
  auto_number: true
  
  labels:
    - acceptance-criterion
    - "task:{task_id}"
    - "epic:{epic_name}"
  
  sync:
    default_direction: bidirectional
    auto_sync_on_close: true
    sync_with_issue_update: true
  
  display:
    show_progress_bars: true
    show_assignees: true
    show_timestamps: true
```

## Migration

For existing projects:

1. **Update Configuration**: Set preferred mode in `pm.yaml`
2. **Re-decompose Epics**: Run decompose with new mode
3. **Sync to GitHub**: Creates sub-issues for criteria
4. **Verify Links**: Check that checkboxes link correctly

## Best Practices

1. **Keep Criteria Focused**: 1-2 days max per criterion
2. **Write Testable Criteria**: Each should be verifiable
3. **Use Descriptive Text**: Clear, actionable language
4. **Regular Syncing**: Keep states synchronized
5. **Close via Sub-Issues**: Let automation update checkboxes

## Troubleshooting

### Mismatched States

If checkboxes and issues get out of sync:

```bash
/pm:criteria-sync 101 --direction bidirectional
```

### Missing Sub-Issues

If criteria sub-issues weren't created:

1. Check task has `criteria_mode: hybrid` or `issues`
2. Re-run sync: `/pm:epic-sync epic-name`

### Performance

For epics with many criteria:
- Sub-issues are created in parallel batches
- API rate limits are respected
- Progress shown during creation

## Examples

### Complete Example Flow

```bash
# 1. Create PRD
/pm:prd-new payment-system

# 2. Parse to epic
/pm:prd-parse payment-system

# 3. Decompose with criteria
/pm:epic-decompose payment-system --criteria-mode hybrid

# 4. Sync to GitHub (creates all issues)
/pm:epic-sync payment-system

# 5. Work on a criterion
/pm:issue-start 102  # Work on specific criterion

# 6. Check progress
/pm:criteria-status 101

# 7. Sync states
/pm:criteria-sync 101

# 8. View overall status
/pm:issue-show 101
```

### Task with Linked Criteria

After sync, task #101 looks like:

```markdown
## Acceptance Criteria
- [x] Process credit cards [→ #102](url) ✓
- [x] Handle PayPal [→ #103](url) ✓
- [ ] Support crypto payments [→ #104](url)
- [ ] Implement refunds [→ #105](url)
- [ ] Add fraud detection [→ #106](url)

Progress: 2/5 complete (40%)
```

## Future Enhancements

Planned improvements:
- Bulk criteria operations
- Criteria templates
- Auto-close parent when all criteria complete
- Criteria dependencies
- Time tracking per criterion

---

For more information, see the main [README](README.md) or run `/pm:help`.