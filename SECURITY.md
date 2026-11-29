# Security policy

This policy covers every repository in the [loremly](https://github.com/loremly) organization and the website at [loremly.com](https://www.loremly.com), including its API.

## Reporting a vulnerability

Please don't open a public issue for security problems.

- **Preferred:** use **Report a vulnerability** on the repository's **Security** tab. This opens a private advisory that only the maintainers can see.
- **Or** use the [contact page](https://www.loremly.com/contact) and mention "security" in your message.

Include what you found, how to reproduce it, and what an attacker could do with it. You'll get a reply within 3 working days, and a fix or a plan within 14 days for confirmed issues. Reporters are credited in the release notes unless they'd rather not be.

## In scope

- The `loremly` npm package and CLI
- The website and the REST API at loremly.com

## Out of scope

- Volume-based denial of service or rate-limit testing
- Findings that need a compromised device or browser
- Missing security headers with no demonstrated impact

## Supported versions

Only the latest release of the npm package and the live website get security fixes.
