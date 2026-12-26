<div align="center">

# OpenWrt Source Builder IaC

Build customized OpenWrt firmware from source, declaratively.

One inventory host = one build machine; one variant = one pinned source build.

[![License](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)

</div>

Ansible IaC that compiles **OpenWrt from source** on a build host: pinned git ref,
feeds, kernel options (BTF/ftrace and friends), packages, first-boot overlay and
output artifacts — all declared in inventory, built by the `deploy` flow.

The build host needs Docker plus a small host-side set for `scripts/feeds`
(`make`, `perl`, `git` and a gawk-compatible `awk`): the buildroot toolchain
itself lives in a pinned image (`roles/buildroot/files/Dockerfile`), so the host
stays clean and can be shared with `openwrt-image-builder-iac` (the ImageBuilder
project) without the two contaminating each other.

## Why source instead of ImageBuilder

The official ImageBuilder repacks prebuilt binaries: it can add packages and
files, but it **cannot change the kernel configuration**. Building from source is
the only way to get things like `CONFIG_KERNEL_DEBUG_INFO_BTF` or
`CONFIG_KERNEL_DYNAMIC_FTRACE` into the image.

Two consequences to know before you switch:

- **Time and space**: a first full build takes tens of minutes and ~30 GB; the
  incremental `make image` step after that is minutes.
- **No official kernel modules after flashing**: a custom kernel changes the
  module ABI, so `opkg install kmod-*` from the official release fails. Package
  the modules you need into the image instead.

## Quick Start

Run `make help` for the public target list. A minimal first build:

```bash
make install                 # pinned toolchain, collections and control-node dependencies
make prep HOST=builder-1 IP=203.0.113.50
$EDITOR inventory/host_vars/builder-1/main.yml   # real source.ref/target/profile
make edit HOST=builder-1     # the machine's connection vault
make dry-run HOST=builder-1  # validate inventory, knobs and reachability
make deploy                  # create the iac account, then build every variant
```

Artifacts land in `artifacts/<artifact_id>/targets/<target>/<subtarget>/` plus
`artifacts/<artifact_id>/build-info/` (resolved commit, feeds commits, the final
`.config`, and a hash of it), where `<artifact_id>` is
`<machine>-<variant>-sourcebuilder-<target>-<ref>-<digest>`.

## Makefile Targets

Run `make help` for the public target list (below). Internal and stage targets
are hidden from `make help` and documented in [`AGENTS.md`](AGENTS.md) /
[`docs/runbooks.md`](docs/runbooks.md).

| Target | What it does |
|--------|--------------|
| `make install` | Sole dependency entry point (toolchain, collections, sshpass, passlib, Keychain) |
| `make prep [HOST=…] IP=…` | Scaffold `inventory/hosts.yml`, the group vars and `host_vars/<machine>/`; `HOST` is implied when the inventory holds one machine |
| `make edit [HOST=…]` / `make view [HOST=…]` | Edit a machine's connection vault (keys sorted on save), or print one/all vaults; a single machine is implied when `HOST` is omitted |
| `make rotate [SECRET...] HOST=<machine>` | Policy-driven rotation (`rotate_policy.yml`); all current keys are `rotate: never`, so it refuses until a key is explicitly made eligible |
| `make set <VAULT>... HOST=<machine>` | Replace eligible vault secrets from a hidden prompt, back up and atomically write the vault, then apply; keys declared `set: manual` (including persistent state) are refused |
| `make deploy` | Create the `iac` account, then build every variant (`HOST=<machine>` or `HOST=a,b` narrows the machines, `TAGS=<tags>` the task slices; `FORCE=1` after a host rebuild) |
| `make info` | Query the pinned ref, target and profile list without building |
| `make prune [PURGE=1]` | Prune this project's builder caches (work + ccache; `PURGE=1` also drops source trees, `dl/` and `image/`; `HOST=<machine>` or `HOST=a,b` limits it) |
| `make dry-run` | Validate inventory, knobs and build-host reachability without building (`HOST=<machine>`) |
| `make print [HOST=<machine>]` | Print one machine's variables, including decrypted vault values |
| `make help` | Show the public target list |

Internal targets `make lint` (syntax check, `ansible-lint`, `yamllint`,
`shellcheck`, knob audit, policy/privacy/script-mode checks, `gitleaks`) and
`make test` (helper unit suite) run the same checks as CI and are hidden from
`make help`.

## Layout

```
inventory/            hosts, shared vars (router_requirements.yml), per-machine build_variants, knob schema
playbooks/            build / info / bootstrap / validate_knobs / host_keys / cleanup
roles/buildroot/      the source backend: preflight, tree+feeds, config, overlay,
                      container build, artifact fetch, metadata, info
roles/helpers/        vault read/write/generate helpers
roles/users/          account/key/sudo identity contract (root/iac/admin, gui/api)
roles/sshd/           key-only SSH hardening (applied by make deploy, tag sshd)
scripts/              control-node helpers (agent runner, audit, privacy, vault sort)
```

## Sharing a machine with openwrt-image-builder-iac

Both projects may manage the same build host. The system layer (the `iac`
account and its sudoers file, the human `admin` account, SSH keys, sshd hardening
and Docker `daemon.json`) converges on identical desired state, so the same knobs
may be enabled in both: the second run re-derives the same values and reports no
change. A diverging admin password fails loudly instead of rotating the other
project's password; keep the sshd policy knobs identical on both projects.
Beyond the shared system-layer files, this project writes below
`~/.cache/openwrt-builder` (`source/`, `dl/`, `ccache/`, shared `work/`) plus
the control node's `artifacts/`.

## Docs

- [Architecture](docs/architecture.md) — components, configuration scope, dependency and secrets model, variant isolation.
- [Configuration](docs/configuration.md) — inventory layout, variant schema, the `source` block, packages, modules, build resources.
- [Build pipeline](docs/build-pipeline.md) — what a source build does, step by step, and what the artifacts contain.
- [Runbooks](docs/runbooks.md) — first-time setup, builds, caches, troubleshooting, manual verification.
- [AGENTS.md](AGENTS.md) — conventions, gotchas, testing.
