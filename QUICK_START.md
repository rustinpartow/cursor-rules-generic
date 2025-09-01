# Quick Start Guide

Get up and running with Universal Cursor Rules in under 5 minutes!

## 🚀 Step 1: Copy Rules to Your Project

Create the `.cursor/rules` directory in your project and copy the rules you need:

```bash
# Create the directory
mkdir -p .cursor/rules

# Copy specific rules (choose what you need)
cp rules/universal-coding-standards.mdc .cursor/rules/
cp rules/python-standards.mdc .cursor/rules/
cp rules/testing-strategies.mdc .cursor/rules/
cp rules/error-handling.mdc .cursor/rules/
```

## 🎯 Step 2: Choose Your Rules

### Essential Rules (Start Here)
- **`universal-coding-standards.mdc`** - Core coding principles
- **`project-structure.mdc`** - Project organization patterns
- **`testing-strategies.mdc`** - Testing best practices

### Language-Specific Rules
- **`python-standards.mdc`** - Python development
- **`javascript-standards.mdc`** - JavaScript/TypeScript
- **`web-development.mdc`** - Frontend and web apps

### Specialized Rules
- **`error-handling.mdc`** - Error handling patterns
- **`performance-considerations.mdc`** - Performance optimization
- **`ai-collaboration.mdc`** - Working with AI assistants

## ⚙️ Step 3: Customize for Your Project

Edit the rule files to match your project:

```markdown
# Example customization in python-standards.mdc
class Settings(BaseSettings):
    app_name: str = "My Awesome Project"  # ← Change this
    debug: bool = False
    database_url: str
```

## 🧪 Step 4: Test with Cursor

1. Open your project in Cursor
2. Start a conversation with the AI
3. The AI will now follow your custom rules!

## 📝 Example Usage

**You**: "Help me create a new API endpoint"

**AI**: *Now follows your rules for:*
- Project structure conventions
- Coding standards
- Error handling patterns
- Testing requirements
- Documentation standards

## 🔧 Advanced Configuration

### Always Apply Rules
Set `alwaysApply: true` for rules you want active in every conversation:

```markdown
---
alwaysApply: true
---
# This rule will always be active
```

### Project-Specific Rules
Create custom rules for your project:

```bash
# Create your own rule
touch .cursor/rules/my-project-rules.mdc
```

## 🚨 Troubleshooting

### Rules Not Working?
- Check that files end with `.mdc`
- Verify the `.cursor/rules` directory path
- Restart Cursor after adding rules
- Check file permissions

### Need Help?
- [Full Documentation](README.md)
- [Contributing Guide](CONTRIBUTING.md)
- Open an issue on GitHub

## 🎉 You're Ready!

Your AI assistant now has context about your project's standards and will provide more consistent, helpful responses.

**Pro Tip**: Start with 2-3 essential rules and add more as needed. Quality over quantity!
