# Bloom's Taxonomy Reference Guide

A comprehensive reference for generating educational notes using Bloom's Taxonomy methodology.

---

## Overview

Bloom's Taxonomy is a hierarchical framework for categorizing educational goals and learning objectives. It was created by Benjamin Bloom in 1956 and revised in 2001 by Anderson and Krathwohl.

### The Six Cognitive Levels

```
        ┌─────────────┐
        │   CREATE    │  ← Highest Level
        ├─────────────┤
        │  EVALUATE   │
        ├─────────────┤
        │   ANALYZE   │
        ├─────────────┤
        │    APPLY    │
        ├─────────────┤
        │ UNDERSTAND  │
        ├─────────────┤
        │  REMEMBER   │  ← Foundation Level
        └─────────────┘
```

---

## Level 1: Remember

### Definition
Retrieve relevant knowledge from long-term memory.

### Key Action Verbs
| Verb | Usage Example |
|------|---------------|
| Define | Define the term "variable" |
| List | List the steps in the process |
| Recall | Recall the formula for area |
| Identify | Identify the main components |
| Name | Name the three branches |
| State | State the definition |
| Match | Match terms to definitions |
| Recognize | Recognize the pattern |

### Content Types to Include
- Definitions and terminology
- Facts and figures
- Formulas and rules
- Lists and sequences
- Labels and names
- Dates and events

### Question Stems
- What is...?
- Who was...?
- When did...?
- Where is...?
- How many...?
- Which one...?
- Can you name...?
- Can you list...?

### Example Content Block
```markdown
## Key Definitions

- **Algorithm**: A step-by-step procedure for solving a problem
- **Variable**: A named storage location in memory
- **Function**: A reusable block of code that performs a task

## Facts to Remember

1. Python was created by Guido van Rossum in 1991
2. Python uses indentation for code blocks
3. Python is an interpreted language
```

---

## Level 2: Understand

### Definition
Construct meaning from instructional messages through interpreting, exemplifying, classifying, summarizing, inferring, comparing, and explaining.

### Key Action Verbs
| Verb | Usage Example |
|------|---------------|
| Explain | Explain how loops work |
| Describe | Describe the process |
| Summarize | Summarize the main points |
| Paraphrase | Paraphrase in your own words |
| Classify | Classify these data types |
| Compare | Compare arrays and lists |
| Contrast | Contrast OOP and functional |
| Interpret | Interpret the error message |

### Content Types to Include
- Explanations in simple terms
- Analogies and metaphors
- Examples and illustrations
- Summaries and overviews
- Translations between formats
- Cause and effect descriptions

### Question Stems
- How would you explain...?
- What is the main idea of...?
- Can you describe...?
- What does this mean...?
- How are these similar/different...?
- Why does this happen...?
- What would happen if...?

### Example Content Block
```markdown
## Understanding Variables

Think of a variable like a **labeled box**. The label is the variable
name, and you can put different things inside the box (the value).

### Analogy
| Real World | Programming |
|------------|-------------|
| Box label | Variable name |
| Contents | Value |
| Changing contents | Reassignment |

### Simple Explanation
When you write `age = 25`, you're:
1. Creating a box labeled "age"
2. Putting the number 25 inside it
3. You can later change what's inside
```

---

## Level 3: Apply

### Definition
Carry out or use a procedure in a given situation.

### Key Action Verbs
| Verb | Usage Example |
|------|---------------|
| Use | Use the formula to calculate |
| Execute | Execute the program |
| Implement | Implement the algorithm |
| Solve | Solve the problem |
| Demonstrate | Demonstrate the technique |
| Apply | Apply the concept |
| Practice | Practice writing functions |
| Compute | Compute the result |

### Content Types to Include
- Step-by-step procedures
- Worked examples
- Practice problems
- How-to guides
- Exercises with solutions
- Real-world applications

### Question Stems
- How would you use...?
- Can you solve...?
- What would happen if you...?
- How would you apply...?
- Can you demonstrate...?
- What steps would you take...?

