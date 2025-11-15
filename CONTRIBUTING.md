# Contributing to Magnifimind Projects

Thank you for your interest in contributing to Magnifimind! We appreciate your time and effort in helping improve our distributed systems and platform engineering tools.

## Getting Started

### Prerequisites

Before contributing, ensure you have:
- Go 1.21 or later installed
- Docker and Docker Compose (for local testing)
- Git configured with your GitHub account
- Familiarity with the project you're contributing to

### Finding Something to Work On

1. **Check existing issues** - Look for issues labeled `good first issue` or `help wanted`
2. **Review project roadmaps** - Check each repository's README for planned features
3. **Propose new ideas** - Open an issue to discuss new features or improvements before implementing

## Development Workflow

### 1. Fork and Clone

```bash
# Fork the repository on GitHub, then:
git clone git@github.com:YOUR_USERNAME/REPOSITORY_NAME.git
cd REPOSITORY_NAME

# Add upstream remote
git remote add upstream git@github.com:magnifimind/REPOSITORY_NAME.git
```

### 2. Create a Feature Branch

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/your-bug-fix
```

### 3. Make Your Changes

- Write clear, concise code following Go best practices
- Add tests for new functionality
- Update documentation as needed
- Keep commits atomic and well-described

### 4. Run Tests

```bash
# Run all tests
go test ./...

# Run tests with coverage
go test -cover ./...

# Run tests with race detector
go test -race ./...
```

### 5. Commit Your Changes

Follow conventional commit format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `test`: Adding or updating tests
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `chore`: Maintenance tasks

Example:
```
feat(cache): add TTL support for Redis cache entries

Implement configurable TTL for cache entries to prevent
stale data and manage memory usage.

Closes #123
```

### 6. Push and Create Pull Request

```bash
git push origin feature/your-feature-name
```

Then open a pull request on GitHub with:
- Clear description of changes
- Reference to related issues
- Screenshots/examples if applicable
- Confirmation that tests pass

## Code Standards

### Go Code Style

- Follow the [Effective Go](https://go.dev/doc/effective_go) guidelines
- Use `gofmt` and `golint` before committing
- Keep functions focused and small
- Write descriptive variable and function names
- Add godoc comments for exported functions and types

### Testing Standards

- Aim for 80%+ code coverage
- Write table-driven tests where appropriate
- Include integration tests for critical paths
- Use meaningful test names: `TestFunctionName_Scenario_ExpectedBehavior`

Example:
```go
func TestCacheGet_WithExpiredKey_ReturnsNil(t *testing.T) {
    // test implementation
}
```

### Documentation

- Update README.md if adding new features
- Add inline comments for complex logic
- Include examples in godoc comments
- Update architecture diagrams if changing system design

## Pull Request Process

1. **Ensure all tests pass** - CI must be green
2. **Update documentation** - Keep docs in sync with code
3. **Request review** - Tag relevant maintainers
4. **Address feedback** - Respond to all review comments
5. **Squash commits** - Clean up commit history if requested
6. **Wait for approval** - At least one maintainer approval required

## Project-Specific Guidelines

### Kubernetes Projects
- Test against multiple K8s versions (see project README)
- Follow [Kubernetes controller best practices](https://kubernetes.io/docs/concepts/architecture/controller/)
- Include proper RBAC configurations
- Test leader election scenarios

### Database Projects
- Include migration scripts for schema changes
- Test connection pooling and retry logic
- Document query performance considerations
- Test transaction rollback scenarios

### Cache Projects
- Test cache invalidation strategies
- Document consistency guarantees
- Include benchmarks for performance-critical code
- Test cache failure scenarios

## Community Guidelines

### Communication

- **Be respectful** - Treat everyone with respect and kindness
- **Be constructive** - Provide helpful feedback
- **Be patient** - Maintainers are volunteers
- **Be clear** - Write clear descriptions and comments

### Getting Help

- **GitHub Issues** - For bug reports and feature requests
- **GitHub Discussions** - For questions and general discussion
- **Email** - For security issues: security@magnifimind.dev

## Recognition

Contributors who make significant contributions will be:
- Added to the project's CONTRIBUTORS file
- Mentioned in release notes
- Invited to join as a maintainer (for sustained contributions)

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (typically MIT or Apache 2.0 - see project LICENSE file).

---

Thank you for contributing to Magnifimind! Your efforts help build better tools for the distributed systems community.
