---
allowed-tools: Bash, Read, LS
---

# Criteria Status

Display detailed acceptance criteria status for a task with progress tracking.

## Usage
```
/pm:criteria-status <task_number>
```

## Preflight Checklist

1. **Verify task exists:**
   - Check GitHub issue exists with `gh issue view $ARGUMENTS`
   - Look for local task file in `.claude/epics/*/`
   - If not found: "❌ Task #$ARGUMENTS not found"

2. **Check criteria mode:**
   - Read task frontmatter for `criteria_mode` field
   - If checkbox-only: Show simplified checkbox status
   - If hybrid/issues: Show full sub-issue tracking

## Instructions

### 1. Fetch Task Information

Get task details and acceptance criteria:

```bash
# Get task title and basic info
task_info=$(gh issue view $ARGUMENTS --json title,state,labels,assignees,createdAt,updatedAt)
task_title=$(echo "$task_info" | jq -r .title)
task_state=$(echo "$task_info" | jq -r .state)
task_assignees=$(echo "$task_info" | jq -r '.assignees[].login' | tr '\n' ', ' | sed 's/,$//')

# Get task body for criteria
gh issue view $ARGUMENTS --json body -q .body > /tmp/task-body.md

# Find local task file
task_file=$(find .claude/epics -name "$ARGUMENTS.md" -type f | head -1)

if [ -f "$task_file" ]; then
  # Get criteria mode from frontmatter
  criteria_mode=$(grep '^criteria_mode:' "$task_file" | sed 's/^criteria_mode: *//')
  
  # Get epic name from path
  epic_name=$(echo "$task_file" | sed 's|.*/epics/\([^/]*\)/.*|\1|')
else
  criteria_mode="checkbox"
  epic_name="unknown"
fi
```

### 2. Extract Acceptance Criteria

Parse criteria based on mode:

```bash
# Initialize criteria tracking
> /tmp/criteria-details.txt
total_criteria=0
completed_criteria=0

if [[ "$criteria_mode" == "hybrid" ]] || [[ "$criteria_mode" == "issues" ]]; then
  # Extract criteria with sub-issue links
  grep -E "^- \[[x ]\].*\[→ #[0-9]+\]" /tmp/task-body.md | while read -r line; do
    if [[ "$line" =~ ^-\ \[([x ])\]\ (.+)\ \[→\ #([0-9]+)\] ]]; then
      checkbox_state="${BASH_REMATCH[1]}"
      criterion_text="${BASH_REMATCH[2]}"
      criterion_issue="${BASH_REMATCH[3]}"
      
      # Get sub-issue details
      issue_info=$(gh issue view $criterion_issue --json state,assignees,labels,createdAt,closedAt 2>/dev/null)
      
      if [ $? -eq 0 ]; then
        issue_state=$(echo "$issue_info" | jq -r .state)
        issue_assignee=$(echo "$issue_info" | jq -r '.assignees[0].login // "unassigned"')
        closed_at=$(echo "$issue_info" | jq -r '.closedAt // ""')
        
        # Determine completion
        if [[ "$issue_state" == "CLOSED" ]] || [[ "$checkbox_state" == "x" ]]; then
          completed_criteria=$((completed_criteria + 1))
          status="✅"
        else
          status="⬜"
        fi
        
        # Calculate time if closed
        if [ -n "$closed_at" ] && [ "$closed_at" != "null" ]; then
          closed_time=$(date -d "$closed_at" '+%Y-%m-%d %H:%M')
          time_info=" (closed: $closed_time)"
        else
          time_info=""
        fi
        
        echo "$status|#$criterion_issue|$criterion_text|$issue_assignee|$issue_state$time_info" >> /tmp/criteria-details.txt
      else
        # Sub-issue not accessible
        echo "⚠️|#$criterion_issue|$criterion_text|unknown|ERROR: Issue not found" >> /tmp/criteria-details.txt
      fi
      
      total_criteria=$((total_criteria + 1))
    fi
  done
else
  # Checkbox-only mode
  grep -E "^- \[[x ]\]" /tmp/task-body.md | while read -r line; do
    if [[ "$line" =~ ^-\ \[([x ])\]\ (.+)$ ]]; then
      checkbox_state="${BASH_REMATCH[1]}"
      criterion_text="${BASH_REMATCH[2]}"
      
      if [[ "$checkbox_state" == "x" ]]; then
        completed_criteria=$((completed_criteria + 1))
        status="✅"
      else
        status="⬜"
      fi
      
      echo "$status|-|$criterion_text|-|checkbox" >> /tmp/criteria-details.txt
      total_criteria=$((total_criteria + 1))
    fi
  done
fi

# Store counts for later use
echo "$total_criteria" > /tmp/total_count.txt
echo "$completed_criteria" > /tmp/completed_count.txt
```

### 3. Display Header

Show task overview with progress:

