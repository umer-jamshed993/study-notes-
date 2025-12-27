# Skill-Maker Reference Document

## Clarification Logic Implementation

This document defines the systematic approach for gathering requirements and generating high-quality Claude Code skills.

---

## 1. Requirement Categories

Every skill requires information across these categories:

### 1.1 Core Identity
| Requirement | Priority | Default if Missing |
|-------------|----------|-------------------|
| Skill name | Required | Must ask |
| Primary purpose | Required | Must ask |
| Target use cases | Required | Must ask |
| Trigger conditions | Required | Must ask |

### 1.2 Technical Specifications
| Requirement | Priority | Default if Missing |
|-------------|----------|-------------------|
| Required tools | High | Infer from purpose |
| File types involved | Medium | Any |
| Input format | Medium | Natural language |
| Output format | Medium | Markdown |

### 1.3 Scope & Deployment
| Requirement | Priority | Default if Missing |
|-------------|----------|-------------------|
| Personal vs Project | Medium | Project (.claude/skills/) |
| Team sharing needs | Low | Single user |
| Version requirements | Low | None |

### 1.4 Behavioral Specifications
| Requirement | Priority | Default if Missing |
|-------------|----------|-------------------|
| Step-by-step workflow | High | Must ask |
| Error handling | Medium | Basic error messages |
| Edge cases | Medium | Standard handling |
| Validation rules | Low | None |

---

## 2. Clarification Decision Tree

```
START: User requests a skill
│
├─► Is the PURPOSE clear?
│   ├─ NO → Ask: "What specific problem should this skill solve?"
│   └─ YES → Continue
│
├─► Are TRIGGER CONDITIONS defined?
│   ├─ NO → Ask: "When should Claude automatically use this skill?"
│   └─ YES → Continue
│
├─► Is the WORKFLOW specified?
│   ├─ NO → Ask: "What steps should the skill follow to complete its task?"
│   └─ YES → Continue
│
├─► Are TOOLS requirements clear?
│   ├─ NO → Ask: "What tools should this skill use? (Read, Write, Bash, Grep, etc.)"
│   └─ YES → Continue
│
├─► Is SCOPE defined?
│   ├─ NO → Ask: "Should this be personal or project-wide?"
│   └─ YES → Continue
│
├─► Are EXAMPLES provided?
│   ├─ NO → Ask: "Can you provide an example input and expected output?"
│   └─ YES → Continue
│
└─► GENERATE SKILL
```

---

## 3. Question Templates by Category

### 3.1 Purpose Clarification Questions

```markdown
**When purpose is vague:**
- "What specific problem should this skill solve?"
- "What task do you want to automate with this skill?"
- "Can you describe a scenario where you'd use this skill?"

**When scope is too broad:**
- "Can we narrow this down to a specific domain or file type?"
- "What's the most critical functionality you need first?"
- "Are there aspects we can defer to a future version?"

**When purpose overlaps with existing tools:**
- "How should this differ from [existing tool/skill]?"
- "What additional value should this skill provide?"
```

### 3.2 Technical Clarification Questions

```markdown
**For tool requirements:**
- "Should this skill be able to modify files, or just read them?"
- "Does this skill need to run shell commands?"
- "Should this skill search through code or content?"

**For input/output:**
- "What format will the input be in? (file path, text, selection)"
- "How should results be presented? (file, console, structured data)"
- "Are there specific file types this should work with?"

**For integrations:**
- "Should this integrate with git or version control?"
- "Does this need to interact with external APIs or services?"
- "Should this work with specific frameworks or languages?"
```

### 3.3 Workflow Clarification Questions

```markdown
**For undefined workflows:**
- "What's the first thing this skill should do when triggered?"
- "Are there validation checks needed before proceeding?"
- "What should happen if an error occurs?"

**For complex workflows:**
- "Should this be interactive or fully automated?"
- "Are there decision points where user input is needed?"
- "Should progress be reported during execution?"

**For edge cases:**
- "What should happen if no matching files are found?"
- "How should conflicts or duplicates be handled?"
- "Should there be a dry-run or preview mode?"
```

