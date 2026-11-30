# Ubuntu / Debian: your own APT repo ("PPA")

Strictly, a *PPA* is a Launchpad-hosted archive. In everyday use the word means "an extra APT
source I add to get someone's packages", and that's all you need: a signed APT repository on static
hosting. Then `apt upgrade` delivers your tools with everything else.

## Options

| Route | Private? | Notes |
|---|---|---|
| **Self-hosted signed APT repo** (recommended) | Yes, with basic auth | Static files on S3/R2/any web server, rebuilt by CI. Full control. |
| Launchpad PPA | Public by default; private PPAs are a paid/commercial feature | Launchpad builds from *source* packages, which is slower to iterate on. |
| Hosted package services (Cloudsmith, packagecloud, Gemfury) | Yes, token auth | No infrastructure, but a paid tier for private repos. |

## Server side (self-hosted)

1. **Repo project** with a `packages/` directory (or a list of GitHub releases to pull `.deb`s from).
2. **GPG signing key** for the repo, its private half in a CI secret. Publish the public half
   (`.asc` / `.gpg`) at the repo root.
3. **CI workflow** on push / dispatch:
   - collect the `.deb`s (from `packages/` or from the apps' GitHub releases);
   - build the index with `reprepro` or `aptly` (or `apt-ftparchive` + `gpg --clearsign` for a
     single flat suite);
   - sync the result to the host;
   - optionally run an install test in a clean container (`apt update && apt install <pkg>`).
4. **Triggers.** As on Android: each app's release workflow dispatches the repo rebuild, so a tag is
   the only manual step.

### Gotchas

- **Version must increase** (`dpkg --compare-versions`), or `apt` won't treat it as an upgrade. Tie
  the Debian version to the release tag.
- **Short cache on the index** (`InRelease`, `Release`, `Packages*`) behind a CDN, the same issue as
  with F-Droid: a stale `InRelease` against a fresh `Packages` gives a hash-sum mismatch.
- Don't use `apt-key` (deprecated). Pin the key to the source with `signed-by`.

## Client side

```bash
# 1. Key, pinned to this source only
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://apt.example.com/key.gpg | sudo tee /etc/apt/keyrings/myapps.gpg >/dev/null

# 2. Source (deb822 format)
sudo tee /etc/apt/sources.list.d/myapps.sources >/dev/null <<'EOF'
Types: deb
URIs: https://apt.example.com/
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/myapps.gpg
EOF

sudo apt update && sudo apt install my-tool
```

From then on, `apt upgrade` (or unattended-upgrades, if you add the origin to it) keeps the tools
current.

## Keeping it private

APT supports **HTTP basic auth** natively, with credentials kept out of the sources file:

```bash
sudo tee /etc/apt/auth.conf.d/myapps.conf >/dev/null <<'EOF'
machine apt.example.com
login alice
password <token>
EOF
sudo chmod 600 /etc/apt/auth.conf.d/myapps.conf
```

Put basic auth on the host (a proxy, a Cloudflare Worker, or the web server). As with F-Droid, avoid
auth that needs custom headers or a browser login: `apt` won't send them. Hosted services issue a
per-user token used the same way.
