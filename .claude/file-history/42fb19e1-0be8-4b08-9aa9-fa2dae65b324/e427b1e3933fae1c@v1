# Requirements Framework for Skill Generation

## Overview

This framework defines the structured approach for gathering, validating, and processing skill requirements before generation. It ensures consistent, high-quality skill output by enforcing mandatory information collection and validation gates.

---

## 1. Requirements Collection Model

### 1.1 Requirement Tiers

```
┌─────────────────────────────────────────────────────────────┐
│                    TIER 1: MANDATORY                        │
│  Must be explicitly provided or clarified before generation │
├─────────────────────────────────────────────────────────────┤
│  • Skill Purpose         - What problem does it solve?      │
│  • Trigger Conditions    - When should Claude use it?       │
│  • Core Workflow         - What steps does it follow?       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    TIER 2: IMPORTANT                        │
│    Should be gathered; can use intelligent defaults         │
├─────────────────────────────────────────────────────────────┤
│  • Tool Requirements     - Default: infer from workflow     │
│  • Input/Output Format   - Default: natural language/MD     │
│  • Deployment Scope      - Default: project-wide            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    TIER 3: ENHANCEMENT                      │
│        Optional; improves quality if provided               │
├─────────────────────────────────────────────────────────────┤
│  • Usage Examples        - Concrete input/output samples    │
│  • Edge Cases            - Error handling scenarios         │
│  • Best Practices        - Usage recommendations            │
│  • Related Skills        - Integration points               │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Requirement Specification Schema

```yaml
RequirementSpec:
  # Tier 1 - Mandatory
  purpose:
    type: string
    required: true
    validation: min_length(20)
    prompt_if_missing: "What specific problem should this skill solve?"

  triggers:
    type: array[string]
    required: true
    min_items: 1
    prompt_if_missing: "When should Claude automatically use this skill?"

  workflow:
    type: array[step]
    required: true
    min_items: 2
    prompt_if_missing: "What steps should this skill follow?"

  # Tier 2 - Important
  tools:
    type: array[tool_name]
    required: false
    default: infer_from_workflow
    valid_values: [Read, Write, Edit, Bash, Grep, Glob, WebFetch, WebSearch, AskUserQuestion, Task, LSP]

  input_format:
    type: string
    required: false
    default: "natural_language"

  output_format:
    type: string
    required: false
    default: "markdown"

  scope:
    type: enum
    required: false
    default: "project"
    valid_values: [personal, project]

  # Tier 3 - Enhancement
  examples:
    type: array[example]
    required: false
    recommended: true

  edge_cases:
    type: array[string]
    required: false

  best_practices:
    type: array[string]
    required: false

  related_skills:
    type: array[string]
    required: false
```

---

## 2. Clarification Engine

### 2.1 Gap Detection Algorithm

```
FUNCTION detectGaps(userRequest):
    requirements = parseRequest(userRequest)
    gaps = {
        mandatory: [],
        important: [],
        enhancement: []
    }

    # Check Tier 1 (Mandatory)
    IF requirements.purpose IS empty OR vague:
        gaps.mandatory.append({
            field: "purpose",
            question: "What specific problem should this skill solve?",
            examples: ["Automate code review", "Generate documentation", "Validate configurations"]
        })

    IF requirements.triggers IS empty:
        gaps.mandatory.append({
            field: "triggers",
            question: "When should Claude automatically use this skill?",
            examples: ["When user asks about X", "When working with .yaml files", "After code changes"]
        })

    IF requirements.workflow IS empty OR incomplete:
        gaps.mandatory.append({
            field: "workflow",
            question: "What steps should this skill follow to complete its task?",
            examples: ["1. Read files 2. Analyze 3. Report", "1. Gather input 2. Transform 3. Output"]
        })

    # Check Tier 2 (Important) - only if Tier 1 complete
    IF gaps.mandatory IS empty:
        IF requirements.tools IS empty AND cannotInfer(requirements):
            gaps.important.append({
                field: "tools",
                question: "What tools should this skill use?",
                options: ["Read/Write (file operations)", "Bash (commands)", "Grep/Glob (search)", "Web tools"]
            })

        IF requirements.scope IS ambiguous:
            gaps.important.append({
                field: "scope",
                question: "Should this be personal (~/.claude/skills/) or project-wide (.claude/skills/)?"
            })

    # Check Tier 3 (Enhancement) - suggest but don't block
    IF requirements.examples IS empty:
        gaps.enhancement.append({
            field: "examples",
            suggestion: "Would you like to provide an example input and expected output?"
        })

    RETURN gaps
