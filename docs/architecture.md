# Architecture

Design of the source builder IaC: components, configuration scope, the
dependency model, the secrets model, and how host bootstrap and variant
isolation work.

## Components

| Layer | Tool | Responsibility |
|-------|------|----------------|
| Control node | **Ansible** (+ Make) | resolves modules/packages, prepares the source tree and feeds, renders `.config` and the overlay, orchestrates the build container, fetches artifacts |
| Build host | **Docker** | runs the project's pinned build image per variant |
| Build image | `roles/buildroot/files/Dockerfile` | the entire OpenWrt buildroot toolchain (compilers, `pahole`, `ccache`, ...) on Debian 13 slim |
| Build-host security | **Ansible** (role `sshd`) | key-only SSH hardening (password login closed, root SSH off) |
| Operator config | `host_vars/<machine>/main.yml` + `group_vars/builders/main.yml` | per-machine build variants; machine-wide operator overrides |

- **Control node** — where `make` runs. Needs `python`/`ansible-core` (pinned in
  `.tool-versions`), the `community.docker` collection, `openssl`, `sshpass`
  (bootstrap password probe only), `passlib`, and — only as a fallback — Keychain 3.
- **Build host** — a separate machine (by default) running Docker Engine,
  reachable over SSH as the configured identity, with the `docker` Python SDK
  importable by its interpreter plus the host-side feed tooling (`make`, a
  gawk-compatible `awk`, `perl` and `git`). It needs no compilers: the role
  checks the Docker CLI/daemon and SDK and probes GNU make/awk in preflight.

Keeping the toolchain in the image is what lets this project share a machine with
`openwrt-image-builder-iac`: neither project installs build packages into the
host, so one project's apt state cannot change the other's build output.

## Configuration scope

**One inventory host = one build machine.** Each machine builds one or more
**variants** — one `(ref, target, profile, kernel options, settings)` combination
each.

- `inventory/hosts.yml` — the `builders` group; one host per machine, each with its
  own `ansible_host`.
- `inventory/host_vars/<machine>/main.yml` — that machine's `build_variants` list
  (per-variant build config) and, next to it, `vault.yml` (per-machine connection
  secrets).
- `inventory/group_vars/all/main.yml` — the committed project-owned baseline for
  every machine: the connection-plugin defaults, the vault-password mappings and
  the per-machine connection vault path.
- `inventory/group_vars/builders/` — machine-wide operator overrides, local-only
  (e.g. `users`, `sshd`, `mirrors.docker_registry`).

Committed: `group_vars/all/main.yml`, `group_vars/all/router_requirements.yml`,
`host_vars/example/`, `inventory/custom/build-image/Dockerfile.example` and the
`group_vars/builders/*.example` templates; the real
`group_vars/builders/main.yml` and `vault*.yml` are local-only.

## Dependency model

- **`make install` is the dependency entry point** used by `lint` and the
  playbook targets (`build`, `info`, `bootstrap-accounts`, `deploy`, `dry-run`,
  `rotate`) through the internal `run-playbook` helpers; lightweight
  file/vault targets (`prep`, `edit`, `view`, `print`, `test`, `prune`) do not
  depend on it. In order it ensures: the toolchain (`ensure-toolchain`: python
  >= 3.8 + openssl), `ensure-sshpass`, `ensure-keychain`,
  `ensure-ansible-collections`, `ensure-passlib`. These are internal (`ensure-*`,
  no help entry) and fail loudly — no silent fallbacks.
- The **docker Python SDK is a build-host dependency**, not a control-node one.
  `install` does not install it; `roles/buildroot/tasks/preflight.yml` asserts
  it on the target with an actionable message.
- **`sshpass`** is installed with passwordless `apt-get`, else rootless into
  `~/.local/bin/sshpass`; if both fail, `install` exits non-zero. Auto-install is
  Debian-family only.
- **Keychain 3 is a fallback, never a prerequisite.** `install` only guarantees it
  *can* be installed (the pinned GitHub asset is SHA256-verified against
  `keychain.pin` then installed to `~/.local/bin`). Every SSH-consuming target
  runs through the shared `scripts/run-with-ssh-agent.sh` (driven by the
  `SSH_AGENT_*` variables): `agent-fallback` prepares the agent only when
  `agent-needed` finds a key whose permissions OpenSSH would refuse (e.g. `0777`
  on the WSL `/mnt/c` mount), loads the configured keys via
  `playbooks/ssh_agent_load.yml` (stdin escape hatch, gated by
  `AGENT_ALLOW_INSECURE=1` with a warning; a passphrase is not required;
  identities expire after `agent_key_lifetime`, default `8h`), and the runner
  retries once on
  a refused key. Correctly permissioned keys and password auth connect directly,
  with no agent.
- **The build image** is built on the build host from
  `roles/buildroot/files/Dockerfile` (copied to
  `~/.cache/openwrt-builder/image/Dockerfile`): `setup` rebuilds it when that
  file or `mirrors.apt` changes, under one stable tag
  (`cwbitz/openwrt-buildroot`). The
  recorded metadata names the tag and the Dockerfile digest, so an artifact
  identifies the exact environment without a manual version suffix. A variant that
  needs extra tools sets `source.build_image` and is built from the gitignored
  `inventory/custom/build-image/Dockerfile` (copy the committed `.example`).

