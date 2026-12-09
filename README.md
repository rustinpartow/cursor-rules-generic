# Universal Cursor Rules for AI-Assisted Development

A collection of generic, reusable Cursor rules that can be applied to any software project to improve AI-assisted development quality and consistency.

## What are Cursor Rules?

Cursor rules are configuration files that guide AI assistants (like Claude) in understanding your project structure, coding standards, and development practices. They help ensure consistent, high-quality code generation across different projects.

## Quick Start

1. **Copy the rules you need** from the `rules/` directory to your project's `.cursor/rules/` folder
2. **Customize** the rules for your specific project needs
3. **Enjoy** more consistent and context-aware AI assistance

## Available Rule Sets

### Core Rules
- **`universal-coding-standards.mdc`** - Fundamental coding principles and best practices
- **`testing-strategies.mdc`** - Testing best practices and frameworks
- **`error-handling.mdc`** - Error handling and logging standards
- **`testing-advanced-patterns.mdc`** - Advanced testing and debugging techniques

### Language-Specific Rules
- **`python-standards.mdc`** - Python-specific coding standards
- **`python-advanced-patterns.mdc`** - Advanced Python development patterns

### Project-Specific Reference
- **`flaker-backend-patterns.mdc`** - Patterns from the Flaker backend. Review and adapt these for similar projects before use.

## Usage Examples

### Basic Setup
From the root of this repository, set `PROJECT_DIR` to the absolute path of your existing project, then run:

```bash
PROJECT_DIR=/absolute/path/to/your/project
mkdir -p "$PROJECT_DIR/.cursor/rules"

# Copy the rules you need
cp rules/universal-coding-standards.mdc "$PROJECT_DIR/.cursor/rules/"
cp rules/python-standards.mdc "$PROJECT_DIR/.cursor/rules/"
```

Replace the example path before running the commands. See [Quick Start](QUICK_START.md) for choosing and enabling rules.

### Customization
Review each copied file and adjust its examples, versions, and conventions to match your project.

## Rule Structure

Each rule file follows this format:
```markdown
---
alwaysApply: false  # Whether to always apply these rules
---

# Rule Title
Brief description of what this rule covers

## Section 1
Specific guidelines and examples

## Section 2
More guidelines...
```

## Contributing

We welcome contributions! Please:
1. Fork this repository
2. Create a feature branch
3. Add your rule improvements
4. Submit a pull request

## License

MIT License - feel free to use and modify these rules for your projects.

## Support

If you find these rules helpful, please star the repository and share with your team!
