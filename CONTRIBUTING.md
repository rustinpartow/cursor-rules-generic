# Contributing to Universal Cursor Rules

Thank you for your interest in contributing to the Universal Cursor Rules repository! This project aims to provide high-quality, reusable Cursor rules that can help developers and AI assistants work more effectively together.

## How to Contribute

### 1. Fork and Clone
1. Fork this repository on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/cursor-rules-generic.git
   cd cursor-rules-generic
   ```

### 2. Create a Feature Branch
```bash
git checkout -b feature/your-feature-name
```

### 3. Make Your Changes
- Add new rule files in the `rules/` directory
- Update existing rules with improvements
- Enhance documentation
- Fix typos or errors

### 4. Test Your Changes
- Ensure your rules follow the established format
- Test that they work with Cursor
- Verify markdown formatting is correct

### 5. Commit and Push
```bash
git add .
git commit -m "feat: add new rule for [description]"
git push origin feature/your-feature-name
```

### 6. Submit a Pull Request
1. Go to your fork on GitHub
2. Click "New Pull Request"
3. Select the main branch as the base
4. Add a descriptive title and description
5. Submit the PR

## Rule File Guidelines

### File Structure
Each rule file should follow this format:
```markdown
---
alwaysApply: false
---
# Rule Title

Brief description of what this rule covers.

## Section 1
Specific guidelines and examples

## Section 2
More guidelines...
```

### Content Guidelines
- **Be Generic**: Rules should apply to any project, not just specific technologies
- **Provide Examples**: Include practical code examples when relevant
- **Use Clear Language**: Write in simple, understandable terms
- **Stay Focused**: Each rule file should cover one main topic area
- **Include Best Practices**: Share proven techniques and patterns

### Naming Conventions
- Use descriptive, lowercase names with hyphens
- End with `.mdc` extension
- Examples: `python-standards.mdc`, `testing-strategies.mdc`

## What We're Looking For

### New Rule Categories
- Language-specific standards (Go, Rust, Java, etc.)
- Framework-specific guidelines (Django, Express, etc.)
- DevOps and deployment practices
- Security best practices
- Code review guidelines

### Improvements to Existing Rules
- Better examples and explanations
- Additional best practices
- Updated tool recommendations
- More comprehensive coverage

### Documentation
- Better README sections
- Usage examples
- Integration guides
- Troubleshooting tips

## Code of Conduct

- Be respectful and inclusive
- Focus on constructive feedback
- Help others learn and improve
- Follow the project's coding standards

## Getting Help

If you have questions or need help:
- Open an issue for bugs or feature requests
- Start a discussion for general questions
- Ask in the PR comments for specific feedback

## Recognition

Contributors will be:
- Listed in the README
- Acknowledged in release notes
- Given credit for their work

Thank you for helping make AI-assisted development better for everyone!