```

### 2.2 Question Prioritization

```
FUNCTION prioritizeQuestions(gaps):
    questions = []

    # Always ask mandatory gaps first
    FOR gap IN gaps.mandatory:
        questions.append({
            priority: "HIGH",
            blocking: true,
            question: gap.question,
            field: gap.field
        })

    # Add important gaps if we have room
    IF length(questions) < 4:
        FOR gap IN gaps.important:
            questions.append({
                priority: "MEDIUM",
                blocking: false,
                question: gap.question,
                field: gap.field
            })

    # Suggest enhancements only after core is complete
    IF gaps.mandatory IS empty AND gaps.important IS empty:
        FOR gap IN gaps.enhancement:
            questions.append({
                priority: "LOW",
                blocking: false,
                question: gap.suggestion,
                field: gap.field
            })

    # Return max 4 questions per round
    RETURN questions[:4]
```

### 2.3 Intelligent Defaults

```yaml
DefaultValues:
  tools:
    rules:
      - IF workflow mentions "read" OR "analyze": [Read, Grep, Glob]
      - IF workflow mentions "create" OR "generate": [Read, Write]
      - IF workflow mentions "modify" OR "update": [Read, Write, Edit]
      - IF workflow mentions "run" OR "execute": [Bash]
      - IF workflow mentions "search" OR "find": [Grep, Glob]
      - IF workflow mentions "fetch" OR "download": [WebFetch]
      - ELSE: [Read, Grep, Glob]  # Safe default

  scope:
    rules:
      - IF mentions "team" OR "project" OR "shared": project
      - IF mentions "personal" OR "my" OR "local": personal
      - ELSE: project  # Default to project-wide

  input_format:
    rules:
      - IF mentions "file" OR "path": file_path
      - IF mentions "code" OR "snippet": code_block
      - IF mentions "json" OR "yaml": structured_data
      - ELSE: natural_language

  output_format:
    rules:
      - IF mentions "file" OR "save": file_output
      - IF mentions "json": json
      - IF mentions "table" OR "report": markdown_table
      - ELSE: markdown
```

---

## 3. Validation Gates

### 3.1 Pre-Generation Validation

```
GATE 1: Mandatory Requirements
┌────────────────────────────────────────┐
│ □ Purpose is clear and specific        │
│ □ At least one trigger condition       │
│ □ Workflow has 2+ concrete steps       │
├────────────────────────────────────────┤
│ PASS: Continue to Gate 2               │
│ FAIL: Ask clarifying questions         │
└────────────────────────────────────────┘
            │
            ▼
GATE 2: Technical Validity
┌────────────────────────────────────────┐
│ □ Skill name is valid format           │
│ □ Tools list contains valid tools      │
│ □ No conflicting requirements          │
├────────────────────────────────────────┤
│ PASS: Continue to Gate 3               │
│ FAIL: Resolve conflicts/errors         │
└────────────────────────────────────────┘
            │
            ▼
