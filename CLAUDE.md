# CLAUDE.md - AI Assistant Guidelines for Claude-Code

This document provides comprehensive guidelines for AI assistants working with this repository.

## Project Overview

**Repository**: Claude-Code
**Purpose**: [To be defined as the project develops]
**Status**: New/Initial Setup

---

## Repository Structure

```
Claude-Code/
├── CLAUDE.md          # AI assistant guidelines (this file)
├── README.md          # Project documentation (to be created)
├── src/               # Source code (to be created)
├── tests/             # Test files (to be created)
├── docs/              # Documentation (to be created)
└── .github/           # GitHub workflows and templates (to be created)
```

> **Note**: This is a new repository. The structure above represents the recommended layout and will be populated as the project develops.

---

## Development Workflow

### Branch Naming Conventions

- `main` or `master` - Production-ready code
- `develop` - Integration branch for features
- `feature/<name>` - New features
- `fix/<name>` - Bug fixes
- `claude/<session-id>` - AI assistant working branches

### Commit Message Format

Use conventional commit messages:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples**:
```
feat(auth): add user authentication module
fix(api): resolve null pointer exception in user service
docs: update README with installation instructions
```

### Pull Request Guidelines

1. Create descriptive PR titles
2. Include a summary of changes
3. Reference related issues
4. Ensure all tests pass before merging
5. Request code review from maintainers

---

## Code Conventions

### General Principles

1. **Readability**: Write clear, self-documenting code
2. **Simplicity**: Prefer simple solutions over complex ones
3. **DRY**: Don't Repeat Yourself - avoid code duplication
4. **SOLID**: Follow SOLID principles where applicable
5. **Testing**: Write tests for new functionality

### File Organization

- Keep files focused on a single responsibility
- Use meaningful file and directory names
- Group related files together
- Separate concerns (business logic, UI, data access)

### Documentation

- Document public APIs and interfaces
- Include inline comments only for complex logic
- Keep documentation up-to-date with code changes
- Use JSDoc/docstrings for function documentation

---

## AI Assistant Guidelines

### Working with This Repository

When working as an AI assistant on this project:

1. **Read Before Modifying**: Always read files before making changes
2. **Understand Context**: Explore related files to understand the codebase
3. **Minimal Changes**: Make focused, targeted changes
4. **Test Changes**: Run tests after making modifications
5. **Document Changes**: Update documentation when needed

### Code Modifications

- **DO**: Make precise, targeted edits
- **DO**: Follow existing code style and patterns
- **DO**: Add tests for new functionality
- **DO**: Update related documentation

- **DON'T**: Add unnecessary features or "improvements"
- **DON'T**: Refactor code not related to the task
- **DON'T**: Add excessive comments or documentation
- **DON'T**: Introduce breaking changes without discussion

### Security Considerations

- Never commit sensitive data (API keys, passwords, etc.)
- Validate user input at system boundaries
- Follow OWASP security guidelines
- Report potential security vulnerabilities

### Error Handling

- Handle errors gracefully
- Provide meaningful error messages
- Log errors appropriately
- Don't swallow exceptions silently

---

## Testing

### Test Structure

```
tests/
├── unit/           # Unit tests
├── integration/    # Integration tests
└── e2e/            # End-to-end tests
```

### Running Tests

```bash
# Run all tests (command TBD based on project setup)
npm test          # For Node.js projects
pytest            # For Python projects
go test ./...     # For Go projects
```

### Test Guidelines

1. Write tests for new features
2. Maintain existing test coverage
3. Use descriptive test names
4. Follow Arrange-Act-Assert pattern
5. Mock external dependencies

---

## Build and Deployment

### Local Development

```bash
# Installation (TBD)
# npm install / pip install -r requirements.txt / go mod download

# Development server (TBD)
# npm run dev / python manage.py runserver / go run main.go
```

### Production Build

```bash
# Build for production (TBD)
# npm run build / python setup.py build / go build
```

---

## Environment Configuration

### Environment Variables

Create a `.env` file for local development (never commit this file):

```bash
# Example environment variables
DEBUG=true
DATABASE_URL=<connection-string>
API_KEY=<your-api-key>
```

### Configuration Files

- `.env.example` - Template for environment variables
- `config/` - Configuration files for different environments

---

## Troubleshooting

### Common Issues

1. **Dependency Issues**: Clear cache and reinstall dependencies
2. **Build Failures**: Check for missing environment variables
3. **Test Failures**: Ensure test database is configured

### Getting Help

- Check existing documentation
- Search closed issues for similar problems
- Create a new issue with detailed description

---

## Contributing

### For AI Assistants

1. Always work on designated feature branches
2. Make atomic, focused commits
3. Follow existing code patterns
4. Ensure tests pass before pushing
5. Update this CLAUDE.md when project structure changes

### For Human Contributors

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request
5. Address review feedback

---

## Version History

| Version | Date       | Changes                          |
|---------|------------|----------------------------------|
| 0.1.0   | 2025-12-05 | Initial CLAUDE.md created        |

---

## Notes

This CLAUDE.md file will be updated as the project develops. Key areas to document as they are implemented:

- [ ] Specific technology stack and frameworks
- [ ] Database schema and data models
- [ ] API endpoints and contracts
- [ ] Third-party integrations
- [ ] CI/CD pipeline configuration
- [ ] Monitoring and logging setup

---

*Last updated: 2025-12-05*
