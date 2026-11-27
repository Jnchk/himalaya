# AGENTS.md

## Cairn

This repository follows **Cairn**, a language- and tool-agnostic convention for keeping a living spec, reviewable change proposals, and an honest history next to the code. The full format and by-hand guide live at <https://github.com/pimalaya/cairn> (`CAIRN.md` and `GUIDE.md`). No tooling is required: you create and check the structure by reading and following the rules.

If you are an agent working in this repository, do the following **by default, without being asked**.

### 1. Locate the Cairn root

The root is this repository (marked by the `cairn/` directory). All Cairn artifacts live under `cairn/`: `spec/` is current truth (one file per capability), `changes/` holds in-flight proposals, `log/` is the dated history.

### 2. Before non-trivial work, propose

For anything beyond a trivial fix, create `cairn/changes/<change-id>/` (kebab-case) with:

- `proposal.md`: *why* and *what* (frontmatter: `cairn: change`, `id`, `status: active`, `created`).
- `tasks.md`: the checklist.
- `delta.md`: what this changes in the spec (`## ADDED Requirements`, `## MODIFIED Requirements`, `## REMOVED Requirements`).

Let the human review intent **before** you write code. Trivial fixes may skip this and go straight to landing.

### 3. After work lands, fold and log (never skip)

- Fold the change's delta into `cairn/spec/<capability>.md` so the spec always reflects current truth (append ADDED, replace MODIFIED, delete REMOVED). A spec file holds current truth only, no history and no rationale.
- Append a dated entry `cairn/log/YYYY-MM-DD-<change-id>.md` describing what landed and which capabilities moved. Log entries are immutable.
- Set the change `status: landed`.

> **The forcing rule:** a change that affects behaviour is not *done* until the spec is updated and the log entry is written.

### 4. Stay conformant

Check the structure yourself against the strict rules (CAIRN.md §8): a discoverable root, `spec/ changes/ log/` present, every Cairn file carrying a valid `cairn:` type, each change having `proposal.md` and `tasks.md`, kebab-case ids, literal delta headings, and a log entry for every landed change. Everything else (prose, naming, ordering, extra files) is free.

## Everything else

For how this binary is built, where changes belong, and the Pimalaya standards it follows, read `CONTRIBUTING.md` and the `src/main.rs` header (the crate's architecture document). Manual provider test reports live under `cairn/spec/testing/`.

## Deployment

No systemd unit belongs to this repo: himalaya is a CLI with no daemon. On this machine it is
built from this fork and spawned on demand by `mcp-gateway` as a **stdio** upstream
(`servers.mail.command = ["~/.me/bin/himalaya", "-a", "<account>"]`), so the gateway owns the
process lifetime.

```sh
cargo build --release --no-default-features --features imap,maildir,smtp,rustls-ring
install -m0755 target/release/himalaya ~/.me/bin/himalaya
himalaya --version      # must print the same feature list as the build line
```

- The installed binary reports `+imap +maildir +rustls-ring +smtp` — a reduced feature set. Building
  with defaults adds JMAP, Gmail, Graph, mbox, ManageSieve and bundled SQLite and roughly doubles
  both build time and binary size; keep the feature list in sync between the build and the version
  check or a mailbox type will be missing at runtime.
- Configuration is `~/.config/himalaya/config.toml` (TOML, per account). It is a deployment artifact,
  not repository content: never copy it, or a password command, into the repo.
- Secrets stay out of `config.toml`: use the keyring or a `password.command`. The gateway passes no
  credentials, so a stdio spawn with a broken keyring fails on the first command, not at startup.
- Upgrade = rebuild, `install`, then restart the gateway only if the old process is still alive;
  each MCP call spawns a fresh process, so normally nothing needs restarting.