GATE 3: Quality Check
┌────────────────────────────────────────┐
│ □ Description under 1024 chars         │
│ □ Description includes WHAT and WHEN   │
│ □ Workflow is actionable               │
├────────────────────────────────────────┤
│ PASS: Generate skill                   │
│ FAIL: Refine requirements              │
└────────────────────────────────────────┘
```

### 3.2 Post-Generation Validation

```
FUNCTION validateGeneratedSkill(skill):
    errors = []
    warnings = []

    # YAML Validation
    IF NOT startsWithYAMLMarker(skill):
        errors.append("Missing opening --- marker")

    IF NOT hasValidName(skill.name):
        errors.append("Invalid name format")

    IF length(skill.description) > 1024:
        errors.append("Description exceeds 1024 characters")

    IF NOT containsWhatAndWhen(skill.description):
        warnings.append("Description should include WHAT and WHEN")

    # Content Validation
    IF NOT hasSection(skill, "Instructions"):
        errors.append("Missing Instructions section")

    IF NOT hasSection(skill, "Examples"):
        warnings.append("Consider adding Examples section")

    IF hasPlaceholderText(skill):
        errors.append("Contains placeholder text")

    # Tool Validation
    IF skill.allowed_tools:
        FOR tool IN skill.allowed_tools:
            IF tool NOT IN VALID_TOOLS:
                errors.append(f"Invalid tool: {tool}")

    RETURN {
        valid: length(errors) == 0,
        errors: errors,
        warnings: warnings
    }
```

---

## 4. Requirement Processing Pipeline

### 4.1 Pipeline Stages

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   INTAKE     │───►│   ANALYZE    │───►│   CLARIFY    │───►│   VALIDATE   │
│              │    │              │    │              │    │              │
│ Parse user   │    │ Detect gaps  │    │ Ask questions│    │ Check gates  │
│ request      │    │ Infer values │    │ Fill gaps    │    │ Verify ready │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
                                                                   │
                                                                   ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   DELIVER    │◄───│   REVIEW     │◄───│   ASSEMBLE   │◄───│   GENERATE   │
│              │    │              │    │              │    │              │
│ Save to path │    │ Final check  │    │ Build SKILL  │    │ Create from  │
│ Confirm done │    │ User confirm │    │ .md file     │    │ template     │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
```

### 4.2 Stage Implementations

```
STAGE: INTAKE
─────────────
INPUT: Raw user request (natural language)
OUTPUT: Parsed requirement object

PROCESS:
1. Extract explicit requirements from request
2. Identify implicit requirements from context
3. Note ambiguous or missing elements
4. Create initial RequirementSpec object


STAGE: ANALYZE
──────────────
INPUT: Parsed requirement object
OUTPUT: Gap analysis report

PROCESS:
1. Check each tier of requirements
2. Apply intelligent defaults where possible
3. Flag items that need clarification
4. Prioritize gaps by tier


STAGE: CLARIFY
──────────────
INPUT: Gap analysis report
OUTPUT: Complete requirement set

PROCESS:
1. Generate prioritized questions (max 4)
2. Present questions to user
3. Process user responses
4. Update requirement object
5. Repeat until no mandatory gaps


STAGE: VALIDATE
───────────────
INPUT: Complete requirement set
OUTPUT: Validation result

PROCESS:
1. Run through all validation gates
2. Check for conflicts or impossibilities
3. Verify technical feasibility
4. Confirm readiness for generation


STAGE: GENERATE
───────────────
INPUT: Validated requirements
OUTPUT: Generated skill content

PROCESS:
1. Select appropriate template
2. Populate YAML frontmatter
3. Generate each markdown section
4. Apply formatting standards


STAGE: ASSEMBLE
───────────────
INPUT: Generated content sections
OUTPUT: Complete SKILL.md file

PROCESS:
1. Combine frontmatter and content
2. Ensure proper structure
3. Format code blocks
4. Validate markdown syntax


STAGE: REVIEW
─────────────
INPUT: Assembled SKILL.md
OUTPUT: Reviewed skill (with fixes)

PROCESS:
1. Run post-generation validation
2. Fix any errors found
3. Present to user for review
4. Incorporate feedback if any


STAGE: DELIVER
──────────────
INPUT: Reviewed and approved skill
OUTPUT: Saved skill file

PROCESS:
1. Determine save location (personal/project)
2. Create directory if needed
3. Write SKILL.md file
4. Confirm successful creation
```

---

## 5. Question Templates Library

### 5.1 Purpose Questions

