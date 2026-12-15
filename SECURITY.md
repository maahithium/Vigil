# Security and data handling

VIGIL is an educational simulation. Use synthetic telemetry only; do not enter real medical records or other sensitive information.

## Configuration

- Keep credentials and local environment files outside version control.
- Use placeholder values in tracked configuration templates.
- Review source files, deployment configuration and Git history for accidental credential exposure before publishing or deploying.
- Never inject a private API key into a browser bundle. Any future external API integration should use a suitably protected server-side endpoint.
- Rotate any credential suspected of exposure.

A clean working tree does not establish that earlier commits or deployed assets are free of secrets. No unconditional security guarantee is made.

## Reporting

If you discover a vulnerability, avoid posting credentials or sensitive reproduction details in a public issue. Use GitHub's private vulnerability reporting feature if enabled, or contact the repository maintainer privately.

This project is a prototype, not a certified clinical or spacecraft system.