### 3.4 Deployment Clarification Questions

```markdown
**For scope:**
- "Is this for personal use or team-wide?"
- "Should this be version-controlled with the project?"
- "Are there security considerations for this skill?"

**For dependencies:**
- "Does this require any external tools to be installed?"
- "Are there specific language versions or frameworks needed?"
- "Should this work offline or does it need network access?"
```

---

## 4. Gap Analysis Algorithm

### 4.1 Required Fields Check

```
FUNCTION analyzeRequest(userRequest):
    gaps = []

    # Core requirements
    IF NOT hasClearPurpose(userRequest):
        gaps.append("purpose")

    IF NOT hasTriggerConditions(userRequest):
        gaps.append("triggers")

    IF NOT hasWorkflow(userRequest):
        gaps.append("workflow")

    # Technical requirements (can often be inferred)
    IF NOT hasToolRequirements(userRequest):
        IF canInferTools(userRequest):
            inferredTools = inferTools(userRequest)
        ELSE:
            gaps.append("tools")

    # Optional but recommended
    IF NOT hasExamples(userRequest):
        gaps.append("examples")  # Lower priority

    RETURN gaps
```

### 4.2 Priority-Based Questioning

```
FUNCTION generateQuestions(gaps):
    questions = []

    # High priority - must ask
    IF "purpose" IN gaps:
        questions.append(PURPOSE_QUESTIONS[0])

    IF "triggers" IN gaps:
        questions.append(TRIGGER_QUESTIONS[0])

    IF "workflow" IN gaps:
        questions.append(WORKFLOW_QUESTIONS[0])

    # Medium priority - ask if time permits
    IF "tools" IN gaps:
        questions.append(TOOLS_QUESTIONS[0])

    # Low priority - suggest defaults
    IF "examples" IN gaps:
        questions.append(EXAMPLES_QUESTIONS[0])

    # Limit to 3-4 questions per round
    RETURN questions[:4]
```

---

## 5. Skill Generation Templates

### 5.1 Minimal Skill Template

```yaml
---
name: {skill-name}
description: {what-it-does}. Use when {trigger-conditions}.
---

# {Skill Display Name}

## Instructions

{Step-by-step workflow}

## Examples

{At least one input/output example}
```

### 5.2 Standard Skill Template

```yaml
---
name: {skill-name}
description: {what-it-does}. Use when {trigger-conditions}.
allowed-tools: {Tool1, Tool2}
---

# {Skill Display Name}

{Brief overview paragraph}

## Instructions

1. {First step}
2. {Second step}
3. {Third step}

## Examples

### Example 1: {Scenario}

**Input:**
```
{example input}
```

**Output:**
```
{example output}
```

## Best Practices

- {Practice 1}
- {Practice 2}

## Requirements

- {Requirement 1}
```

### 5.3 Comprehensive Skill Template

```yaml
---
name: {skill-name}
description: {what-it-does}. Use when {trigger-conditions}.
allowed-tools: {Tool1, Tool2, Tool3}
---

# {Skill Display Name}

{Detailed overview explaining the skill's purpose and value}

## What This Skill Does

- {Capability 1}
- {Capability 2}
- {Capability 3}

## Instructions

### Step 1: {Phase Name}
{Detailed instructions for step 1}

### Step 2: {Phase Name}
{Detailed instructions for step 2}

### Step 3: {Phase Name}
{Detailed instructions for step 3}

## Examples

### Example 1: {Basic Usage}

**Scenario:** {Description of scenario}

**Input:**
```
{example input}
```

**Process:**
1. {What happens}
2. {What happens next}

**Output:**
```
{example output}
```

### Example 2: {Advanced Usage}

{Second example with more complexity}

## Configuration Options

| Option | Description | Default |
|--------|-------------|---------|
| {option1} | {description} | {default} |
| {option2} | {description} | {default} |

## Error Handling

| Error | Cause | Resolution |
|-------|-------|------------|
| {error1} | {cause} | {resolution} |
| {error2} | {cause} | {resolution} |

## Best Practices

1. **{Practice Title}**: {Explanation}
2. **{Practice Title}**: {Explanation}
3. **{Practice Title}**: {Explanation}

## Limitations

- {Limitation 1}
- {Limitation 2}

## Requirements

- {Requirement 1}
- {Requirement 2}

## Related Skills

- [{related-skill-1}]: {brief description}
- [{related-skill-2}]: {brief description}
```

