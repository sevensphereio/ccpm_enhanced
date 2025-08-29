---
allowed-tools: Bash, Read, Write, LS, Task
---

# Epic Decompose

Break epic into concrete, actionable tasks with structured acceptance criteria support.

## Usage
```
/pm:epic-decompose <feature_name> [--criteria-mode <mode>]
```

Options:
- `--criteria-mode checkbox`: Traditional checkbox-only criteria (default)
- `--criteria-mode issues`: Create sub-issues for all criteria
- `--criteria-mode hybrid`: Checkboxes with linked sub-issues

## Required Rules

**IMPORTANT:** Before executing this command, read and follow:
- `.claude/rules/datetime.md` - For getting real current date/time

## Preflight Checklist

Before proceeding, complete these validation steps.
Do not bother the user with preflight checks progress ("I'm not going to ..."). Just do them and move on.

1. **Verify epic exists:**
   - Check if `.claude/epics/$ARGUMENTS/epic.md` exists
   - If not found, tell user: "❌ Epic not found: $ARGUMENTS. First create it with: /pm:prd-parse $ARGUMENTS"
   - Stop execution if epic doesn't exist

2. **Check for existing tasks:**
   - Check if any numbered task files (001.md, 002.md, etc.) already exist in `.claude/epics/$ARGUMENTS/`
   - If tasks exist, list them and ask: "⚠️ Found {count} existing tasks. Delete and recreate all tasks? (yes/no)"
   - Only proceed with explicit 'yes' confirmation
   - If user says no, suggest: "View existing tasks with: /pm:epic-show $ARGUMENTS"

3. **Check configuration:**
   - Read `.claude/config/pm.yaml` if exists to get default criteria mode
   - Parse command arguments for --criteria-mode override
   - Default to 'hybrid' if not specified

4. **Validate epic frontmatter:**
   - Verify epic has valid frontmatter with: name, status, created, prd
   - If invalid, tell user: "❌ Invalid epic frontmatter. Please check: .claude/epics/$ARGUMENTS/epic.md"

5. **Check epic status:**
   - If epic status is already "completed", warn user: "⚠️ Epic is marked as completed. Are you sure you want to decompose it again?"

## Instructions

You are decomposing an epic into specific, actionable tasks for: **$ARGUMENTS**

### 1. Read the Epic
- Load the epic from `.claude/epics/$ARGUMENTS/epic.md`
- Understand the technical approach and requirements
- Review the task breakdown preview
- Determine criteria mode from config or command arguments

### 2. Analyze for Parallel Creation

Determine if tasks can be created in parallel:
- If tasks are mostly independent: Create in parallel using Task agents
- If tasks have complex dependencies: Create sequentially
- For best results: Group independent tasks for parallel creation

### 3. Parallel Task Creation (When Possible)

If tasks can be created in parallel, spawn sub-agents:

```yaml
Task:
  description: "Create task files batch {X}"
  subagent_type: "general-purpose"
  prompt: |
    Create task files for epic: $ARGUMENTS
    Criteria mode: $CRITERIA_MODE

    Tasks to create:
    - {list of 3-4 tasks for this batch}

    For each task:
    1. Create file: .claude/epics/$ARGUMENTS/{number}.md
    2. Use exact format with frontmatter and all sections
    3. Follow task breakdown from epic
    4. Set parallel/depends_on fields appropriately
    5. Number sequentially (001.md, 002.md, etc.)
    6. Structure acceptance criteria based on mode

    Return: List of files created
```

### 4. Task File Format with Enhanced Frontmatter

For each task, create a file with this exact structure:

```markdown
---
name: [Task Title]
status: open
created: [Current ISO date/time]
updated: [Current ISO date/time]
github: [Will be updated when synced to GitHub]
depends_on: []  # List of task numbers this depends on, e.g., [001, 002]
parallel: true  # Can this run in parallel with other tasks?
conflicts_with: []  # Tasks that modify same files, e.g., [003, 004]
criteria_mode: hybrid  # Mode for acceptance criteria: checkbox, issues, or hybrid
acceptance_criteria:
  - id: "ac-001"
    text: "Specific criterion 1"
    description: "Detailed description of what this criterion means"
    test_approach: "How to verify this criterion is met"
    completed: false
    github_issue: null  # Will be populated when synced
  - id: "ac-002"
    text: "Specific criterion 2"
    description: "Detailed description"
    test_approach: "Testing approach"
    completed: false
    github_issue: null
---

# Task: [Task Title]

## Description
Clear, concise description of what needs to be done

## Acceptance Criteria
- [ ] Specific criterion 1
- [ ] Specific criterion 2
- [ ] Specific criterion 3

## Technical Details
- Implementation approach
- Key considerations
- Code locations/files affected

## Dependencies
- [ ] Task/Issue dependencies
- [ ] External dependencies

## Effort Estimate
- Size: XS/S/M/L/XL
- Hours: estimated hours
- Parallel: true/false (can run in parallel with other tasks)

## Definition of Done
- [ ] Code implemented
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] Code reviewed
- [ ] Deployed to staging
```

### 5. Create Criteria Directory Structure

For tasks with structured criteria (hybrid or issues mode), create supporting files:

```bash
# Create criteria directory for the epic
mkdir -p .claude/epics/$ARGUMENTS/criteria

# For each task with structured criteria, create YAML file
for task in tasks_with_criteria:
  cat > .claude/epics/$ARGUMENTS/criteria/{task_number}-criteria.yaml << EOF
task_id: "{task_number}"
task_name: "{task_name}"
criteria_mode: "{mode}"
criteria:
  - id: "ac-001"
    text: "{criterion_text}"
    description: |
      {detailed_description}
    test_approach: "{test_approach}"
    success_conditions:
      - {condition_1}
      - {condition_2}
    github_issue: null
    completed: false
EOF
```

### 6. Task Naming Convention
Save tasks as: `.claude/epics/$ARGUMENTS/{task_number}.md`
- Use sequential numbering: 001.md, 002.md, etc.
- Keep task titles short but descriptive

### 7. Frontmatter Guidelines
- **name**: Use a descriptive task title (without "Task:" prefix)
- **status**: Always start with "open" for new tasks
- **created**: Get REAL current datetime by running: `date -u +"%Y-%m-%dT%H:%M:%SZ"`
- **updated**: Use the same real datetime as created for new tasks
- **github**: Leave placeholder text - will be updated during sync
- **depends_on**: List task numbers that must complete before this can start (e.g., [001, 002])
- **parallel**: Set to true if this can run alongside other tasks without conflicts
- **conflicts_with**: List task numbers that modify the same files (helps coordination)
- **criteria_mode**: Inherit from epic config or command argument
- **acceptance_criteria**: Structured array with id, text, description, test_approach

### 8. Task Types to Consider
- **Setup tasks**: Environment, dependencies, scaffolding
- **Data tasks**: Models, schemas, migrations
- **API tasks**: Endpoints, services, integration
- **UI tasks**: Components, pages, styling
- **Testing tasks**: Unit tests, integration tests
- **Documentation tasks**: README, API docs
- **Deployment tasks**: CI/CD, infrastructure

### 9. Parallelization
Mark tasks with `parallel: true` if they can be worked on simultaneously without conflicts.

### 10. Execution Strategy

Choose based on task count and complexity:

**Small Epic (< 5 tasks)**: Create sequentially for simplicity

**Medium Epic (5-10 tasks)**:
- Batch into 2-3 groups
- Spawn agents for each batch
- Consolidate results

**Large Epic (> 10 tasks)**:
- Analyze dependencies first
- Group independent tasks
- Launch parallel agents (max 5 concurrent)
- Create dependent tasks after prerequisites

Example for parallel execution:
```markdown
Spawning 3 agents for parallel task creation:
- Agent 1: Creating tasks 001-003 (Database layer)
- Agent 2: Creating tasks 004-006 (API layer)
- Agent 3: Creating tasks 007-009 (UI layer)
```

### 11. Task Dependency Validation

When creating tasks with dependencies:
- Ensure referenced dependencies exist (e.g., if Task 003 depends on Task 002, verify 002 was created)
- Check for circular dependencies (Task A → Task B → Task A)
- If dependency issues found, warn but continue: "⚠️ Task dependency warning: {details}"

### 12. Update Epic with Task Summary

After creating all tasks, update the epic file by adding this section:
```markdown
## Tasks Created
- [ ] 001.md - {Task Title} (parallel: true/false, criteria: {count})
- [ ] 002.md - {Task Title} (parallel: true/false, criteria: {count})
- etc.

Total tasks: {count}
Parallel tasks: {parallel_count}
Sequential tasks: {sequential_count}
Total acceptance criteria: {total_criteria_count}
Criteria mode: {mode}
Estimated total effort: {sum of hours}
```

Also update the epic's frontmatter:
```yaml
criteria_mode: hybrid  # Add this field
total_criteria: {count}  # Add total criteria count
```

### 13. Quality Validation

Before finalizing tasks, verify:
- [ ] All tasks have clear acceptance criteria
- [ ] Each criterion has description and test approach (for hybrid/issues mode)
- [ ] Task sizes are reasonable (1-3 days each)
- [ ] Dependencies are logical and achievable
- [ ] Parallel tasks don't conflict with each other
- [ ] Combined tasks cover all epic requirements
- [ ] Criteria IDs are unique within each task

### 14. Post-Decomposition

After successfully creating tasks:
1. Confirm: "✅ Created {count} tasks for epic: $ARGUMENTS"
2. Show summary:
   - Total tasks created
   - Total acceptance criteria across all tasks
   - Criteria mode being used
   - Parallel vs sequential breakdown
   - Total estimated effort
3. If hybrid/issues mode: "✅ Prepared {criteria_count} acceptance criteria for sub-issue creation"
4. Suggest next step: "Ready to sync to GitHub? Run: /pm:epic-sync $ARGUMENTS"

## Error Recovery

If any step fails:
- If task creation partially completes, list which tasks were created
- Provide option to clean up partial tasks
- Never leave the epic in an inconsistent state

## Configuration Support

Check for `.claude/config/pm.yaml` and use these defaults:
```yaml
acceptance_criteria:
  mode: "hybrid"  # Default mode if not specified
  create_descriptions: true
  require_test_approach: true
  auto_number: true
```

Aim for tasks that can be completed in 1-3 days each. Break down larger tasks into smaller, manageable pieces for the "$ARGUMENTS" epic.