```yaml
PurposeQuestions:
  vague_purpose:
    question: "What specific problem should this skill solve?"
    context: "Understanding the core purpose helps create focused, effective skills."
    examples:
      - "Automate repetitive code review checks"
      - "Generate boilerplate code from templates"
      - "Validate configuration files against schemas"

  broad_scope:
    question: "Can we narrow this down to a specific use case?"
    context: "Focused skills are more reliable than general-purpose ones."
    follow_up: "What's the most critical functionality you need?"

  unclear_value:
    question: "What would success look like for this skill?"
    context: "Defining success criteria helps shape the skill's behavior."
    examples:
      - "Catches 90% of common code issues"
      - "Reduces boilerplate writing by 50%"
      - "Validates all config files without false positives"
```

### 5.2 Trigger Questions

```yaml
TriggerQuestions:
  no_triggers:
    question: "When should Claude automatically use this skill?"
    context: "Clear triggers help Claude know when to apply the skill."
    examples:
      - "When the user asks about code quality"
      - "When working with .yaml configuration files"
      - "After making changes to the API layer"

  ambiguous_triggers:
    question: "Can you be more specific about when this should activate?"
    context: "Specific triggers prevent false activations."
    options:
      - "Based on file types (.js, .py, etc.)"
      - "Based on user request keywords"
      - "Based on project context"
      - "Manual invocation only"
```

### 5.3 Workflow Questions

```yaml
WorkflowQuestions:
  no_workflow:
    question: "What steps should this skill follow to complete its task?"
    context: "A clear workflow ensures consistent, reliable results."
    format: "Please describe as numbered steps"
    example: |
      1. Read the target files
      2. Analyze for specific patterns
      3. Generate a report of findings
      4. Suggest improvements

  incomplete_workflow:
    question: "What should happen after step {N}?"
    context: "Completing the workflow prevents unexpected behavior."

  unclear_step:
    question: "Can you clarify what '{step}' involves?"
    context: "Detailed steps help create accurate instructions."
```

### 5.4 Technical Questions

```yaml
TechnicalQuestions:
  tools:
    question: "What capabilities does this skill need?"
    options:
      - label: "Read files"
        tools: [Read]
      - label: "Search code"
        tools: [Grep, Glob]
      - label: "Modify files"
        tools: [Write, Edit]
      - label: "Run commands"
        tools: [Bash]
      - label: "Fetch web content"
        tools: [WebFetch, WebSearch]
      - label: "Ask user questions"
        tools: [AskUserQuestion]

  scope:
    question: "Should this skill be personal or project-wide?"
    options:
      - label: "Personal"
        description: "Only available to you (~/.claude/skills/)"
      - label: "Project"
        description: "Shared with team via git (.claude/skills/)"

  file_types:
    question: "What file types should this skill work with?"
    context: "Knowing file types helps scope the skill appropriately."
    examples: [".js/.ts", ".py", ".yaml/.json", ".md", "All files"]
```

---

## 6. Error Handling

### 6.1 Common Errors and Resolutions

```yaml
Errors:
  conflicting_requirements:
    detection: "User requests mutually exclusive features"
    resolution: "Ask user to prioritize or split into multiple skills"
    question: "These requirements seem to conflict. Which is more important: {A} or {B}?"

  impossible_workflow:
    detection: "Workflow requires unavailable capabilities"
    resolution: "Explain limitation and suggest alternatives"
    response: "This workflow would require {capability}, which isn't available. Would {alternative} work instead?"

  scope_mismatch:
    detection: "Requested scope doesn't match use case"
    resolution: "Recommend appropriate scope with explanation"
    response: "Since this skill needs {reason}, I recommend making it {scope} instead."

  circular_dependency:
    detection: "Skill would depend on itself or create loops"
    resolution: "Restructure workflow to eliminate cycles"
    response: "This workflow has a circular dependency. Let's restructure step {N}."
```

### 6.2 Recovery Strategies