### Example Content Block
```markdown
## Applying Loops

### Step-by-Step: Creating a For Loop

1. Start with the `for` keyword
2. Choose a variable name for the iterator
3. Use `in` followed by an iterable
4. Add a colon `:`
5. Indent the loop body

### Worked Example

**Problem**: Print numbers 1 to 5

```python
for number in range(1, 6):
    print(number)
```

**Output**:
```
1
2
3
4
5
```

### Practice Exercise

Write a loop that prints each character in "Hello":

```python
# Your code here:
for char in "Hello":
    print(char)
```
```

---

## Level 4: Analyze

### Definition
Break material into constituent parts and determine how parts relate to one another and to an overall structure or purpose.

### Key Action Verbs
| Verb | Usage Example |
|------|---------------|
| Analyze | Analyze the code structure |
| Compare | Compare two approaches |
| Contrast | Contrast methods |
| Differentiate | Differentiate between types |
| Examine | Examine the components |
| Categorize | Categorize the errors |
| Investigate | Investigate the bug |
| Deconstruct | Deconstruct the algorithm |

### Content Types to Include
- Comparison tables
- Component breakdowns
- Relationship diagrams
- Pattern identification
- Cause-effect analysis
- Classification systems

### Question Stems
- What are the parts of...?
- How does X relate to Y...?
- What is the difference between...?
- What patterns do you see...?
- What caused...?
- How would you categorize...?

### Example Content Block
```markdown
## Analyzing Data Structures

### Comparison: Lists vs Tuples vs Sets

| Feature | List | Tuple | Set |
|---------|------|-------|-----|
| Mutable | Yes | No | Yes |
| Ordered | Yes | Yes | No |
| Duplicates | Allowed | Allowed | Not allowed |
| Syntax | `[]` | `()` | `{}` |
| Use case | General collection | Fixed data | Unique items |

### Component Breakdown

**Function Anatomy**:
```
def greet(name):      ← Definition line
    """Says hello"""  ← Docstring (optional)
    message = "Hi"    ← Function body
    return message    ← Return statement
```

### Relationship Diagram

```
Class
  ├── Attributes (data)
  │     ├── Instance attributes
  │     └── Class attributes
  └── Methods (behavior)
        ├── Instance methods
        ├── Class methods
        └── Static methods
```
```

---

## Level 5: Evaluate

### Definition
Make judgments based on criteria and standards.

### Key Action Verbs
| Verb | Usage Example |
|------|---------------|
| Evaluate | Evaluate the solution |
| Judge | Judge the effectiveness |
| Assess | Assess the performance |
| Critique | Critique the code |
| Justify | Justify your choice |
| Recommend | Recommend an approach |
| Prioritize | Prioritize the features |
| Defend | Defend your decision |

### Content Types to Include
- Pros and cons lists
- Best practices
- Common mistakes
- Performance considerations
- Decision criteria
- Quality assessments

### Question Stems
- Which approach is better...?
- What are the pros and cons...?
- How would you evaluate...?
- What criteria would you use...?
- Do you agree with...?
- What would you recommend...?

### Example Content Block
```markdown
## Evaluating Loop Choices

### When to Use Each Loop Type

| Situation | Best Choice | Why |
|-----------|-------------|-----|
| Known iterations | `for` loop | Clear and concise |
| Unknown iterations | `while` loop | Flexible exit condition |
| Need index | `enumerate()` | Pythonic approach |
| Multiple lists | `zip()` | Parallel iteration |

### Common Mistakes to Avoid

| Mistake | Problem | Solution |
|---------|---------|----------|
| Infinite loops | Program hangs | Always update condition |
| Off-by-one | Wrong count | Check range boundaries |
| Modifying during iteration | Unexpected behavior | Create a copy first |

### Best Practices

1. **DO**: Use descriptive iterator names
   ```python
   for student in students:  # Good
   ```

2. **DON'T**: Use single letters for complex loops
   ```python
   for s in students:  # Less clear
   ```
```

