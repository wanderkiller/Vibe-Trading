# Local deployment for Vibe-Trading (upstream main 0b039db0a)

This fork tracks upstream main (merged at 0b039db0a, after the v0.1.19
release; the package still reports 0.1.19) and adds the deployment files used
for the verified Docker installation.

Code patch carried on top of upstream (re-check on every merge, drop it once
upstream fixes the same problem): `search_symbol` runs Eastmoney and Yahoo
concurrently and caps Eastmoney at 3 s of the tool's 6 s gateway deadline
(`agent/src/tools/symbol_search_tool.py`, tests in
`agent/tests/test_symbol_search_tool.py`). From this server Eastmoney's suggest
endpoint takes over 6 s on about half of requests; run one after the other,
that used up the deadline, Yahoo was refused by local pacing and the tool
failed with `data_gateway_unavailable`.

`Dockerfile.local` follows the upstream Dockerfile and adds Anthropic and
DeepSeek adapters from `requirements-local-providers-lock.txt`. The overlay
pins versions and download hashes. Since 0.1.18 the base lock itself pins
langchain-core 1.6.6 (langchain-anthropic 1.7.2 requires at least 1.6.2), so the
overlay replaces no base pin. The final build runs `pip check`.

`docker-compose.override.yml` selects that Dockerfile, host networking, and a
127.0.0.1:8899 listener. The host's reverse proxy must forward to that listener.
The override allows loopback proxy identity to be preserved for forwarded
requests. Compose automatically loads this override next to docker-compose.yml.

Provide credentials locally using the configuration paths documented in the
upstream README. Persistent user configuration at ~/.vibe-trading/.env takes
precedence over agent/.env for values not already supplied by the environment.
The Docker user home and its configuration are retained by the vibe-home
volume. Environment files, credentials, transcripts, and runtime data are not
included in the repository.

## Standalone deployment

Deploy with `docker compose build && docker compose up -d` after backing up the image and the named volumes.

Back up the existing image, environment files, and named volumes before
upgrading. Stop the service while archiving its volumes to preserve a consistent
session database. Preserve all volume names and mounts when replacing the
container. To restore a retained image, tag it as the Compose service image and
recreate the service with --no-build; restore data only after separately saving
any newer sessions.

When merging another upstream release, refresh Dockerfile.local from the new
Dockerfile, retain the provider-overlay installation, and review both upstream
dependency locks against the overlay.

Upstream main stores each session as `thread.jsonl`. Pre-thread sessions are
converted once (lazily on first access, or all at once with
`vibe-trading sessions migrate`); the conversion writes
`thread_migration.json` and keeps `messages.jsonl`, so an older image can still
read the sessions after a rollback, but turns recorded by the newer image are
only in `thread.jsonl`. Rehearse the migration on a copy of the vibe-home volume
before deploying a release that changes the session format.

Validation for the main 0b039db0a update (2026-12-01): the image built and pip
check passed. The migration was rehearsed on a copy of vibe-home (11 of 11
sessions migrated, a second run migrated 0, message counts per session matched
the old API), then run in production with the same result (1032 thread items,
message counts unchanged). The Anthropic adapter made a live call through the
local gateway before and after deployment. Health/readiness, session database
integrity, configuration hashes, user-skill hashes, and persistent mounts were
checked after deployment. Upstream tests were not run locally.
