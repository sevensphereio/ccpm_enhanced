---
allowed-tools: Bash, Read, LS
---

# Issue Show

Display comprehensive information about a GitHub issue, including sub-issues and acceptance criteria.

## Usage
```
/pm:issue-show <issue_number>
```

## Instructions

You are displaying comprehensive information about a GitHub issue and related sub-issues for: **Issue #$ARGUMENTS**

### 1. Fetch Issue Data
- Use `gh issue view #$ARGUMENTS` to get GitHub issue details
- Look for local task file: first check `.claude/epics/*/$ARGUMENTS.md` (new naming)
- If not found, search for file with `github:.*issues/$ARGUMENTS` in frontmatter (old naming)
- Check for related issues and sub-tasks

### 2. Issue Overview
Display issue header:
```
🎫 Issue #$ARGUMENTS: {Issue Title}
   Status: {open/closed}
   Labels: {labels}
   Assignee: {assignee}
   Created: {creation_date}
   Updated: {last_update}
   
📝 Description:
{issue_description}
```

### 3. Local File Mapping
If local task file exists:
```
📁 Local Files:
   Task file: .claude/epics/{epic_name}/{task_file}
   Updates: .claude/epics/{epic_name}/updates/$ARGUMENTS/
   Criteria: .claude/epics/{epic_name}/criteria/{task_number}-criteria.yaml
   Last local update: {timestamp}
```

### 4. Acceptance Criteria (Enhanced)

Check if task has acceptance criteria sub-issues:

```bash
# Get issue body
gh issue view $ARGUMENTS --json body -q .body > /tmp/issue-body.md

# Check for linked criteria
if grep -q "→ #[0-9]" /tmp/issue-body.md; then
  echo "📋 Acceptance Criteria (with sub-issues):"
  echo "────────────────────────────────────────"
  
  # Parse criteria with links
  grep -E "^- \[[x ]\].*\[→ #[0-9]+\]" /tmp/issue-body.md | while read -r line; do
    if [[ "$line" =~ ^-\ \[([x ])\]\ (.+)\ \[→\ #([0-9]+)\] ]]; then
      checkbox="${BASH_REMATCH[1]}"
      text="${BASH_REMATCH[2]}"
      issue_num="${BASH_REMATCH[3]}"
      
      # Get sub-issue details
      sub_info=$(gh issue view $issue_num --json state,assignees 2>/dev/null)
      if [ $? -eq 0 ]; then
        sub_state=$(echo "$sub_info" | jq -r .state)
        sub_assignee=$(echo "$sub_info" | jq -r '.assignees[0].login // "unassigned"')
        
        if [[ "$checkbox" == "x" ]] || [[ "$sub_state" == "CLOSED" ]]; then
          echo "   ✅ #$issue_num: $text"
        else
          echo "   ⬜ #$issue_num: $text"
        fi
        echo "      └─ Status: $sub_state | Assignee: $sub_assignee"
      fi
    fi
  done
  
  # Show criteria progress
  total=$(grep -c "^- \[.\]" /tmp/issue-body.md)
  completed=$(grep -c "^- \[x\]" /tmp/issue-body.md)
  percentage=$((completed * 100 / total))
  
  echo ""
  echo "   Progress: $completed/$total ($percentage%)"
  printf "   ["
  for ((i=0; i<20; i++)); do
    if [ $i -lt $((percentage / 5)) ]; then
      printf "█"
    else
      printf "░"
    fi
  done
  printf "] $percentage%%\n"
  
elif grep -q "^- \[.\]" /tmp/issue-body.md; then
  # Traditional checkbox-only criteria
  echo "📋 Acceptance Criteria:"
  echo "──────────────────────"
  
  grep "^- \[.\]" /tmp/issue-body.md | while read -r line; do
    if [[ "$line" =~ ^\-\ \[x\] ]]; then
      echo "   ✅ ${line#- \[x\] }"
    else
      echo "   ⬜ ${line#- \[ \] }"
    fi
  done
fi
```

### 5. Sub-Issues and Dependencies
Show related issues:
```
🔗 Related Issues:
   Parent Epic: #{parent_number} - {parent_title}
   
   Sub-Issues (Acceptance Criteria):
   - #{sub1} - {sub1_title} [{status}]
   - #{sub2} - {sub2_title} [{status}]
   
   Dependencies:
   - Depends on: #{dep1}, #{dep2}
   - Blocks: #{blocked1}, #{blocked2}
```

### 6. Task Progress
If issue is a task with sub-tasks:
```
📊 Task Progress:
   ├─ Database schema [✓]
   ├─ API endpoints [✓]
   ├─ Frontend components [in progress]
   └─ Tests [pending]
   
   Overall: 50% complete
```

### 7. Recent Activity
Show recent comments and state changes:
```
💬 Recent Activity:
   - 2h ago: @user commented "Starting work on this"
   - 1d ago: Label 'in-progress' added
   - 2d ago: Assigned to @user
```

### 8. Worktree Information
If worktree exists for the epic:
```
🌳 Worktree:
   Path: ../epic-{epic_name}
   Branch: epic/{epic_name}
   Status: {clean/modified}
```

