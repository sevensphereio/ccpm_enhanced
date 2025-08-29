---
allowed-tools: Bash, Read, Write, LS
---

# Criteria Sync

Synchronize acceptance criteria checkbox states between task issues and criterion sub-issues.

## Usage
```
/pm:criteria-sync <task_number> [--direction <mode>]
```

Options:
- `--direction checkbox-to-issue`: Update sub-issues based on checkbox states (default)
- `--direction issue-to-checkbox`: Update checkboxes based on sub-issue states
- `--direction bidirectional`: Sync both ways, with sub-issues taking precedence

## Preflight Checklist

1. **Verify task exists locally:**
   - Look for task file in `.claude/epics/*/` directories
   - Must find file named `$ARGUMENTS.md`
   - If not found: "❌ Task file not found locally. Ensure task has been synced."

2. **Check task has criteria mode:**
   - Read task file frontmatter for `criteria_mode` field
   - If not hybrid/issues mode: "ℹ️ Task uses checkbox-only mode. No sync needed."

3. **Verify GitHub issue exists:**
   - Run `gh issue view $ARGUMENTS` to confirm
   - If not found: "❌ Task issue #$ARGUMENTS not found on GitHub"

## Instructions

### 1. Fetch Current State

Get the current state of both the task issue and criterion sub-issues:

```bash
# Get task issue body and extract criteria checkboxes
gh issue view $ARGUMENTS --json body -q .body > /tmp/task-body.md

# Parse acceptance criteria section for checkboxes with links
grep -E "^- \[[x ]\].*\[→ #[0-9]+\]" /tmp/task-body.md > /tmp/criteria-checkboxes.txt

# Extract criterion issue numbers and their states
while read -r line; do
  # Parse checkbox state and issue number
  if [[ "$line" =~ ^-\ \[([x ])\].*\[→\ #([0-9]+)\] ]]; then
    checkbox_state="${BASH_REMATCH[1]}"
    criterion_issue="${BASH_REMATCH[2]}"
    
    # Get criterion issue state
    issue_state=$(gh issue view $criterion_issue --json state -q .state)
    
    # Record current states
    echo "$criterion_issue:$checkbox_state:$issue_state" >> /tmp/criteria-states.txt
  fi
done < /tmp/criteria-checkboxes.txt
```

### 2. Determine Sync Direction

Based on command argument or default behavior:

```bash
# Parse direction argument (default: checkbox-to-issue)
direction="${DIRECTION:-checkbox-to-issue}"

echo "🔄 Syncing criteria with direction: $direction"
```

### 3. Perform Synchronization

#### Checkbox to Issue (Default)
When checkbox is checked, close the sub-issue:

```bash
if [[ "$direction" == "checkbox-to-issue" ]] || [[ "$direction" == "bidirectional" ]]; then
  while IFS=: read -r issue_num checkbox_state issue_state; do
    if [[ "$checkbox_state" == "x" ]] && [[ "$issue_state" == "OPEN" ]]; then
      echo "  Closing issue #$issue_num (checkbox checked)..."
      gh issue close $issue_num --comment "✅ Automatically closed: Parent task checkbox marked as complete"
    elif [[ "$checkbox_state" == " " ]] && [[ "$issue_state" == "CLOSED" ]]; then
      if [[ "$direction" != "bidirectional" ]]; then
        echo "  ⚠️ Issue #$issue_num is closed but checkbox unchecked (use --direction issue-to-checkbox to sync)"
      fi
    fi
  done < /tmp/criteria-states.txt
fi
```

#### Issue to Checkbox
When sub-issue is closed, check the checkbox:

```bash
if [[ "$direction" == "issue-to-checkbox" ]] || [[ "$direction" == "bidirectional" ]]; then
  # Build updated task body
  cp /tmp/task-body.md /tmp/task-body-updated.md
  
  while IFS=: read -r issue_num checkbox_state issue_state; do
    if [[ "$issue_state" == "CLOSED" ]] && [[ "$checkbox_state" == " " ]]; then
      echo "  Checking checkbox for closed issue #$issue_num..."
      
      # Update checkbox in task body
      sed -i "s/^- \[ \]\(.*\[→ #$issue_num\]\)/- [x]\1/" /tmp/task-body-updated.md
      
    elif [[ "$issue_state" == "OPEN" ]] && [[ "$checkbox_state" == "x" ]]; then
      if [[ "$direction" == "bidirectional" ]]; then
        # In bidirectional mode, issues take precedence
        echo "  Unchecking checkbox for open issue #$issue_num..."
        sed -i "s/^- \[x\]\(.*\[→ #$issue_num\]\)/- [ ]\1/" /tmp/task-body-updated.md
      elif [[ "$direction" != "checkbox-to-issue" ]]; then
        echo "  ⚠️ Issue #$issue_num is open but checkbox checked (use --direction checkbox-to-issue to sync)"
      fi
    fi
  done < /tmp/criteria-states.txt
  
  # Update the task issue if changes were made
  if ! diff -q /tmp/task-body.md /tmp/task-body-updated.md > /dev/null; then
    gh issue edit $ARGUMENTS --body-file /tmp/task-body-updated.md
    echo "  ✅ Updated task #$ARGUMENTS checkboxes"
  fi
fi
```

