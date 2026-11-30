# Private App Distribution Recipes

Notes on shipping updates of your **own private tools** (internal apps, household apps, personal
utilities) to your own devices **without a public app store** and **without manual sideloading**.

## The problem

AI coding agents such as Claude Code make it cheap to build small, personal tools: an Android app
for the household grocery list, a CLI or desktop utility packaged as a `.deb`. They also push you
into a fast cadence of many small releases in a day.

At that cadence the part that hurts is not building, it's **getting each new version onto the
device**:

- Public marketplaces (Play Store, Ubuntu's main archive) are the wrong place for private tools.
- Sideloading an APK or `dpkg -i`-ing a `.deb` by hand works once, but not twenty times in a sprint.

## The short answer

The tools already exist. Both platforms have a mature "third-party repository" mechanism with
update notifications built in. You host a repo, point your devices at it, and every tagged release
reaches them like any other update.

| Platform | Recipe | Client side | Server side |
|---|---|---|---|
| Android | [Self-hosted F-Droid repos](android-fdroid-repos.md) | [Droid-ify](https://github.com/Droid-ify/client) (or the F-Droid app) | `fdroidserver` index on static hosting, rebuilt by CI |
| Ubuntu / Debian | [Your own APT repo (a "PPA")](ubuntu-apt-repo.md) | `apt`, with a `sources` entry and a signing key | Signed APT repo on static hosting, rebuilt by CI; basic auth if private |

Both recipes share one shape:

```
git tag v1.4  ──►  CI builds + signs the APK / .deb  ──►  GitHub Release
                                                            │
                         CI regenerates the repo index  ◄───┘
                                     │
                     static hosting (S3 / R2 / any web server)
                                     │
            phones (Droid-ify) and machines (apt) pick up the update
```

The repo is just static files: an index plus the packages, signed. There is no app-store backend
to run.

## Patterns worth copying

1. **One repo per audience, not per app.** I run several F-Droid repos: a public one, a private one
   for tools only I use, and a household one for apps shared with my wife (e.g. a shared grocery
   app). Each person adds only the repos meant for them. Access control is per repo.
2. **Mix your repos with the public ecosystem in one client.** Droid-ify can hold your repos next to
   (or instead of) the official F-Droid repo. My own setup: the official F-Droid app for third-party
   open-source apps; Droid-ify with *only my repos* enabled and the default repos switched off. My
   own apps then live in one place, public or private, and are never mixed up with someone else's.
3. **Subscribe to your public repo too.** Because the public and private repos sit in the same
   client, whatever I release, publicly or privately, shows up in one place.
4. **Release = tag.** CI builds and signs, then triggers the repo rebuild. No step after `git tag`
   should be manual, or you'll stop doing it during a sprint.
5. **Sign with a real release key from day one.** Android refuses an update signed with a different
   key, and debug keys differ per machine. Keep the key in a password manager and in CI secrets.

Blog post version: [Shipping your own private apps without an app store](https://blog.danielrosehill.com/posts/private-app-distribution-fdroid-apt-snf53t).

## Contents

- [`android-fdroid-repos.md`](android-fdroid-repos.md): hosting F-Droid repos, Droid-ify setup,
  Play Protect, unattended updates, private repos with auth.
- [`ubuntu-apt-repo.md`](ubuntu-apt-repo.md): a signed APT repo for your `.deb` packages, public or
  behind authentication.

## Status

Personal notes, written 2026-11-30 from setups I run daily. They describe patterns, not a turnkey
tool. My public F-Droid repo's source is
[`danielrosehill/F-Droid-Public-Repo`](https://github.com/danielrosehill/F-Droid-Public-Repo) if you
want a working example of the CI side.

License: CC BY 4.0.
