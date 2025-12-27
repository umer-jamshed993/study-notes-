# Notes Generator - Examples

Complete examples of generated notes using Bloom's Taxonomy methodology.

---

## Example 1: Python Functions

**Input**: `/notes-generator Python Functions`

**Output**: `python-functions-notes.md`

---

# Python Functions - Study Notes

> Generated using Bloom's Taxonomy methodology for progressive learning

---

## 1. Remember (Key Facts)

### Definitions

- **Function**: A reusable block of code that performs a specific task
- **Parameter**: A variable listed in the function definition
- **Argument**: The actual value passed to the function when called
- **Return Value**: The result that a function sends back after execution
- **Docstring**: A string that documents what the function does

### Key Points to Memorize

- Functions are defined using the `def` keyword
- Function names should be lowercase with underscores
- Parameters go inside parentheses `()`
- The function body must be indented
- Use `return` to send back a value

### Quick Reference

| Component | Syntax | Example |
|-----------|--------|---------|
| Definition | `def name():` | `def greet():` |
| Parameter | `def name(param):` | `def greet(name):` |
| Default value | `param=value` | `def greet(name="World"):` |
| Return | `return value` | `return "Hello"` |
| Call | `name()` | `greet()` |

---

## 2. Understand (Concepts Explained)

### Main Ideas

A function is like a **recipe**. You define it once with instructions, and then you can use it whenever you need to perform that task. Just like a recipe can have ingredients (parameters), a function can accept inputs.

### Analogies

| Real World | Python Function |
|------------|-----------------|
| Recipe name | Function name |
| Ingredients | Parameters |
| Actual ingredients used | Arguments |
| Finished dish | Return value |
| Recipe instructions | Function body |

### Visual Overview

```
┌─────────────────────────────────────┐
│  def calculate_area(width, height): │ ← Definition
│      """Calculate rectangle area""" │ ← Docstring
│      area = width * height          │ ← Body
│      return area                    │ ← Return
└─────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────┐
│  result = calculate_area(5, 3)      │ ← Call
│  # result = 15                      │ ← Output
└─────────────────────────────────────┘
```

### Why Use Functions?

1. **Reusability**: Write once, use many times
2. **Organization**: Break complex problems into smaller pieces
3. **Readability**: Give meaningful names to code blocks
4. **Maintenance**: Fix bugs in one place

---

## 3. Apply (Practical Usage)

### Step-by-Step: Creating a Function

1. Start with `def` keyword
2. Add the function name (lowercase, descriptive)
3. Add parentheses with parameters (if needed)
4. Add a colon `:`
5. Indent and write the function body
6. Add `return` statement (if needed)

### Examples

**Example 1: Simple Function**
```python
def say_hello():
    print("Hello, World!")

# Call the function
say_hello()  # Output: Hello, World!
```

**Example 2: Function with Parameter**
```python
def greet(name):
    print(f"Hello, {name}!")

# Call with argument
greet("Alice")  # Output: Hello, Alice!
```

**Example 3: Function with Return Value**
```python
def add(a, b):
    return a + b

# Use the return value
result = add(3, 5)
print(result)  # Output: 8
```

**Example 4: Default Parameters**
```python
def greet(name="World"):
    return f"Hello, {name}!"

print(greet())         # Output: Hello, World!
print(greet("Bob"))    # Output: Hello, Bob!
```

### Practice Exercises

- [ ] Write a function `square(n)` that returns n squared
- [ ] Write a function `is_even(n)` that returns True if n is even
- [ ] Write a function `greet_user(name, greeting="Hi")` with a default greeting

---

## 4. Analyze (Deeper Understanding)

### Breaking It Down

**Function Components**:

```python
def function_name(param1, param2="default"):
│    │              │       │
│    │              │       └── Default parameter
│    │              └── Required parameter
│    └── Function name (identifier)
└── Keyword to define function
```

### Comparisons

