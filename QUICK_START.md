# Quick Start Guide

Get up and running with Universal Cursor Rules in under 5 minutes!

## 🚀 Step 1: Copy Rules to Your Project

From the root of this repository, set `PROJECT_DIR` to the absolute path of your existing project and copy the rules you need. Replace the example path before running the commands:

```bash
PROJECT_DIR=/absolute/path/to/your/project
mkdir -p "$PROJECT_DIR/.cursor/rules"

# Copy specific rules (choose what you need)
cp rules/universal-coding-standards.mdc "$PROJECT_DIR/.cursor/rules/"
cp rules/python-standards.mdc "$PROJECT_DIR/.cursor/rules/"
cp rules/testing-strategies.mdc "$PROJECT_DIR/.cursor/rules/"
cp rules/error-handling.mdc "$PROJECT_DIR/.cursor/rules/"
```

## 🎯 Step 2: Choose Your Rules

### Essential Rules (Start Here)
- **`universal-coding-standards.mdc`** - Core coding principles
- **`testing-strategies.mdc`** - Testing best practices
- **`error-handling.mdc`** - Error handling patterns
- **`testing-advanced-patterns.mdc`** - Advanced testing and debugging techniques

### Language-Specific Rules
- **`python-standards.mdc`** - Python development
- **`python-advanced-patterns.mdc`** - Advanced Python development patterns

### Project-Specific Reference
- **`flaker-backend-patterns.mdc`** - Patterns from the Flaker backend. Review and adapt these for similar projects before use.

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
3. Attach a rule to the conversation, or enable it as described below.

The supplied rules use `alwaysApply: false`, so copying them alone does not make them active in every conversation.

## 📝 Example Usage

**You**: "Help me create a new API endpoint"

**AI**: *Can use the attached or enabled rules for:*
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
# Run from the project root to create your own rule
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