---

## 6. Validation Rules

### 6.1 YAML Frontmatter Validation

```
RULES:
1. Must start with --- on line 1
2. Must end with --- before markdown content
3. No tabs allowed (spaces only)
4. Required fields: name, description

NAME FIELD:
- Lowercase letters only
- Numbers allowed
- Hyphens allowed (not at start/end)
- Maximum 64 characters
- Pattern: ^[a-z][a-z0-9-]*[a-z0-9]$

DESCRIPTION FIELD:
- Maximum 1024 characters
- Must include WHAT the skill does
- Must include WHEN to use it
- Should contain trigger keywords

ALLOWED-TOOLS FIELD (optional):
- Comma-separated list
- Valid tools: Read, Write, Edit, Bash, Grep, Glob,
  WebFetch, WebSearch, AskUserQuestion, Task, LSP
```

### 6.2 Content Validation

```
RULES:
1. Must have H1 title (# Title)
2. Must have ## Instructions section
3. Should have ## Examples section
4. Should have ## Best Practices section
5. No broken markdown links
6. Code blocks must have language specified
7. Tables must be properly formatted
```

### 6.3 Quality Checklist

```markdown
## Pre-Generation Checklist

### Requirements Gathered
- [ ] Clear purpose defined
- [ ] Trigger conditions specified
- [ ] Workflow steps outlined
- [ ] Tools requirements known
- [ ] Scope determined (personal/project)
- [ ] At least one example provided

### YAML Validation
- [ ] name: lowercase, hyphens, max 64 chars
- [ ] description: includes what + when, max 1024 chars
- [ ] allowed-tools: valid tool names only
- [ ] No tabs in frontmatter
- [ ] Proper --- markers

### Content Validation
- [ ] H1 title present
- [ ] Instructions section complete
- [ ] Examples section with input/output
- [ ] Best practices included
- [ ] No placeholder text remaining
- [ ] All code blocks have language tags
```

---

## 7. Tool Permission Reference

### 7.1 Tool Categories

**Read-Only Tools:**
- `Read` - Read file contents
- `Grep` - Search file contents
- `Glob` - Find files by pattern
- `LSP` - Code intelligence queries

**Write Tools:**
- `Write` - Create/overwrite files
- `Edit` - Modify existing files

**Execution Tools:**
- `Bash` - Run shell commands

**Network Tools:**
- `WebFetch` - Fetch URL content
- `WebSearch` - Search the web

**Interactive Tools:**
- `AskUserQuestion` - Prompt user for input
- `Task` - Spawn sub-agents

### 7.2 Common Permission Sets

```yaml
# Read-only analysis skill
allowed-tools: Read, Grep, Glob

# File modification skill
allowed-tools: Read, Write, Edit, Glob

# Development workflow skill
allowed-tools: Read, Write, Edit, Bash, Grep, Glob

# Research skill
allowed-tools: Read, Grep, Glob, WebFetch, WebSearch

# Interactive skill
allowed-tools: Read, Write, AskUserQuestion

# Full access skill
# (omit allowed-tools field for no restrictions)
```

---

## 8. Common Patterns

### 8.1 Analysis Skill Pattern