### 9. Available Actions
Suggest next steps based on issue state:
```
🎯 Available Actions:
   - Start work: /pm:issue-start $ARGUMENTS
   - Sync criteria: /pm:criteria-sync $ARGUMENTS
   - View criteria details: /pm:criteria-status $ARGUMENTS
   - Update progress: /pm:issue-sync $ARGUMENTS
   - Close issue: /pm:issue-close $ARGUMENTS
```

## Implementation Details

```bash
#!/bin/bash

# Get issue information
issue_info=$(gh issue view $ARGUMENTS --json title,state,labels,assignees,body,createdAt,updatedAt)

# Extract fields
title=$(echo "$issue_info" | jq -r .title)
state=$(echo "$issue_info" | jq -r .state)
labels=$(echo "$issue_info" | jq -r '.labels[].name' | tr '\n' ', ' | sed 's/,$//')
assignees=$(echo "$issue_info" | jq -r '.assignees[].login' | tr '\n' ', ' | sed 's/,$//')
created=$(echo "$issue_info" | jq -r .createdAt)
updated=$(echo "$issue_info" | jq -r .updatedAt)

# Display header
echo "🎫 Issue #$ARGUMENTS: $title"
echo "   Status: $state"
echo "   Labels: ${labels:-none}"
echo "   Assignee: ${assignees:-unassigned}"
echo "   Created: $created"
echo "   Updated: $updated"

# Check for local file
task_file=$(find .claude/epics -name "$ARGUMENTS.md" -type f 2>/dev/null | head -1)

if [ -f "$task_file" ]; then
  epic_name=$(echo "$task_file" | sed 's|.*/epics/\([^/]*\)/.*|\1|')
  
  echo ""
  echo "📁 Local Files:"
  echo "   Task file: $task_file"
  
  # Check for updates directory
  updates_dir=".claude/epics/$epic_name/updates/$ARGUMENTS"
  if [ -d "$updates_dir" ]; then
    echo "   Updates: $updates_dir"
    update_count=$(ls "$updates_dir"/*.md 2>/dev/null | wc -l)
    echo "   Update files: $update_count"
  fi
  
  # Check for criteria file
  criteria_file=".claude/epics/$epic_name/criteria/$ARGUMENTS-criteria.yaml"
  if [ -f "$criteria_file" ]; then
    echo "   Criteria: $criteria_file"
  fi
  
  # Check criteria mode
  criteria_mode=$(grep '^criteria_mode:' "$task_file" | sed 's/^criteria_mode: *//')
  if [ -n "$criteria_mode" ]; then
    echo "   Criteria mode: $criteria_mode"
  fi
fi

# Display acceptance criteria with enhanced sub-issue support
# [Implementation continues as shown in section 4 above]

# Check for parent/child relationships
echo ""
echo "🔗 Related Issues:"

# Check if this is a sub-issue
parent=$(gh api /repos/{owner}/{repo}/issues/$ARGUMENTS 2>/dev/null | jq -r '.parent.number // empty')
if [ -n "$parent" ]; then
  parent_title=$(gh issue view $parent --json title -q .title 2>/dev/null)
  echo "   Parent: #$parent - $parent_title"
fi

# Check for sub-issues (criteria)
if [ -f "$task_file" ]; then
  # Extract criterion issue numbers from task file
  grep "github_issue:" "$task_file" | grep -v "null" | sed 's/.*github_issue: *//' | while read issue_num; do
    if [ -n "$issue_num" ]; then
      sub_info=$(gh issue view $issue_num --json title,state 2>/dev/null)
      if [ $? -eq 0 ]; then
        sub_title=$(echo "$sub_info" | jq -r .title)
        sub_state=$(echo "$sub_info" | jq -r .state)
        echo "   └─ Criterion #$issue_num: $sub_title [$sub_state]"
      fi
    fi
  done
fi

# Suggest actions
echo ""
echo "🎯 Available Actions:"

if [[ "$state" == "OPEN" ]]; then
  echo "   - Start work: /pm:issue-start $ARGUMENTS"
  
  if [[ "$criteria_mode" == "hybrid" ]] || [[ "$criteria_mode" == "issues" ]]; then
    echo "   - Sync criteria: /pm:criteria-sync $ARGUMENTS"
    echo "   - View criteria details: /pm:criteria-status $ARGUMENTS"
  fi
  
  echo "   - Update progress: /pm:issue-sync $ARGUMENTS"
  echo "   - Close issue: /pm:issue-close $ARGUMENTS"
else
  echo "   - Reopen: /pm:issue-reopen $ARGUMENTS"
fi
```

## Error Handling

- If issue not found: "❌ Issue #$ARGUMENTS not found on GitHub"
- If no GitHub access: Suggest running `/pm:init`
- If local file missing: Note that local sync may be needed

## Integration

This enhanced version integrates with:
- `/pm:criteria-status` - For detailed criteria view
- `/pm:criteria-sync` - To synchronize states
- `/pm:issue-sync` - To update progress
- `/pm:issue-start` - To begin work