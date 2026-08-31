## What changed in 1.1.1

### Security and reliability

- Validates official Discord webhook URLs and redacts webhook secrets from errors.
- Fixes a synchronization race that could permanently strand future updates.
- Adds finite HTTP timeouts and bounded retry/backoff behavior.
- Prevents duplicate messages after uncertain create outcomes using durable write-ahead state and explicit recovery.
- Preserves message IDs across interrupted synchronization and shutdown.
- Fails closed when state is malformed, unreadable, unwritable, or cannot be durably replaced.
- Correctly handles Discord rate limits, server errors, missing messages, and non-message 404 responses.

### Maintenance and distribution

- Removes the obsolete duplicate Java implementation.
- Pins the Paper 26.2 API dependency.
- Adds automated tests and GitHub Actions validation.
- Adds release automation that builds the versioned JAR and SHA-256 checksum when a matching `1.1.1` or `v1.1.1` release tag is published.
- Uses the MIT License.