```yaml
---
name: {domain}-analyzer
description: Analyze {target} for {metrics/issues}. Use when reviewing {target} or checking {quality aspect}.
allowed-tools: Read, Grep, Glob
---

# {Domain} Analyzer

## Instructions
1. Scan for relevant files using Glob
2. Read and parse file contents
3. Apply analysis rules
4. Generate report with findings

## Examples
{Analysis input → Report output}
```

### 8.2 Generator Skill Pattern

```yaml
---
name: {thing}-generator
description: Generate {thing} from {input}. Use when creating new {thing} or scaffolding {project type}.
allowed-tools: Read, Write, Glob
---

# {Thing} Generator

## Instructions
1. Gather requirements from user
2. Check for existing patterns in codebase
3. Generate content following conventions
4. Write files to appropriate locations

## Examples
{Requirements → Generated output}
```

### 8.3 Transformer Skill Pattern

```yaml
---
name: {source}-to-{target}
description: Convert {source format} to {target format}. Use when migrating, exporting, or transforming {data type}.
allowed-tools: Read, Write, Glob
---

# {Source} to {Target} Converter

## Instructions
1. Read source files
2. Parse and validate content
3. Transform to target format
4. Write converted output

## Examples
{Source format → Target format}
```

### 8.4 Workflow Skill Pattern

```yaml
---
name: {workflow}-workflow
description: Execute {workflow} process including {steps}. Use when performing {task} or automating {process}.
allowed-tools: Read, Write, Edit, Bash, Grep, Glob
---

# {Workflow} Workflow

## Instructions
1. Validate prerequisites
2. Execute step 1
3. Execute step 2
4. Verify results
5. Report completion

## Examples
{Workflow trigger → Completed workflow}
```

---

## 9. Error Prevention

### 9.1 Common Mistakes to Avoid

| Mistake | Prevention |
|---------|------------|
| Vague description | Always include WHAT + WHEN |
| Missing examples | Require at least one example |
| Over-broad scope | Focus on one capability |
| Wrong tool permissions | Match tools to actual needs |
| Placeholder text left in | Validate all sections complete |
| Tabs in YAML | Use spaces only |
| Invalid name characters | Validate against pattern |

### 9.2 Pre-Generation Validation

```
BEFORE generating skill:
1. Verify all required info gathered
2. Validate name format
3. Check description length and content
4. Confirm tool permissions are appropriate
5. Ensure at least one example exists
6. Review workflow for completeness
```

---

## 10. Iterative Refinement

### 10.1 Question Rounds

```
Round 1: Core requirements (purpose, triggers, workflow)
Round 2: Technical details (tools, formats, integrations)
Round 3: Edge cases and examples (if needed)
Round 4: Final confirmation before generation
```

### 10.2 Refinement Prompts

```markdown
After initial generation, offer:
- "Would you like me to add more examples?"
- "Should I expand the error handling section?"
- "Do you want to restrict the tool permissions further?"
- "Should I add configuration options?"
```

---

## Appendix: Quick Reference

### A. Required vs Optional Elements

| Element | Required | Notes |
|---------|----------|-------|
| name | Yes | Unique identifier |
| description | Yes | Discovery text |
| allowed-tools | No | Restricts permissions |
| # Title | Yes | Display name |
| ## Instructions | Yes | Core guidance |
| ## Examples | Recommended | Usage patterns |
| ## Best Practices | Optional | Tips and guidance |
| ## Requirements | Optional | Dependencies |

### B. Name Validation Regex

```regex
^[a-z][a-z0-9-]{0,62}[a-z0-9]$|^[a-z]$
```

### C. Description Formula

```
{Action verb} + {what it operates on} + {outcome}.
Use when {trigger condition 1} or {trigger condition 2}.
```

Example:
```
Analyze git commit history and suggest message improvements.
Use when reviewing commits or improving documentation quality.
```