| Feature | Function | Method |
|---------|----------|--------|
| Definition | `def name():` | `def name(self):` |
| Belongs to | Module/global | Class |
| Called via | `name()` | `object.name()` |
| Access | Direct | Through instance |

### Parameter Types

| Type | Syntax | Example |
|------|--------|---------|
| Positional | `def f(a, b):` | `f(1, 2)` |
| Keyword | `def f(a, b):` | `f(a=1, b=2)` |
| Default | `def f(a=1):` | `f()` or `f(5)` |
| *args | `def f(*args):` | `f(1, 2, 3)` |
| **kwargs | `def f(**kwargs):` | `f(x=1, y=2)` |

### Relationships

```
Module
  └── Functions
        ├── Built-in (print, len, etc.)
        ├── User-defined
        └── Lambda (anonymous)
              └── Single expression only
```

---

## 5. Evaluate (Critical Thinking)

### Advantages

- Code reusability reduces duplication
- Improves code organization and structure
- Makes testing easier (test individual functions)
- Enables collaboration (divide work by functions)

### Limitations

- Overhead for very simple operations
- Can make debugging harder if poorly designed
- Global state can cause unexpected behavior

### Best Practices

| Do | Don't |
|----|-------|
| Use descriptive names | Use single letters (except loops) |
| Keep functions small (one task) | Create "god functions" that do everything |
| Document with docstrings | Leave functions unexplained |
| Return values explicitly | Rely on side effects |
| Use type hints | Guess parameter types |

### Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Forgetting `return` | Function returns `None` | Add `return` statement |
| Mutable default args | Shared state between calls | Use `None` as default |
| Too many parameters | Hard to use and maintain | Use objects or dicts |
| No docstring | Unknown purpose | Add documentation |

**Mutable Default Argument Trap**:
```python
# BAD
def add_item(item, items=[]):
    items.append(item)
    return items

# GOOD
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

---

## 6. Create (Apply Your Knowledge)

### Mini Projects

**Project 1: Calculator Functions**

Create a module with these functions:
- `add(a, b)` - Addition
- `subtract(a, b)` - Subtraction
- `multiply(a, b)` - Multiplication
- `divide(a, b)` - Division (handle zero!)

**Project 2: String Utilities**

Build a string helper module:
- `reverse_string(s)` - Reverse a string
- `count_vowels(s)` - Count vowels
- `is_palindrome(s)` - Check if palindrome

### Challenge Yourself

1. **Temperature Converter**: Create functions to convert between Celsius, Fahrenheit, and Kelvin

2. **Password Validator**: Write a function that checks if a password meets requirements (length, uppercase, numbers, etc.)

3. **Recursive Function**: Implement `factorial(n)` using recursion

### Further Exploration

- Learn about decorators (`@decorator`)
- Explore lambda functions
- Study closures and nested functions
- Understand `*args` and `**kwargs`

---

## Quick Review Checklist

- [ ] I can define a function with `def`
- [ ] I understand parameters vs arguments
- [ ] I can use default parameter values
- [ ] I know when to use `return`
- [ ] I can identify common function mistakes
- [ ] I can create my own utility functions

---

*Notes generated on: December 2024*

---

## Example 2: Git Version Control

**Input**: `/notes-generator Git Basics`

**Output**: `git-basics-notes.md`

---

# Git Basics - Study Notes

> Generated using Bloom's Taxonomy methodology for progressive learning

---

## 1. Remember (Key Facts)

### Definitions

- **Git**: A distributed version control system
- **Repository (Repo)**: A folder tracked by Git
- **Commit**: A snapshot of your project at a point in time
- **Branch**: An independent line of development
- **Remote**: A version of your repository hosted elsewhere
- **Clone**: Copy a repository to your local machine
- **Push**: Send commits to a remote repository
- **Pull**: Get commits from a remote repository

### Essential Commands

| Command | Purpose |
|---------|---------|
| `git init` | Initialize a new repository |
| `git clone` | Copy a repository |
| `git add` | Stage changes |
| `git commit` | Save changes |
| `git push` | Upload to remote |
| `git pull` | Download from remote |
| `git status` | Check current state |
| `git log` | View commit history |

---

## 2. Understand (Concepts Explained)

### Main Ideas

Git is like a **time machine** for your code. Every time you commit, you create a save point you can return to. Branches are like parallel universes where you can experiment without affecting the main timeline.

### The Three States

```
Working Directory    Staging Area    Repository
      │                   │               │
      │    git add        │  git commit   │
      ├──────────────────►├──────────────►│
      │                   │               │
      │◄──────────────────┴───────────────┤
      │         git checkout              │
