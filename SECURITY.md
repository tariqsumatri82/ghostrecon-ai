# Security Policy

## Supported Versions

| Version | Supported |
| --- | --- |
| `1.0.x` / `main` | Yes |

## Scope & Responsible Use

`ghostrecon-ai` queries **public profile URLs** for a user-supplied username directly from your own machine. It does not bypass authentication, CAPTCHAs, or rate limits, and it sends no telemetry back to the maintainer.

## Reporting a Vulnerability

If you find a security issue (for example, unsafe URL handling, SSRF risk, command injection, or unintended data disclosure):

1. **Please do not open a public issue** with exploit details.
2. Report it privately using GitHub's **Security → Report a vulnerability** button on this repository (if enabled), or reach out directly via [LinkedIn](https://www.linkedin.com/in/tariqsumatri/).
3. Include the command, input, affected file/line, and reproduction steps.

We aim to acknowledge reports within **72 hours** and publish fixes with clear regression tests.
