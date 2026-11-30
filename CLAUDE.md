# Private-App-Distribution-Recipes

Public notes repo (created 2026-11-30): patterns for distributing private/internal tools via
self-hosted F-Droid repos (Android, Droid-ify) and a signed APT repo (Ubuntu/Debian).

- Release tier: small (`v1.0`, `v1.1`, ...).
- Public repo: keep it generic. No private hostnames, credentials, repo fingerprints of private
  repos, or names of private repos/apps. The owner's real setup lives in separate private repos.
- Plain markdown, no build.