## Connection identity and host bootstrap

The `iac` identity keeps `become: false` on purpose: `build`/`info` run as the
unprivileged builder user (Docker group access only), and a `true` value would
force root for those plays (the `ansible_become` variable outranks the play-level
`become: false`), producing root-owned source trees. The bootstrap play does not
use that field for escalation — it injects `bootstrap_conn.become`, computed as
“identity != root”.

Normal runs (`build`/`info`) connect as the `iac` automation account; only
`make bootstrap-accounts` probes. The `users` identity contract in
`group_vars/builders/main.yml` supplies the per-account settings and SSH key
paths, while `group_vars/all/main.yml` resolves the connection vars
(`ansible_user`, `ansible_password`, `ansible_ssh_private_key_file`,
`ansible_become`) from the shared vault and those knobs for every machine.

`make bootstrap-accounts` (once per machine):

1. **Probes** `iac → root → admin` over SSH on every machine (or only the
   machines selected by `HOST=…`) and uses the first identity that
   works on each. The probe runs on the selected builder hosts with
   `connection: local`, so the limit applies to the probe itself.
2. **Creates/repairs** the least-privilege `iac` automation account (fixed
   uid/gid, NOPASSWD sudo, and the `docker` group when present) when that is not
   the probed identity; when it already is `iac`, it only applies the optional
   pubkey/sudo state. This self-heals a deleted/rotated credential.
3. **Sets credentials**: a supplied public key
   (`users.<id>.ssh.public_key`, a control-node path) authorizes key auth. The
   `users` role requires both `users.iac.ssh.public_key` and
   `users.iac.ssh.private_key` paths and non-empty
   `vault_user_iac_pam_password` and `vault_user_root_pam_password` values; it
   also validates optional `gui.login`/`gui.privileges` and `api.access` blocks
   (API access asserts `vault_api_key`/`vault_api_secret`). It optionally
   provisions the human `admin` account when `users.admin.username` is set; the
   admin fallback needs `users.admin.ssh.private_key` (or password auth) and
   `vault_user_admin_pam_password` for password sudo.
4. **Grants sudo**: NOPASSWD for the automation account, password sudo for the
   human admin. `roles/users` creates ordinary accounts with
   `update_password: on_create`; `bootstrap.yml` preserves an existing admin
   hash's salt/rounds (5000 default) and uses compare-before-write (`update_password:
   always` on its own task), refusing a divergent vault value instead of
   rotating the other project's password.

## Secrets model

- **Connection credentials** are per machine and live in that machine's vault
  `inventory/host_vars/<machine>/vault.yml`; the account name and the key paths
  are non-secret and live in `inventory/group_vars/builders/main.yml`.
- **No firmware secrets are baked into the image**: the WAN (PPPoE/DHCP) and root
  passwords are set after first boot; there is no per-machine firmware vault (see
  [configuration](configuration.md)).
- The vault password file lives outside the repo
  (`~/.config/projects/openwrt-source-builder-iac/ansible_vault_password`),
  auto-generated by the first target that needs it; `make prep` scaffolds an
  encrypted `vault.yml` (mode 0600), `make edit` encrypts a legacy plaintext
  vault before editing, and any file rewritten by `bootstrap-accounts` is always
  encrypted.
- SSH prefers a key (explicit path or agent) then the password, capped at one
  prompt. The private key is never stored in the vault — only its path.
- **The built image carries the secrets it was built with** — treat fetched
  artifacts as sensitive. `inventory/custom/` is tracked, so never put a
  `administration.root_password` or any credential in it.

## Variant isolation

The inventory host is the machine, so the role appends the variant name to form a
**build id** (`<machine>-<variant>`). Scratch paths use it; the control-node copy
uses the artifact id (see below):

| Path | Purpose |
|------|---------|
| `~/.cache/openwrt-builder/source/<target>-<ref>-<kernel-sha1>` | cached source tree (shared by variants with the same tuple) |
| `~/.cache/openwrt-builder/dl` / `ccache` / `image` | shared download cache, compiler cache and build-image context |
| `~/.cache/openwrt-builder/work/<machine>-<variant>` | per-build scratch (build script, rendered overlay), removed after the build |
| `<repo>/artifacts/<artifact_id>/targets/...` | control-node artifact copy (`<artifact_id>` includes a digest of the variant inputs) |
| `<repo>/artifacts/<artifact_id>/build-info/` | resolved commit, feeds, final `.config` |
| `openwrt-src-<machine>-<variant>` | build container name |

The **artifact id** — `<machine>-<variant>-sourcebuilder-<target>-<ref>-<digest>` — names the
control-node copy, so the folder says which backend, target and pinned ref built it
and stays distinguishable from another IaC project's output for the same machine
and variant.

The **cache key** is `<target>-<ref>-<sha1(kernel options)[0:8]>`: two variants
that differ only in kernel options do not share a tree, because a different
kernel configuration forces a full kernel + kmod rebuild anyway.

`make build` runs machines in parallel (Ansible forks) and a machine's variants
sequentially. The scratch `work/` directory is removed after every build (success
or failure), so two variants never share overlay state; the source tree, `dl/`
and `ccache/` are shared on purpose.
