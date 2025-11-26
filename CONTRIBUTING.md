# Contributing to n8n Automation Workflows

Thank you for your interest in contributing to this project! This document provides guidelines and instructions for contributing.

## 🤝 How to Contribute

### Reporting Bugs

If you find a bug, please create an issue with:
- Clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- n8n version and environment details
- Screenshots or error logs if applicable

### Suggesting Enhancements

Enhancement suggestions are welcome! Please include:
- Clear description of the proposed feature
- Use case and benefits
- Any implementation ideas

### Submitting Workflows

We welcome new workflow contributions! Follow these steps:

1. **Fork the Repository**
   ```bash
   git clone https://github.com/yourusername/n8n-automation-workflows.git
   cd n8n-automation-workflows
   ```

2. **Create a Feature Branch**
   ```bash
   git checkout -b workflow/your-workflow-name
   ```

3. **Add Your Workflow**
   - Export your workflow from n8n as JSON
   - Place it in the appropriate `workflows/` subdirectory
   - Follow the naming convention: `category-workflow-name-v1.json`

4. **Document Your Workflow**
   - Create a markdown file in `docs/workflow-guides/`
   - Include:
     - Purpose and use case
     - Prerequisites
     - Setup instructions
     - Configuration details
     - Example usage
     - Troubleshooting tips

5. **Update the Main README**
   - Add your workflow to the workflows list
   - Include a brief description

6. **Test Your Workflow**
   - Ensure it works in a clean n8n instance
   - Test with sample data
   - Verify all credentials are removed

7. **Commit Your Changes**
   ```bash
   git add .
   git commit -m "Add: [Workflow Name] - Brief description"
   ```

8. **Push to Your Fork**
   ```bash
   git push origin workflow/your-workflow-name
   ```

9. **Create a Pull Request**
   - Provide a clear description
   - Reference any related issues
   - Include screenshots or demo if applicable

## 📝 Workflow Guidelines

### Quality Standards

- **Remove Credentials**: Never include API keys, tokens, or passwords
- **Use Variables**: Replace hardcoded values with workflow variables
- **Add Comments**: Include node notes explaining complex logic
- **Error Handling**: Implement proper error handling and retry logic
- **Testing**: Test thoroughly before submitting

### Naming Conventions

**Workflow Files**:
- Use kebab-case: `webhook-ai-processor-v1.json`
- Include version number
- Use descriptive names

**Node Names**:
- Clear and descriptive
- Follow n8n best practices
- Use consistent naming within the workflow

**Variables**:
- Use UPPER_SNAKE_CASE for environment variables
- Use camelCase for workflow variables

### Documentation Requirements

Each workflow must include:

1. **Purpose**: What problem does it solve?
2. **Prerequisites**: Required services, credentials, or setup
3. **Setup Guide**: Step-by-step installation instructions
4. **Configuration**: All configurable parameters
5. **Usage Examples**: Sample inputs and outputs
6. **Troubleshooting**: Common issues and solutions

### Code Review Process

All submissions go through review:

1. **Automated Checks**: JSON validation, file structure
2. **Manual Review**: Code quality, documentation, security
3. **Testing**: Functionality verification
4. **Feedback**: Reviewers may request changes
5. **Approval**: Once approved, your PR will be merged

## 🔒 Security Guidelines

- **Never commit credentials** - Use n8n's credential system
- **Sanitize data** - Remove sensitive information from examples
- **Validate inputs** - Implement input validation in workflows
- **Use HTTPS** - Always use secure connections
- **Follow least privilege** - Request minimal necessary permissions

## 🎨 Style Guide

### JSON Formatting

- Use 2-space indentation
- Keep workflow JSON readable
- Remove unnecessary whitespace

### Markdown Documentation

- Use clear headings and structure
- Include code blocks with syntax highlighting
- Add screenshots for complex setups
- Keep line length reasonable (80-100 characters)

## 🧪 Testing

Before submitting:

1. **Import Test**: Import workflow into fresh n8n instance
2. **Execution Test**: Run with sample data
3. **Error Test**: Verify error handling works
4. **Documentation Test**: Follow your own setup guide

## 📋 Pull Request Checklist

Before submitting your PR, ensure:

- [ ] Workflow JSON is properly formatted
- [ ] All credentials are removed
- [ ] Documentation is complete and clear
- [ ] README.md is updated
- [ ] Workflow is tested and working
- [ ] No sensitive data is included
- [ ] Commit messages are clear and descriptive
- [ ] Branch is up to date with main

## 💬 Communication

- **Issues**: For bugs and feature requests
- **Pull Requests**: For code contributions
- **Discussions**: For questions and ideas

## 🏆 Recognition

Contributors will be acknowledged in:
- README.md contributors section
- Release notes
- Project documentation

## 📜 Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Focus on the code, not the person
- Help others learn and grow

## ❓ Questions?

If you have questions:
- Check existing issues and documentation
- Open a new issue with the "question" label
- Reach out to maintainers

## 📚 Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Community Forum](https://community.n8n.io/)
- [Workflow Best Practices](https://docs.n8n.io/workflows/best-practices/)

---

Thank you for contributing to making automation accessible to everyone! 🚀