```
IF validation fails:
    1. Identify specific failure point
    2. Generate targeted clarification question
    3. Preserve all valid requirements
    4. Re-validate after user response

IF user provides contradictory info:
    1. Highlight the contradiction
    2. Present both options clearly
    3. Ask user to choose
    4. Update requirements with choice

IF generation produces invalid output:
    1. Log the error for debugging
    2. Identify root cause
    3. Request additional clarification if needed
    4. Regenerate with corrections
```

---

## 7. Quality Metrics

### 7.1 Skill Quality Scorecard

```
METRIC: Completeness (0-100)
──────────────────────────
+20: Has clear purpose
+20: Has specific triggers
+20: Has complete workflow
+15: Has examples
+15: Has best practices
+10: Has error handling

METRIC: Clarity (0-100)
───────────────────────
+25: Instructions are actionable
+25: Examples show input/output
+25: No ambiguous language
+25: Proper formatting

METRIC: Technical Validity (0-100)
──────────────────────────────────
+30: Valid YAML frontmatter
+30: Appropriate tool permissions
+20: Realistic workflow
+20: No placeholder text

OVERALL QUALITY = (Completeness + Clarity + Technical) / 3

THRESHOLDS:
- 90+: Excellent - Ready for production
- 70-89: Good - Minor improvements possible
- 50-69: Fair - Needs refinement
- <50: Poor - Requires significant rework
```

### 7.2 Pre-Delivery Checklist

```markdown
## Final Quality Check

### Mandatory (All must pass)
- [ ] Purpose clearly stated
- [ ] Triggers are specific and testable
- [ ] Workflow is complete and actionable
- [ ] YAML is valid (no syntax errors)
- [ ] Name follows conventions
- [ ] Description under 1024 chars

### Recommended (Should pass)
- [ ] At least one concrete example
- [ ] Best practices included
- [ ] Error scenarios addressed
- [ ] Tool permissions are minimal

### Optional (Nice to have)
- [ ] Multiple examples for different scenarios
- [ ] Related skills referenced
- [ ] Version/changelog noted
- [ ] Testing instructions included
```

---

## Appendix A: Valid Tool Reference

```yaml
ValidTools:
  - name: Read
    purpose: Read file contents
    use_when: "Need to examine files"

  - name: Write
    purpose: Create or overwrite files
    use_when: "Need to create new files"

  - name: Edit
    purpose: Modify existing files
    use_when: "Need to change existing content"

  - name: Bash
    purpose: Execute shell commands
    use_when: "Need to run commands or scripts"

  - name: Grep
    purpose: Search file contents
    use_when: "Need to find patterns in code"

  - name: Glob
    purpose: Find files by pattern
    use_when: "Need to locate files"

  - name: WebFetch
    purpose: Fetch URL content
    use_when: "Need external documentation"

  - name: WebSearch
    purpose: Search the web
    use_when: "Need current information"

  - name: AskUserQuestion
    purpose: Prompt user for input
    use_when: "Need user decisions"

  - name: Task
    purpose: Spawn sub-agents
    use_when: "Need parallel or specialized work"

  - name: LSP
    purpose: Code intelligence
    use_when: "Need symbol/reference lookup"
```

## Appendix B: Skill Name Conventions

```yaml
NamingConventions:
  pattern: "^[a-z][a-z0-9-]{0,62}[a-z0-9]$"

  good_examples:
    - "code-reviewer"
    - "test-generator"
    - "api-validator"
    - "commit-helper"
    - "doc-generator"

  bad_examples:
    - "Code-Reviewer"    # No uppercase
    - "code_reviewer"    # No underscores
    - "123-tool"         # Can't start with number
    - "-my-skill"        # Can't start with hyphen
    - "a"                # Too short for clarity
    - "this-is-a-very-long-skill-name-that-exceeds-the-maximum-allowed-length"

  prefixes:
    - "code-"     # Code analysis/generation
    - "test-"     # Testing related
    - "doc-"      # Documentation
    - "api-"      # API related
    - "git-"      # Git operations
    - "config-"   # Configuration
    - "deploy-"   # Deployment
    - "lint-"     # Linting/validation
```