### 4. Update Local Task File

Sync the local task file's acceptance_criteria frontmatter:

```bash
# Find the local task file
task_file=$(find .claude/epics -name "$ARGUMENTS.md" -type f | head -1)

if [ -f "$task_file" ]; then
  # Update the completed field for each criterion
  while IFS=: read -r issue_num checkbox_state issue_state; do
    # Determine final state
    if [[ "$direction" == "bidirectional" ]] || [[ "$direction" == "issue-to-checkbox" ]]; then
      final_state=$([[ "$issue_state" == "CLOSED" ]] && echo "true" || echo "false")
    else
      final_state=$([[ "$checkbox_state" == "x" ]] && echo "true" || echo "false")
    fi
    
    # Update the YAML frontmatter
    # Find the criterion with this github_issue number and update completed field
    awk -v issue="$issue_num" -v state="$final_state" '
      /github_issue: / && $2 == issue {
        in_criterion=1
      }
      in_criterion && /completed:/ {
        print "    completed: " state
        in_criterion=0
        next
      }
      { print }
    ' "$task_file" > "$task_file.tmp"
    
    mv "$task_file.tmp" "$task_file"
  done < /tmp/criteria-states.txt
  
  # Update the updated timestamp
  current_date=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
  sed -i "s/^updated: .*/updated: $current_date/" "$task_file"
  
  echo "  ✅ Updated local task file: $task_file"
fi
```

### 5. Generate Summary

Show the synchronization results:

```bash
# Count states
total_criteria=$(wc -l < /tmp/criteria-states.txt)
completed_criteria=$(grep -c ":CLOSED$" /tmp/criteria-states.txt)
open_criteria=$((total_criteria - completed_criteria))

# Calculate percentage
if [ $total_criteria -gt 0 ]; then
  percentage=$((completed_criteria * 100 / total_criteria))
else
  percentage=0
fi

echo ""
echo "📊 Criteria Sync Summary for Task #$ARGUMENTS"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "  Total criteria: $total_criteria"
echo "  Completed: $completed_criteria ($percentage%)"
echo "  Remaining: $open_criteria"
echo ""

# Show progress bar
printf "  Progress: ["
for ((i=0; i<20; i++)); do
  if [ $i -lt $((percentage / 5)) ]; then
    printf "█"
  else
    printf "░"
  fi
done
printf "] $percentage%%\n"

# List any conflicts that need attention
if [[ "$direction" != "bidirectional" ]]; then
  conflicts=$(awk -F: '
    ($2 == "x" && $3 == "OPEN") || ($2 == " " && $3 == "CLOSED")
  ' /tmp/criteria-states.txt | wc -l)
  
  if [ $conflicts -gt 0 ]; then
    echo ""
    echo "⚠️ Found $conflicts mismatched states"
    echo "  Run with --direction bidirectional to auto-resolve"
  fi
fi
```

### 6. Clean Up

Remove temporary files:
```bash
rm -f /tmp/task-body.md /tmp/task-body-updated.md
rm -f /tmp/criteria-checkboxes.txt /tmp/criteria-states.txt
```

## Batch Synchronization

To sync all tasks in an epic:
```bash
# Find all task files with criteria_mode hybrid/issues
for task_file in .claude/epics/$EPIC_NAME/[0-9]*.md; do
  [ -f "$task_file" ] || continue
  
  criteria_mode=$(grep '^criteria_mode:' "$task_file" | sed 's/^criteria_mode: *//')
  if [[ "$criteria_mode" == "hybrid" ]] || [[ "$criteria_mode" == "issues" ]]; then
    task_num=$(basename "$task_file" .md)
    echo "Syncing Task #$task_num..."
    /pm:criteria-sync $task_num --direction bidirectional
  fi
done
```

## Error Handling

- If GitHub CLI not authenticated: Direct to `/pm:init`
- If task not found: Suggest checking epic name and task number
- If network issues: Retry with exponential backoff
- If sub-issue missing: Warn but continue with other criteria

## Integration Points

This command integrates with:
- `/pm:issue-close` - Should trigger criteria sync automatically
- `/pm:issue-sync` - Can call this to ensure states match
- `/pm:epic-refresh` - Uses this to update all tasks in epic
- `/pm:criteria-status` - Calls this first to ensure accurate reporting