```

### Analogy

| Git Concept | Real World Equivalent |
|-------------|----------------------|
| Repository | Filing cabinet |
| Commit | Photograph of documents |
| Branch | Alternative folder |
| Merge | Combining folders |
| Clone | Photocopy entire cabinet |

---

## 3. Apply (Practical Usage)

### Starting a New Project

```bash
# Create and enter project folder
mkdir my-project
cd my-project

# Initialize Git
git init

# Create a file
echo "# My Project" > README.md

# Stage and commit
git add README.md
git commit -m "Initial commit"
```

### Daily Workflow

```bash
# Check what's changed
git status

# Stage changes
git add .

# Commit with message
git commit -m "Add new feature"

# Push to remote
git push origin main
```

### Practice Exercises

- [ ] Initialize a new Git repository
- [ ] Make three commits with different messages
- [ ] Create a new branch and switch to it
- [ ] View your commit history with `git log`

---

## 4. Analyze (Deeper Understanding)

### Git vs Other VCS

| Feature | Git | SVN | Mercurial |
|---------|-----|-----|-----------|
| Type | Distributed | Centralized | Distributed |
| Speed | Fast | Slower | Fast |
| Branching | Lightweight | Heavy | Lightweight |
| Offline | Full support | Limited | Full support |

### Commit Anatomy

```
commit 1a2b3c4d5e6f... (HEAD -> main)
│      └── Unique identifier (SHA)
│
Author: Name <email>
│       └── Who made the change
│
Date:   Mon Dec 1 10:00:00 2024
│       └── When it was made
│
    Commit message here
    └── What was changed (and why)
```

---

## 5. Evaluate (Critical Thinking)

### Best Practices

| Do | Don't |
|----|-------|
| Commit often | Make huge commits |
| Write clear messages | Use "fix" or "update" only |
| Use branches | Work directly on main |
| Pull before push | Force push to shared branches |

### Common Mistakes

| Mistake | Solution |
|---------|----------|
| Committing sensitive data | Use `.gitignore` |
| Forgetting to pull | Always `pull` before `push` |
| Vague commit messages | Follow commit conventions |

---

## 6. Create (Apply Your Knowledge)

### Mini Project

Create a personal project with:
1. At least 5 meaningful commits
2. A feature branch merged to main
3. A proper README.md
4. A .gitignore file

### Challenge

Set up a GitHub repository and:
- Push your local project
- Create an issue
- Make a branch to fix the issue
- Create a pull request

---

## Quick Review Checklist

- [ ] I can initialize a Git repository
- [ ] I understand the staging area concept
- [ ] I can commit changes with good messages
- [ ] I can create and switch branches
- [ ] I can push and pull from remotes
- [ ] I can resolve basic merge conflicts

---

*Notes generated on: December 2024*

---

## Example 3: From Reference File

**Input**: `/notes-generator ./docs/api-authentication.md`

**Output**: `api-authentication-notes.md`

This example shows how the skill extracts content from an existing file and restructures it according to Bloom's Taxonomy, ensuring all six cognitive levels are covered even if the source material only addresses some of them.

---

## Tips for Using Examples

1. **Customize**: These are templates - modify for your needs
2. **Expand**: Add more content to sections that matter most
3. **Practice**: Actually do the exercises listed
4. **Connect**: Link related notes together
5. **Review**: Use the checklists for spaced repetition

---

*Examples Version: 1.0*
