# Burda Fork of Hermes Agent

Fork of [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) maintained by [@burda1marketing-eng](https://github.com/burda1marketing-eng).

Instances using this fork on `burdaforge` VPS: `hermes` / `hermes-wife` / `hermes-mama` / `hermes-aleksey`.

## Why a fork

Upstream Hermes has occasional bugs that bite production setups. Small targeted patches go here, versioned, so all instances upgrade by `git pull && rebuild` once verified.

Not hostile — patches are minimal, well-documented, and intended to be upstreamed as PRs when stable.

## Versioning

Tags follow `vX.Y.Z-burda.N`:
- `vX.Y.Z` — base upstream commit / release this patch set applies on top of.
- `-burda.N` — sequence number of our patch set (N=1 is first).

## Patch log

### v0.14.0-burda.1 (2026-05-31)

**Fix: character loss on first streamed Telegram message.**

- File: `gateway/config.py`
- Change: `StreamingConfig.transport` default `"edit"` → `"off"`.
- Symptom upstream: first ~24 chars of first message truncated for end users on Telegram when streaming via `sendMessageDraft` (Bot API 9.5). User-visible as `"вет!"` instead of `"Привет!"`.
- Rationale: setting transport to `"off"` bypasses the stream consumer entirely. Trade-off is no "печатает" effect, acceptable for chat-style workloads.
- Confirmed across `hermes-mama` 2026-05-31 after per-instance `~/.hermes-<name>/config.yaml` override:
  ```yaml
  streaming:
    transport: "off"
  ```

## Rebuilding instances with this fork

On burdaforge VPS:

```bash
cd ~/projects/hermes-agent
git remote add burda-fork https://github.com/burda1marketing-eng/hermes-burda-fork.git 2>/dev/null || true
git fetch burda-fork --tags
git checkout v0.14.0-burda.1
docker build -t hermes-agent:latest .
for inst in hermes hermes-wife hermes-mama; do
  cd ~/projects/$inst && docker compose --env-file ~/.${inst#hermes-}/.env restart
done
```

## Related

- [burda1marketing-eng/tutor-os](https://github.com/burda1marketing-eng/tutor-os) — Skills Bundle for `hermes-mama`
- See `~/burda-vault/wiki/entities/hermes-plus-bruce.md` for instance ecosystem
