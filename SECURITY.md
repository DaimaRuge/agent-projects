# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

We take the security of Agent Projects seriously. If you have discovered a security vulnerability, we appreciate your help in disclosing it to us in a responsible manner.

### How to Report

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, please report them via email to: security@example.com

You should receive a response within 48 hours. If for some reason you do not, please follow up via email to ensure we received your original message.

### What to Include

Please include the following information in your report:

1. **Type of issue**: e.g. buffer overflow, SQL injection, XSS, etc.
2. **Full paths of source file(s)** related to the manifestation of the issue.
3. **The location of the affected source code**: tag/branch/commit or direct URL.
4. **Step-by-step instructions** to reproduce the issue.
5. **Proof-of-concept or exploit code** (if possible).
6. **Impact of the issue**, including how an attacker might exploit it.

### Our Commitment

- We will acknowledge your email within 48 hours.
- We will send a more detailed response within 96 hours indicating the next steps.
- We will keep you informed of the progress towards a fix.
- We may ask for additional information or guidance.

### Disclosure Policy

- We ask that you give us a reasonable amount of time to fix the issue before publishing it.
- We will publicly acknowledge your responsible disclosure (if you wish).
- We will not take legal action against researchers who report vulnerabilities in good faith.

## Security Best Practices

When using Agent Projects:

1. **API Keys**: Never commit API keys to version control. Use environment variables.
2. **Authentication**: Always use JWT tokens and refresh them regularly.
3. **HTTPS**: Always use HTTPS in production.
4. **Updates**: Keep dependencies up to date.
5. **Validation**: Validate all user inputs.
6. **Rate Limiting**: Implement rate limiting on all public APIs.

## Security Features

Agent Projects includes the following security features:

- ✅ JWT-based authentication
- ✅ Rate limiting
- ✅ Input validation
- ✅ SQL injection protection (via Prisma ORM)
- ✅ XSS protection
- ✅ CORS configuration
- ✅ Helmet.js security headers
- ✅ Environment variable encryption

## Contact

For security-related questions or concerns, please contact:
- Email: security@example.com
- GitHub: [@DaimaRuge](https://github.com/DaimaRuge)

---

**Last Updated**: 2026-03-05
