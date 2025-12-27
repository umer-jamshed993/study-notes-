# Notes Generator Skill

A Claude Code skill that generates structured educational notes following Bloom's Taxonomy methodology.

---

## Overview

The Notes Generator transforms any topic or reference file into comprehensive, beginner-friendly study notes organized through six cognitive learning levels.

### Key Features

- **Topic-based generation**: Create notes from any subject title
- **File-based generation**: Extract and organize content from reference files
- **Bloom's Taxonomy structure**: Progressive learning from basic recall to creative application
- **Beginner-friendly**: Clear language, analogies, and practical examples
- **Markdown output**: Well-formatted, portable notes

---

## Quick Start

### Generate notes from a topic

```
/notes-generator Introduction to Machine Learning
```

### Generate notes from a file

```
/notes-generator ./documents/chapter5-networking.pdf
```

### Generate notes with context

```
/notes-generator React Hooks for beginners
```

---

## Output Structure

Generated notes follow this structure:

```
topic-name-notes.md
├── 1. Remember (Key Facts)
│   ├── Definitions
│   ├── Key Points
│   └── Quick Reference
├── 2. Understand (Concepts Explained)
│   ├── Main Ideas
│   ├── Analogies
│   └── Visual Overview
├── 3. Apply (Practical Usage)
│   ├── Step-by-Step Guide
│   ├── Examples
│   └── Practice Exercises
├── 4. Analyze (Deeper Understanding)
│   ├── Component Breakdown
│   ├── Comparisons
│   └── Relationships
├── 5. Evaluate (Critical Thinking)
│   ├── Advantages/Limitations
│   ├── Best Practices
│   └── Common Mistakes
└── 6. Create (Apply Your Knowledge)
    ├── Mini Projects
    ├── Challenges
    └── Further Exploration
```

---

## File Structure

```
notes-generator/
├── SKILL.md                      # Main skill definition
├── readme.md                     # This file
├── bloom-taxonomy-reference.md   # Detailed taxonomy guide
├── examples.md                   # Sample generated notes
├── pedagogical-framework.md      # Educational theory background
└── implementation-summary.md     # Technical implementation details
```

---

## Supported Input Types

### Topics (Text-based)

Any subject or concept:
- Programming languages: "Python Basics", "JavaScript ES6"
- Concepts: "Object-Oriented Programming", "REST APIs"
- Tools: "Git Version Control", "Docker Containers"
- Domains: "Database Design", "Network Security"

### Reference Files

| File Type | Extension | Support |
|-----------|-----------|---------|
| Markdown | `.md` | Full |
| Text | `.txt` | Full |
| PDF | `.pdf` | Full |
| Code | `.py`, `.js`, etc. | Full |
| Word | `.docx` | Partial |

---

## Configuration

### Output Location

Notes are saved in the same directory as the reference file, or in the current working directory for topic-based generation.

### Naming Convention

| Input | Output Filename |
|-------|-----------------|
| Topic: "Python Lists" | `python-lists-notes.md` |
| File: `chapter1.pdf` | `chapter1-notes.md` |

---

## Best Practices

### For Best Results

1. **Be specific with topics**: "Python List Comprehensions" > "Python"
2. **Provide context**: Mention skill level or focus area
3. **Use quality sources**: Better input = better notes

### Tips

- Review generated notes and customize for your needs
- Use the practice exercises actively
- Progress through levels sequentially for new topics
- Combine notes from related topics for comprehensive study

---

## Examples

See [examples.md](examples.md) for complete sample outputs.

---

## Reference Documents

| Document | Purpose |
|----------|---------|
| [bloom-taxonomy-reference.md](bloom-taxonomy-reference.md) | Detailed Bloom's Taxonomy guide |
| [pedagogical-framework.md](pedagogical-framework.md) | Educational theory and methodology |
| [implementation-summary.md](implementation-summary.md) | Technical implementation details |
| [examples.md](examples.md) | Sample generated notes |

---

## Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| Empty output | Ensure topic is specific enough |
| Missing sections | Check if source material covers all aspects |
| File not found | Verify file path is correct |

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | Dec 2024 | Initial release |

---

## License

This skill is part of your personal Claude Code skills collection.

---

*Created for effective learning through structured note-taking.*