```bash
# Read the counts
total_criteria=$(cat /tmp/total_count.txt)
completed_criteria=$(cat /tmp/completed_count.txt)

# Calculate percentage
if [ $total_criteria -gt 0 ]; then
  percentage=$((completed_criteria * 100 / total_criteria))
else
  percentage=0
fi

# Display header
echo "═══════════════════════════════════════════════════════════════════"
echo "📋 Acceptance Criteria Status for Task #$ARGUMENTS"
echo "═══════════════════════════════════════════════════════════════════"
echo ""
echo "📌 Task: $task_title"
echo "🏷️  Epic: $epic_name"
echo "👤 Assignees: ${task_assignees:-unassigned}"
echo "📊 Status: $task_state"
echo "🎯 Mode: $criteria_mode"
echo ""

# Progress visualization
echo "Progress: $completed_criteria/$total_criteria completed ($percentage%)"
printf "["
for ((i=0; i<40; i++)); do
  if [ $i -lt $((percentage * 40 / 100)) ]; then
    printf "█"
  else
    printf "░"
  fi
done
printf "] $percentage%%\n"
echo ""
```

### 4. Display Detailed Criteria

Show each criterion with its status:

```bash
if [[ "$criteria_mode" == "hybrid" ]] || [[ "$criteria_mode" == "issues" ]]; then
  echo "┌─────┬─────────┬──────────────────────────────────────────────────┬──────────────┬─────────────────┐"
  echo "│ ✓   │ Issue # │ Criterion                                        │ Assignee     │ Status          │"
  echo "├─────┼─────────┼──────────────────────────────────────────────────┼──────────────┼─────────────────┤"
  
  while IFS='|' read -r status issue_num criterion assignee state_info; do
    # Truncate long text
    criterion_display=$(echo "$criterion" | cut -c1-50)
    if [ ${#criterion} -gt 50 ]; then
      criterion_display="${criterion_display}..."
    fi
    
    assignee_display=$(echo "$assignee" | cut -c1-12)
    state_display=$(echo "$state_info" | cut -c1-15)
    
    printf "│ %-3s │ %-7s │ %-50s │ %-12s │ %-15s │\n" \
      "$status" "$issue_num" "$criterion_display" "$assignee_display" "$state_display"
  done < /tmp/criteria-details.txt
  
  echo "└─────┴─────────┴──────────────────────────────────────────────────┴──────────────┴─────────────────┘"
else
  # Simpler display for checkbox-only mode
  echo "Acceptance Criteria:"
  echo "───────────────────"
  
  while IFS='|' read -r status _ criterion _ _; do
    echo "$status $criterion"
  done < /tmp/criteria-details.txt
fi
```

### 5. Show Summary Statistics

Provide actionable insights:

```bash
echo ""
echo "📈 Summary"
echo "─────────"

# Completed vs remaining
remaining=$((total_criteria - completed_criteria))
echo "• Completed: $completed_criteria criteria"
echo "• Remaining: $remaining criteria"

if [[ "$criteria_mode" == "hybrid" ]] || [[ "$criteria_mode" == "issues" ]]; then
  # Count by assignee
  echo ""
  echo "By Assignee:"
  awk -F'|' '$4 != "-" {print $4}' /tmp/criteria-details.txt | \
    sort | uniq -c | sort -rn | while read count assignee; do
    echo "  • $assignee: $count criteria"
  done
  
  # Show recently completed
  echo ""
  echo "Recently Completed:"
  grep "closed:" /tmp/criteria-details.txt | \
    sort -t':' -k2 -r | head -3 | while IFS='|' read -r _ issue criterion _ info; do
    echo "  • $issue: $criterion"
    echo "    $info"
  done
fi

# Next actions
echo ""
echo "🎯 Next Actions"
echo "───────────────"

if [ $remaining -gt 0 ]; then
  echo "• $remaining criteria remaining to complete"
  
  # Show first uncompleted criterion
  first_incomplete=$(grep "^⬜" /tmp/criteria-details.txt | head -1)
  if [ -n "$first_incomplete" ]; then
    issue_num=$(echo "$first_incomplete" | cut -d'|' -f2)
    criterion=$(echo "$first_incomplete" | cut -d'|' -f3)
    
    if [[ "$issue_num" != "-" ]]; then
      echo "• Next: Work on $issue_num - $criterion"
      echo "  Start with: /pm:issue-start ${issue_num#\#}"
    else
      echo "• Next: $criterion"
    fi
  fi
else
  echo "✅ All acceptance criteria completed!"
  echo "• Consider closing task #$ARGUMENTS"
  echo "  Run: /pm:issue-close $ARGUMENTS"
fi

# Sync suggestion
if [[ "$criteria_mode" == "hybrid" ]] || [[ "$criteria_mode" == "issues" ]]; then
  # Check for mismatches
  mismatches=$(grep -E "^✅.*OPEN|^⬜.*CLOSED" /tmp/criteria-details.txt | wc -l)
  if [ $mismatches -gt 0 ]; then
    echo ""
    echo "⚠️ Found $mismatches state mismatches"
    echo "  Run: /pm:criteria-sync $ARGUMENTS --direction bidirectional"
  fi
fi
```

### 6. Clean Up

Remove temporary files:
```bash
rm -f /tmp/task-body.md /tmp/criteria-details.txt
rm -f /tmp/total_count.txt /tmp/completed_count.txt
```

## Integration

This command is called by:
- `/pm:issue-status` - For quick criteria overview
- `/pm:epic-status` - To aggregate criteria across all tasks
- `/pm:standup` - To report criteria progress

## Output Format

The command provides:
1. Visual progress bar
2. Detailed table of criteria (for hybrid/issues mode)
3. Assignment tracking
4. Completion timeline
5. Actionable next steps
6. Sync recommendations

This gives teams complete visibility into acceptance criteria progress at the task level.