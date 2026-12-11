# 0022. Dependencies are updated by hand, on an advisory or a reason

- **Status:** Accepted
- **Date:** 2026-12-11

## Context

Dependabot version updates opened a pull request for every new release of a
package in use: Composer weekly, npm, GitHub Actions and the Docker base image
monthly or weekly. Most of them changed nothing the application needed, and each
one still had to be reviewed, rebased and merged. A major release such as
Filament 5 arrived the same way as a patch.

ADR-0021 already makes the weekly `composer audit` run the signal to update. The
version-update pull requests repeated that signal without the reason.

## Decision

- `.github/dependabot.yml` is removed: no version-update pull requests for any
  ecosystem. Automatic security-update pull requests stay off in the repository
  settings.
- Dependabot alerts stay on. They and the weekly `dependency-audit.yml` run are
  what report a vulnerable version.
- `composer.lock` is the pinned set. An update is a deliberate change on a
  release branch: `composer update` within the constraints in `composer.json`,
  the full `make check`, a changelog entry under "Security" or "Changed".
- A new major version (Filament 5, Laravel 14) is a planned piece of work with
  its own release, not a dependency bump.

## Consequences

- Between two updates the lock file falls behind upstream. A vulnerability in it
  shows up as an alert and as a red weekly audit, and is fixed by hand.
- Updates come in batches, so one release branch carries many package changes at
  once. The test suite and the static gates are what make that safe.
- GitHub Actions stay on major-version tags and the FrankenPHP base image on its
  `1-php8.4` tag, so their patch releases still arrive without a pull request.

## Alternatives

- Keep version updates with a longer interval or grouped into one pull request.
  Rejected: fewer pull requests, but still updates without a reason to move.
- Enable automatic security-update pull requests. Rejected: they fix one advisory
  at a time on whatever branch is current, which ADR-0021 already rejected for the
  audit gate.
