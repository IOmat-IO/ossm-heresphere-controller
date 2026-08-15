# Security and trust

## Unsigned Windows installer

The current Windows installer is not digitally signed. Windows SmartScreen may warn before execution. Download release binaries only from the official GitHub Releases page and compare their SHA-256 checksum when needed.

## Reviewing and rebuilding

The full source code, dependency lock file and build instructions are published so that the application can be reviewed and rebuilt independently.

The application does not intentionally upload analytics, funscripts or diagnostic logs. Detailed logs are disabled by default and remain on the local PC unless the user shares them manually.

## Reporting a security issue

Do not publish sensitive device information or private diagnostic data in a public issue. Contact the repository maintainer through GitHub first and provide only the minimum information required to reproduce the problem.
