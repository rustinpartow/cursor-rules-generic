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
- **`project-structure.mdc`** - Common project organization patterns
- **`testing-strategies.mdc`** - Testing best practices and frameworks
- **`error-handling.mdc`** - Error handling and logging standards
- **`performance-considerations.mdc`** - Performance and scalability guidelines

### Language-Specific Rules
- **`python-standards.mdc`** - Python-specific coding standards
- **`javascript-standards.mdc`** - JavaScript/TypeScript standards
- **`web-development.mdc`** - Frontend and web development patterns

### Development Workflow Rules
- **`ai-collaboration.mdc`** - Guidelines for effective AI-human collaboration
- **`documentation.mdc`** - Documentation standards and practices

## Usage Examples

### Basic Setup
```bash
# Create .cursor/rules directory in your project
mkdir -p .cursor/rules

# Copy the rules you need
cp rules/universal-coding-standards.mdc .cursor/rules/
cp rules/python-standards.mdc .cursor/rules/
```

### Customization
Each rule file includes placeholders and examples that you can customize:
- Replace `{{PROJECT_NAME}}` with your actual project name
- Adjust language versions and frameworks
- Modify project structure to match your architecture
- Add project-specific conventions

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
