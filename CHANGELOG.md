# Changelog

Every Ghostberry release is listed here. Installs show a banner in Ghost Admin
and email the blog's admins when a newer release is out; to update, re-run the
install command:

```bash
curl -fsSL https://raw.githubusercontent.com/dm807cam/ghostberry/main/install.sh | sudo bash
```

<!--
Releasing (maintainers): bump VERSION, add a "## [x.y.z] - YYYY-MM-DD" entry
at the top, run tools/build-update-feed.sh, and commit the regenerated
docs/update-check/ files in the same PR. Patch = version/security bumps and
fixes, minor = new features, major = changes that need manual steps.
-->

## [1.1.3] - 2026-12-07

Security and maintenance update. Re-run the install command to get it; your
blog is backed up first, as always.

### Security
- **cloudflared 2026.11.1 → 2026.12.0.** 2026.11.2 updates the Go networking
  and crypto libraries the tunnel is built with, which fixes
  [CVE-2026-78661](https://osv.dev/vulnerability/GO-2026-6860) (high, a
  slowdown triggered by crafted HTML in `golang.org/x/net`) found in the old
  image, and makes the tunnel read a stream's protocol version in full
  ([2026.11.2 release notes](https://github.com/cloudflare/cloudflared/blob/2026.11.2/RELEASE_NOTES)).
  2026.12.0 rebuilds on a newer base image, which drops a high-severity
  `libzstd1` issue, and reconnects more reliably after Cloudflare moves your
  tunnel to another region
  ([2026.12.0 release notes](https://github.com/cloudflare/cloudflared/blob/2026.12.0/RELEASE_NOTES)).

### Changed
- **Ghost 6.78.0 → 6.81.2.** Adds comment analytics, separate web and email
  visibility settings for cards, headings in call-to-action cards, and new
  Admin colours. Fixes include restricted card text no longer showing in
  newsletter inbox previews, scheduled posts that were unscheduled in bulk no
  longer publishing anyway, paid checkouts no longer failing on long names,
  and staff sign-in after a password reset
  ([6.79.0](https://github.com/TryGhost/Ghost/releases/tag/v6.79.0),
  [6.80.0](https://github.com/TryGhost/Ghost/releases/tag/v6.80.0),
  [6.81.0](https://github.com/TryGhost/Ghost/releases/tag/v6.81.0),
  [6.81.1](https://github.com/TryGhost/Ghost/releases/tag/v6.81.1),
  [6.81.2](https://github.com/TryGhost/Ghost/releases/tag/v6.81.2)).
  No new Ghost security advisories since 1.1.2
  ([Ghost advisories](https://github.com/TryGhost/Ghost/security/advisories)).

## [1.1.2] - 2026-11-20

Security and maintenance update. Re-run the install command to get it; your
blog is backed up first, as always.

### Security
- **Mail container (maddy) 0.9.7 → 0.9.8**, a security release. It fixes a
  crash of the whole mail server from one crafted IMAP line
  ([GHSA-3gp8-jmrg-pq2v](https://github.com/foxcpp/maddy/security/advisories/GHSA-3gp8-jmrg-pq2v),
  high) and a crash in LDAP sign-in
  ([GHSA-854c-vjm7-rqw8](https://github.com/foxcpp/maddy/security/advisories/GHSA-854c-vjm7-rqw8)).
  Ghostberry's mail container only sends mail and uses neither IMAP nor LDAP,
  so your blog was not exposed; the update keeps it on a supported version
  ([release notes](https://github.com/foxcpp/maddy/releases/tag/v0.9.8)).
- **cloudflared 2026.11.0 → 2026.11.1.** Moves to OpenTelemetry 1.47.0
  ([GHSA-q7gw-24fr-5p69](https://osv.dev/vulnerability/GHSA-q7gw-24fr-5p69)),
  ships a patched zlib in the image, and reconnects the tunnel by itself when
  Cloudflare moves your account to another region
  ([release notes](https://github.com/cloudflare/cloudflared/blob/2026.11.1/RELEASE_NOTES)).

### Changed
- **Ghost 6.77.0 → 6.78.0.** Fixes gift redemption for new members on
  paid-only sites, feature image captions, links in cards that got mangled,
  and analytics date ranges; Stripe Checkout can now ask for a shipping
  address and phone number
  ([release notes](https://github.com/TryGhost/Ghost/releases/tag/v6.78.0)).
  No new Ghost security advisories since 6.77.0.

## [1.1.1] - 2026-11-18

A fix for the one-command install. If your blog is already running, nothing
changes for you; re-run the install command as usual to get it.

### Fixed
- **The install command now runs to the end.** On a fresh install,
  `curl … | sudo bash` stopped right after "Installing the Almanac theme" and
  still reported success: Ghost was never started, and the health check, the
  Almanac setup and the mail DNS records were skipped. A re-run could stop the
  same way after its backup. If this happened to you, run the install command
  again, or start Ghost with `sudo systemctl start ghostberry`.

## [1.1.0] - 2026-11-17

Ghostberry now ships with its own theme. Re-run the install command to get it;
your blog is backed up first, as always, and **keeps the theme it has now**.

### Added
- **Almanac, a clean theme for personal blogs.** A side rail with your name,
  navigation and a subscribe form; one serif reading column; a table of
  contents on posts; light and dark mode; phone layout. Fonts are served from
  your Pi, so pages make no third-party requests. It passes Ghost's theme
  checker for Ghost 6 with no warnings.
- **Almanac covers Ghost's features:** members, comments, search,
  recommendations, the announcement bar, author pages, tag images, featured
  and members-only markers, and every editor card in light and dark. Its text
  is English and can be translated (`locales/`). The footer says "Hosted with
  Ghostberry"; a theme setting turns that off.
- **A new blog starts on Almanac.** The installer switches to it only while
  nobody has signed up to Ghost Admin yet (`GHOSTBERRY_THEME=keep` leaves
  Ghost's default). On an existing blog it is installed but not switched on:
  pick it under **Settings → Design → Change theme → Installed**, or run
  `./scripts/theme.sh activate`.
- **`scripts/theme.sh`** (`install`, `activate`, `status`). Updates re-install
  the theme, so customise a renamed copy, not the installed one: see
  [The Almanac theme](README.md#the-almanac-theme).

### Changed
- **The Ghostberry website now wears Almanac**: the same type, colours and
  side-rail layout as the theme, with a section that shows it.
- `restore.sh` re-installs Almanac after restoring, so a backup from before
  this release doesn't remove it.

## [1.0.2] - 2026-11-17

Documentation fixes only: your blog and its containers stay the same. Updating
is optional; re-running the install command takes a backup and restarts Ghost
for a minute, so pick a quiet moment, or wait for the next release.

### Fixed
- **Troubleshooting guide:** the tunnel token is under **Networking → Tunnels**
  in the main Cloudflare dashboard, not under Zero Trust. The README and
  website already said this
  ([Cloudflare docs](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/)).
- **Backup guide:** a bucket lock rule now also needs a name, and you finish
  with **Save changes**
  ([Cloudflare docs](https://developers.cloudflare.com/r2/buckets/bucket-locks/)).

## [1.0.1] - 2026-11-16

Security update. Re-run the install command to get it; your blog is backed up
first, as always.

If you set `GHOST_IMAGE` or `CLOUDFLARED_IMAGE` in `.env` yourself, those lines
win over this release and are not updated: delete them, then re-run the install
command. The installer now warns when such a line is older than the release's
version.

### Security
- **Ghost 6.75.0 → 6.77.0.** Fixes eleven Ghost security advisories published
  on 13 November 2026, including a high-severity bypass of Ghost's sign-in
  brute-force protection
  ([GHSA-fxxr-gqx3-p253](https://github.com/TryGhost/Ghost/security/advisories/GHSA-fxxr-gqx3-p253)),
  members-only content exposed through the Content API
  ([GHSA-994c-84qf-j7q9](https://github.com/TryGhost/Ghost/security/advisories/GHSA-994c-84qf-j7q9)),
  deleted or hidden comments readable through the comments API
  ([GHSA-9c5c-w94h-xp32](https://github.com/TryGhost/Ghost/security/advisories/GHSA-9c5c-w94h-xp32)),
  revenue numbers visible to all staff
  ([GHSA-vh3j-4gg7-7vjw](https://github.com/TryGhost/Ghost/security/advisories/GHSA-vh3j-4gg7-7vjw)),
  and brute-forcing of a private site's access code
  ([GHSA-q58f-57cg-xfw5](https://github.com/TryGhost/Ghost/security/advisories/GHSA-q58f-57cg-xfw5)).
  If your site is private, visitors enter the access code once more after
  the update. Full list:
  [Ghost security advisories](https://github.com/TryGhost/Ghost/security/advisories).
  Release notes: [6.76.0](https://github.com/TryGhost/Ghost/releases/tag/v6.76.0),
  [6.77.0](https://github.com/TryGhost/Ghost/releases/tag/v6.77.0).
- **cloudflared 2026.10.7 → 2026.11.0.** Fixes a way to slip past Cloudflare
  Access with crafted URL parameters, and moves to Go 1.27.4
  ([release notes](https://github.com/cloudflare/cloudflared/blob/2026.11.0/RELEASE_NOTES)).

## [1.0.0] - 2026-11-10

First versioned release.

### Added
- **Update notices:** a banner in Ghost Admin plus one email to the blog's
  Owner and Administrators when a newer Ghostberry release is out
  (`UPDATE_NOTICES=off` to disable). Re-running the install command is now
  the one way to update; `scripts/update.sh` is gone.
- **Exact image versions** pinned in `docker-compose.yml`: Ghost 6.75.0,
  MySQL 8.0.46, cloudflared 2026.10.7, maddy 0.9.7, rclone 1.76.0. Each
  release moves every install to the same tested set.
- **Off-site backups to Cloudflare R2** (`OFFSITE=r2`, `scripts/offsite.sh`).
- **Built-in send-only mail server** (maddy) with DKIM, so Ghost's sign-in
  links and password resets work from the first boot (`scripts/mail.sh`).
- Redesigned website.

### Changed
- Ghost 5 → Ghost 6. Installs on the old `ghost:5-alpine` default move
  automatically (after a backup).
- `.env` no longer stores image versions unless you override one on purpose,
  so releases can actually update them.

### Fixed
- `backup.sh` always exited with an error when encryption was on, which made
  updates abort.
- `restore.sh` failed halfway (Ghost's sticky content folder).
- Disaster recovery didn't keep the old backup encryption key.
- Several installer and `setup.sh` re-run bugs (SMTP port prompt, settings
  passed as environment variables being ignored, changes not applied).
