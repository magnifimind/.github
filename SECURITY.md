# Security Policy

## Our Commitment

Magnifimind takes the security of our projects seriously. We appreciate the security research community's efforts in responsibly disclosing vulnerabilities and will work to quickly address any issues.

## Supported Versions

We actively support security updates for the following versions of our projects:

| Project | Version | Supported |
| ------- | ------- | --------- |
| go-tools | Latest | ✅ |
| redis-postgres-cache | Latest | ✅ |
| k8s-leader-pattern | Latest | ✅ |
| All projects | < Latest | ❌ |

We recommend always using the latest version of our projects to ensure you have the most recent security patches.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

### How to Report

Send security vulnerability reports to:

**davealexenglish@gmail.com**

Include as much information as possible:

1. **Type of issue** (e.g., SQL injection, authentication bypass, race condition)
2. **Affected project and version**
3. **Location** (file path, line number if possible)
4. **Step-by-step reproduction** (how to trigger the vulnerability)
5. **Proof of concept** (code, commands, or screenshots)
6. **Impact assessment** (what an attacker could do)
7. **Suggested fix** (if you have one)

### What to Expect

After submitting a vulnerability report:

1. **Initial Response**: Within 48 hours, we'll acknowledge receipt
2. **Assessment**: Within 7 days, we'll provide an initial assessment of the severity
3. **Updates**: We'll keep you informed of our progress every 7 days
4. **Resolution**: We'll work to release a fix as quickly as possible depending on severity:
   - **Critical**: Within 7 days
   - **High**: Within 14 days
   - **Medium**: Within 30 days
   - **Low**: Within 90 days
5. **Disclosure**: We'll coordinate public disclosure with you after a fix is available

## Severity Classification

We follow the CVSS (Common Vulnerability Scoring System) framework:

### Critical (9.0-10.0)
- Remote code execution
- Complete system compromise
- Unauthorized access to sensitive data at scale

### High (7.0-8.9)
- Privilege escalation
- SQL injection
- Authentication bypass
- Significant data exposure

### Medium (4.0-6.9)
- Denial of service
- Information disclosure
- CSRF attacks
- Race conditions with limited impact

### Low (0.1-3.9)
- Minor information leaks
- Issues requiring unlikely preconditions
- Limited local attacks

## Security Best Practices

When using Magnifimind projects, we recommend:

### General
- Always use the latest version
- Enable all security features by default
- Follow principle of least privilege
- Implement proper logging and monitoring
- Review our security advisories regularly

### Kubernetes Projects
- Use RBAC with minimal required permissions
- Enable Pod Security Standards
- Run containers as non-root users
- Use network policies to restrict traffic
- Regularly update Kubernetes cluster and dependencies

### Database/Cache Projects
- Use strong authentication credentials
- Enable TLS/SSL for all connections
- Implement connection pooling limits
- Use prepared statements to prevent injection
- Encrypt sensitive data at rest and in transit
- Regularly backup data and test recovery

### Go Applications
- Keep Go version updated to latest patch release
- Run `go mod tidy` regularly
- Use `govulncheck` to scan for known vulnerabilities
- Enable race detector in tests: `go test -race`
- Review dependencies for security issues

## Dependency Security

We actively monitor dependencies for security vulnerabilities:

- **Automated scanning**: GitHub Dependabot alerts enabled
- **Regular updates**: Dependencies reviewed and updated monthly
- **Vulnerability response**: Critical dependency vulnerabilities patched within 7 days

## Security Disclosure Policy

### Public Disclosure

After a security issue is resolved, we will:

1. Publish a security advisory on GitHub
2. Credit the reporter (unless they prefer to remain anonymous)
3. Document the CVE identifier (if applicable)
4. Describe the vulnerability, impact, and fix
5. Provide migration guidance if breaking changes are required

### Coordinated Disclosure

We request a **90-day embargo** on public disclosure to allow:
- Time to develop and test a fix
- Release of patched versions
- Users to update their deployments

We're happy to coordinate disclosure timing with security researchers.

## Bug Bounty Program

While we don't currently offer a paid bug bounty program, we will:

- Publicly credit researchers who report valid vulnerabilities
- Feature significant findings in our security hall of fame
- Provide Magnifimind swag for high-severity findings (when available)

## Out of Scope

The following are generally **not considered security vulnerabilities**:

- Issues in unmaintained/archived projects
- Issues requiring physical access to the system
- Social engineering attacks
- Denial of service against third-party services
- Issues in dependencies (report to the upstream project)
- Theoretical vulnerabilities without proof of concept
- Best practice violations without direct security impact
- Issues already reported or publicly disclosed

## Security Hall of Fame

We thank the following researchers for responsibly disclosing security issues:

*No vulnerabilities reported yet - be the first!*

## Contact

For any questions about this security policy:

- **Security issues**: davealexenglish@gmail.com
- **General questions**: davealexenglish@gmail.com
- **PGP Key**: Available upon request

## Additional Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CWE Top 25](https://cwe.mitre.org/top25/)
- [Kubernetes Security Best Practices](https://kubernetes.io/docs/concepts/security/)
- [Go Security Documentation](https://go.dev/security/)

---

**Thank you for helping keep Magnifimind and our users safe!**
