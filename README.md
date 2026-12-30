# plausible-server

Docker Compose deployment of [Plausible CE](https://github.com/plausible/community-edition)
serving analytics.rdnl.dev on the Hetzner server (`/root/plausible`).

Based on `plausible/community-edition` (MIT, see LICENSE). Secrets live only in
`/root/plausible/.env` on the server and are never committed.

## Updates

**Patch releases** (v3.2.x) install themselves: `compose.yml` uses the `v3.2`
tag, which Plausible moves to each new patch release, and the server pulls it
once a day (`update-plausible`), backing up Postgres first. These skip the
signature check below, so they rely on trusting Plausible's published images.

**Everything else** needs a merge. The server sends a daily push notification
(`pending-updates.timer`) while a Dependabot PR has been waiting for over a day.

1. Dependabot checks daily for new image versions and opens a pull request.
2. Review the release notes linked in the PR, then merge it **locally** with a
   signed merge commit (this clone is set up to sign with an SSH key):

   ```sh
   git fetch origin && git merge -S --no-ff origin/<dependabot-branch> && git push
   ```

   Don't use GitHub's merge button: those commits are signed with GitHub's key
   and the server refuses them.
3. Within 5 minutes the server's `update-plausible.timer` sees the new commit,
   checks it is signed by a key in `/etc/plausible-allowed-signers`, dumps the
   Postgres database to `/root/backups/`, pulls the images and restarts the
   stack. A push notification reports success, failure, or a refused
   (unsigned) commit.

The signature check exists because the script runs `docker compose` as root: an
unchecked push to `main` would be root on the server. To add or replace a
signing key, edit `/etc/plausible-allowed-signers` on the server.

Major Postgres/ClickHouse versions are ignored by Dependabot because they need a
data migration; follow the community-edition release notes for those.

## Backups

`backup-plausible.timer` runs daily at 03:15 UTC (before the 04:00 UTC reboot
window) and dumps both Postgres and ClickHouse (schema + Native table dumps) to
`/var/backups/plausible` with 14-day retention. The home NAS pulls these over
read-only `rsync` (`rrsync -ro`) as the `backup-plausible` user.

Separately, `update-plausible` saves a pre-update Postgres dump to
`/root/backups/` (keeping the last 10) before applying updates.

## Exposure

Caddy (not in this repo, `/etc/caddy/Caddyfile`) terminates TLS, sets HSTS,
strips spoofable client IP headers (`X-Plausible-IP`, `CF-Connecting-IP`,
`B-Forwarded-For`, `Forwarded`), and proxies analytics.rdnl.dev to Plausible,
which listens on `127.0.0.1:8000` only. There is no basic auth in front:
Plausible has its own login (registration is invite-only), and Google OAuth
needs a clean `/auth/google/callback` redirect.

`compose.override.yml` adds container hardening (`no-new-privileges`, dropped
capabilities, memory/PID limits, and log rotation).