---

## Level 6: Create

### Definition
Put elements together to form a coherent or functional whole; reorganize elements into a new pattern or structure.

### Key Action Verbs
| Verb | Usage Example |
|------|---------------|
| Create | Create a new solution |
| Design | Design an algorithm |
| Build | Build an application |
| Develop | Develop a feature |
| Compose | Compose a function |
| Construct | Construct a class |
| Invent | Invent a new approach |
| Generate | Generate test cases |

### Content Types to Include
- Project ideas
- Creative challenges
- Open-ended problems
- Design exercises
- Synthesis activities
- Extension tasks

### Question Stems
- How would you design...?
- Can you create...?
- What would you build...?
- How could you improve...?
- Can you propose...?
- What if you combined...?

### Example Content Block
```markdown
## Create: Project Ideas

### Mini Project 1: Contact Manager

**Challenge**: Build a program that:
- Stores contacts (name, phone, email)
- Allows adding new contacts
- Can search by name
- Saves data to a file

**Skills Applied**: Lists, dictionaries, file I/O, functions

### Mini Project 2: Quiz Game

**Challenge**: Create an interactive quiz that:
- Asks multiple-choice questions
- Tracks the score
- Provides feedback
- Shows final results

**Extension Ideas**:
- Add difficulty levels
- Include a timer
- Save high scores

### Creative Challenge

**Combine Concepts**: Create a program that uses:
- At least one loop
- At least one function
- At least one data structure
- User input/output

**Your Idea**: _____________________
```

---

## Question Templates by Level

### Quick Reference Card

| Level | Question Start | Example |
|-------|---------------|---------|
| Remember | What is...? | What is a variable? |
| Understand | How would you explain...? | How would you explain recursion? |
| Apply | How would you use...? | How would you use a dictionary? |
| Analyze | What are the differences...? | What are the differences between lists and tuples? |
| Evaluate | Which approach is better...? | Which sorting algorithm is better for this case? |
| Create | Can you design...? | Can you design a solution for...? |

---

## Content Depth Guidelines

### Beginner Level (Default)

| Level | Depth | Content Focus |
|-------|-------|---------------|
| Remember | 20% | Core terms only |
| Understand | 25% | Simple analogies |
| Apply | 25% | Basic examples |
| Analyze | 15% | Simple comparisons |
| Evaluate | 10% | Key best practices |
| Create | 5% | Guided projects |

### Intermediate Level

| Level | Depth | Content Focus |
|-------|-------|---------------|
| Remember | 15% | Extended terminology |
| Understand | 20% | Deeper explanations |
| Apply | 25% | Complex examples |
| Analyze | 20% | Detailed analysis |
| Evaluate | 10% | Trade-off discussions |
| Create | 10% | Semi-guided projects |

### Advanced Level

| Level | Depth | Content Focus |
|-------|-------|---------------|
| Remember | 10% | Specialized terms |
| Understand | 15% | Nuanced concepts |
| Apply | 20% | Edge cases |
| Analyze | 20% | Deep comparisons |
| Evaluate | 15% | Critical assessment |
| Create | 20% | Open-ended challenges |

---

## File Naming Conventions

| Source Type | Output Filename |
|-------------|-----------------|
| Topic: "Python Lists" | `python-lists-notes.md` |
| File: `chapter1.pdf` | `chapter1-notes.md` |
| File: `intro_to_js.md` | `intro-to-js-notes.md` |

---

## Quality Checklist

Before finalizing notes, verify:

- [ ] All six Bloom's levels are represented
- [ ] Content progresses from simple to complex
- [ ] Examples are beginner-friendly
- [ ] Action verbs match each level
- [ ] Practice exercises are included
- [ ] Visual aids (tables, diagrams) enhance clarity
- [ ] File saved in correct location
- [ ] Markdown formatting is correct

---

*Reference Version: 1.0*
*Last Updated: December 2024*
