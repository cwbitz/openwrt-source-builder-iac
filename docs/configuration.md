# Configuration

How the inventory is laid out, the per-variant build schema (including the
`source` block), module/package selection, network/system/statistics settings,
build resources, and where secrets live.

## Inventory model

One inventory host = one build **machine**; a machine's **variants** live in its
own `host_vars`.

| Location | Purpose |
|----------|---------|
| `inventory/hosts.yml` | the `builders` group: one host per machine, each with its `ansible_host` |
| `inventory/group_vars/all/main.yml` | committed project-owned baseline: the connection-plugin defaults, vault-password mappings and the per-machine vault path |
| `inventory/group_vars/builders/main.yml` | machine-wide operator overrides, local-only (e.g. `users`, `sshd`, `mirrors.docker_registry`) |
| `inventory/host_vars/<machine>/main.yml` | that machine's `build_variants` list, `is_test_host` and `source_min_free_gb` |
| `inventory/host_vars/<machine>/vault.yml` | that machine's connection secrets |
| `inventory/knob_schema.yml` | committed validation expression per top-level operator knob |

The committed files are `inventory/hosts.yml.example`, the project-owned baseline
`group_vars/all/main.yml`, `group_vars/all/router_requirements.yml`,
`inventory/custom/build-image/Dockerfile.example`, and the
`group_vars/builders/*.example` + `host_vars/example/` templates; the real files
are gitignored.

The identity contract in `group_vars/builders/main.yml` also accepts optional
`gui.login`/`gui.privileges` and `api.access` blocks on an identity (following
the canonical `users` schema); enabling `users.iac.api.access` requires non-empty
`vault_api_key` and `vault_api_secret`, and admin GUI auth may use
`vault_user_admin_gui_password` (falling back to the admin PAM password in
`group_vars/all/main.yml`).

## Knob validation

`inventory/knob_schema.yml` declares one validation expression per top-level
operator knob, and `playbooks/validate_knobs.yml` asserts every value against it
plus the structure of each `build_variants` entry (including the nested `source`,
`network`, `system`, `statistics` and `administration` blocks). `make lint` and
`make build` run it before any change, so a malformed knob fails with its name and
the received value instead of midway through a build. The schema must cover every
top-level key of the union of `inventory/host_vars/example/main.yml` and
`inventory/group_vars/builders/main.yml.example`; the play fails when they drift
apart.

The variant checks also reject unknown keys inside a block, duplicate variant
names, and any remaining example placeholder (`<release-tag-or-commit>`,
`<target>/<subtarget>`, `<profile>`).

## Variant schema

Each entry in a machine's `build_variants` list describes one build. `name` and
the `source` block's `ref`, `target` and `profile` are required; every other key
is optional and falls back to the role default.

| Key | Meaning |
|-----|---------|
| `name` | Variant name; forms the build id `<machine>-<variant>` |
| `role` | `router`, `ap` or `generic` (default `generic`); `router` merges `inventory/group_vars/all/router_requirements.yml` |
| `source` | **[REQUIRED]** the source build block (see below) |
| `source.profile` | **[REQUIRED]** device profile from the target image definitions under `target/linux/<target>/` (`make info` lists them) |
| `packages` | Exact package list; a `-pkg` entry removes the package from the image (see [Packages](#packages)) |
| `custom_overlay` | Control-node directory copied over the image rootfs after modules (see [Custom overlay](#custom-overlay)) |
| `network` | LAN first-boot configuration (see [Network](#network)) |
| `system` / `statistics` / `administration` | Module mappings; listing any field enables the module (see [Modules](#modules)) |
| `disable-ipv6` | Boolean flag; `true` disables IPv6, RA, and DHCPv6 on LAN/WAN |
| `extra_firmware_name` | Tag inserted into the output filename after the version (keep it distinct per variant) |
| `disabled_services` | Space-separated init.d service names, disabled by the overlay at first boot |
| `rootfs_partsize` | Root filesystem partition size in MB, 64–32768 (empty ⇒ target default) |

No firmware secrets are baked into the image: set the WAN (PPPoE/DHCP) and the
root password after first boot.

## Source block

```yaml
source:
  ref: v25.12.6
  target: mediatek/filogic
  profile: glinet_gl-mt6000
  repo_url: https://git.openwrt.org/openwrt/openwrt.git
  feeds: []
  update: false
  jobs: ""
  clean: false
  ccache: true
  kernel:
    - CONFIG_KERNEL_DEBUG_INFO=y
    - CONFIG_KERNEL_DEBUG_INFO_BTF=y
    - CONFIG_KERNEL_DEBUG_INFO_REDUCED=n
  config:
    - CONFIG_LUCI_LANG_zh_Hans=y
```

| Key | Default | Meaning |
|-----|---------|---------|
| `ref` | — | **[REQUIRED]** tag, branch or commit-ish; pin a tag for a reproducible build |
| `target` | — | **[REQUIRED]** `<target>/<subtarget>`, e.g. `mediatek/filogic`, `x86/64` |
| `profile` | — | **[REQUIRED]** device profile of that target, e.g. `glinet_gl-mt6000`, `generic` |
| `repo_url` | `https://git.openwrt.org/openwrt/openwrt.git` | Upstream (or mirror) repository |
| `feeds` | `[]` | Extra feed lines appended to the tree's `feeds.conf` (one line per entry, same syntax as `feeds.conf.default`); pin the commit with `^<sha>` |
| `update` | `false` | Run `feeds update -a` before building; the tree still fetches the ref |
| `jobs` | `""` | Parallel make jobs; empty ⇒ `min(vCPU, RAM-GB / 2)` from the RAM the guest reports — a ballooned VM shrinks it, so pin it on a build host |
| `clean` | `false` | Run `make clean` before the build (keeps `dl/` and `ccache/`) |
| `ccache` | `true` | Share the `ccache/` directory across builds; writes `CONFIG_DEVEL=y` + `CONFIG_CCACHE=y` + `CONFIG_CCACHE_DIR="/ccache"` (the symbol is only visible with the developer options) |
| `kernel` | `[]` | Extra kernel options merged into `.config`; every entry must be `CONFIG_<NAME>=y\|m\|n` (`=n` is asserted as the `# … is not set` line kconfig writes back) |
| `config` | `[]` | Non-kernel kconfig switches merged into `.config`, asserted the same way. Use it for symbols a package cannot select — the LuCI translations are invisible in kconfig and hang off the language switch (`CONFIG_LUCI_LANG_zh_Hans=y`), not a package name |

### Extra feeds

A package that lives outside the tree's default feeds needs its feed declared in
`source.feeds`:

```yaml
source:
  feeds:
    - "src-git example https://example.com/openwrt-feed.git^<commit>"
```

The role renders `feeds.conf` from the checked-out tree's `feeds.conf.default`
plus these lines, so the base feeds stay unchanged and the extra feed is pinned
to the same commit on every run. Use the regular `feeds.conf` syntax (`src-git`,
`src-svn`, `src-cp`, `src-link`); pin a git feed with `^<commit>`. The feed's
packages then behave like any other package: list them in `packages` and the
build asserts they survive `defconfig` and appear in the image's `.manifest`.
`build-info/source.json` records both the declared feed lines and the resolved
feed commits.

An extra feed is a source feed: its packages are compiled into the image, but
there is no binary repository for it on `downloads.openwrt.org`.
`include/feeds.mk` still writes a `<feed>/packages.adb` line for every enabled
`CONFIG_FEED_<name>`, which then 404s on first `apk update`. The role therefore
writes `CONFIG_FEED_<name>=m` into `.config` for every `source.feeds` entry, so
the generated line is commented out. The packages are still built and installed;
only the unusable repository line is disabled. The build asserts the generated
switch survives `defconfig`, so a feed cannot silently ship a broken repository
again.

Do not add a `CONFIG_FEED_<name>` entry for a declared feed to `source.config`:
the role already derives it. If one is present, the explicit value wins and the
derived `=m` is skipped, which keeps a deliberate override working without a
duplicate `.config` line. Keep `=m` for a source-only feed; use `=y` only when
that feed publishes a matching binary repository.

A source tree is cached per `(target, ref, kernel options)`, not per feed set, so
a tree that has already been used with another feed set keeps any feed checkouts
that are no longer declared. That is harmless (only the packages listed in
`packages` are enabled), and `make prune PURGE=1` removes the tree.

### The build environment and extra tooling

The build runs in one image, built on the machine from
`roles/buildroot/files/Dockerfile` and referenced as `cwbitz/openwrt-buildroot`
(no official OpenWrt source-build image exists: `openwrt/rootfs`,
`openwrt/imagebuilder` and `openwrt/sdk` are different things). The reference is
stable (`:latest`): the role re-tags it whenever that Dockerfile changes, and
`build-info/source.json` records the Dockerfile digest beside it, so an artifact
still identifies the exact environment.

The same image build's `apt-get` follows the per-machine `mirrors.apt` knob
(Debian suite root, e.g. `https://mirrors.tuna.tsinghua.edu.cn/debian`): the role
passes it to the Dockerfile's `APT_MIRROR` build argument, which rewrites the
image's Debian sources before installing the toolchain, and rebuilds the image
when the value changes. The slim base image has no CA bundle, so an `https`
mirror is requested over plain `http` (package indexes stay GPG-verified) and
the derived-image builds inherit the rewritten sources. `source.json` records the
mirror next to the digest. The bootstrap uses the same knob for the host's own
APT sources (backed up once as `*.bak.bootstrap` and rendered to
`/etc/apt/sources.list.d/openwrt-source-builder-mirror.list`); empty keeps the
image's sources in both places.

A variant that needs different tools sets `source.build_image`, so one machine
can build `main` on a Java-capable image and `ap` on the default one:

| `source.build_image` | `inventory/custom/build-image/Dockerfile` | Behaviour |
|---|---|---|
| empty | — | build `cwbitz/openwrt-buildroot` from the role Dockerfile |
| set | present | build that image on the machine from the local Dockerfile, rebuilt when it changes |
| set | absent | use the reference as-is: the local image if present, otherwise pull it |

The optional machine-local definition is `inventory/custom/build-image/Dockerfile`
(copy the committed `Dockerfile.example`) and is layered on the project image:

```dockerfile
# inventory/custom/build-image/Dockerfile
FROM cwbitz/openwrt-buildroot
RUN apt-get update && apt-get install -y --no-install-recommends openjdk-21-jdk-headless \
 && rm -rf /var/lib/apt/lists/*
```

```yaml
    source:
      build_image: "myorg/openwrt-buildroot-java"
```

Nothing else to run: `make build` builds the derived image before the variant and
records the reference plus the project Dockerfile digest in `source.json`.

### Pinning and the cache key

The tree is cached per `(target, ref, kernel options)`:
`~/.cache/openwrt-builder/source/<target>-<ref>-<sha1(kernel options)[0:8]>`. Two
variants that differ only in kernel options therefore get separate trees, because
a different kernel configuration forces a full kernel + kmod rebuild anyway. A
kernel-option change is a cache miss by design; a `ref` move is too.

`ref` accepts a tag, branch or commit. The role fetches it shallow first and falls
back to a full ref fetch, then to a whole-history fetch, for servers or commit
data that shallow fetch cannot serve; the resolved commit is checked out detached
and recorded in `artifacts/<artifact_id>/build-info/source.json`.

### Kernel options

`source.kernel` entries are merged into `.config` before `make defconfig`, then
asserted twice:

1. right after `defconfig` — a value the dependency graph dropped fails the build
   instead of silently shipping a kernel without it;
2. after the build — the generated kernel `.config` must carry
   `CONFIG_<name without CONFIG_KERNEL_>`; when BTF was requested, `vmlinux` must
   actually have a `.BTF` section.

`=n` is a real value: kconfig writes it back as `# CONFIG_<name> is not set`, and
that is the line both assertions look for. It matters for BTF, whose
`KERNEL_DEBUG_INFO_BTF` depends on `!KERNEL_DEBUG_INFO_REDUCED`, while
`KERNEL_DEBUG_INFO_REDUCED` defaults to `y` — a BTF variant therefore has to ask
for `CONFIG_KERNEL_DEBUG_INFO_REDUCED=n` as well.

`make defconfig` runs serially: the prerequisite checks it triggers share one
`$(TMP_DIR)`, so parallel jobs report the host compilers and tools as broken. The
first run on a fresh tree can still fail its aggregated prerequisite report
spuriously, so the build retries `defconfig` once and fails only if both attempts
fail.

This is the reason to build from source: the official ImageBuilder cannot change
the kernel configuration at all. A custom kernel changes the module ABI, so
`opkg install kmod-*` from the official release will not match the image; package
the modules you need instead.

## Modules

A module is enabled by listing any of its fields. Omitting the block, or leaving
an empty mapping such as `system: {}`, keeps the module disabled. Unknown keys
inside a module mapping are rejected by `make lint` / `make build`, so a typo
cannot silently disable a module. `disable-ipv6` is a plain boolean flag. A module
contributes first-boot overlay files; packages are explicit in `packages` unless
the module manages them (`statistics` does).

| Module | Description | Variant keys |
|--------|-------------|--------------|
| `system` | Hostname, timezone, and zonename | `hostname`, `timezone`, `zonename` |
| `disable-ipv6` | Disable IPv6, RA, and DHCPv6 on LAN/WAN | `true` / `false` |
| `statistics` | collectd + LuCI statistics configuration | `interfaces`, `sensors`, `irq`, `rrd_timespans` |
| `administration` | Initial root password, SSH listen interface/port | `root_password`, `ssh.interface`, `ssh.port` |

`network` is **not** a module: when a variant's `network` block is non-empty,
the role renders it with the same presence-based rule.

## Packages

`packages` is the operator's list written into the build configuration. Prefix a
name with `-` to remove it from the image (for example `-dnsmasq` +
`dnsmasq-full`); the role writes it as `# CONFIG_PACKAGE_<name> is not set`. A
source tree has no ImageBuilder `PACKAGES="-pkg"` syntax, so the explicit negative
is the mechanism, and after the build the role asserts the package is absent from
the target's `.manifest`. Duplicate entries are deduplicated; adding and removing
the same package is a hard error. Every requested package is also asserted to
still be `=y` right after `make defconfig`: a package whose definition is missing
from the scanned tree (typically a feed that is not installed) is dropped without
a message, so the build fails instead of producing an image without it.

The `statistics` module owns its packages: it removes any `luci-app-statistics` /
`collectd-mod-*` entries from this list and adds the set matching the enabled
features. Listing them here is harmless.

### Router prerequisites

A variant with `role: router` merges the committed
`inventory/group_vars/all/router_requirements.yml` into the package list before
the source build writes the kconfig: Python, the Ansible transfer/TLS packages,
firewall4 (with the `nftables-json` userland), PPPoE, dnsmasq-full, wpad, LuCI
and the kmods the router slices (SQM, honk, openNDS) need. The file is the single
source of truth; do not repeat those entries per variant. A router variant may
still remove a package explicitly, but removing a required one fails the
conflict check.

The merged entries are covered by the existing build checks: every requested
package is asserted to survive `make defconfig` and to appear in the final
`.manifest`. List concrete package names: the manifest records the installed
provider, so a virtual name such as `nftables` (provided by `nftables-json`)
cannot be verified. A non-router variant (`ap`, `generic`) does not inherit the
list.

The example's `main` variant is a router and only lists its own additions; the
shared set lives in the requirements file. Keep this list identical to the
`openwrt-image-builder-iac` copy: both projects build the same router image, and
the two repositories cannot read each other in CI.

Translations are not a package entry: LuCI's per-language `luci-i18n-*` packages
have no prompt in kconfig, so `CONFIG_PACKAGE_luci-i18n-base-zh-cn=y` is ignored
and `defconfig` writes it back as `# … is not set`. Select the language with
`source.config` instead (`CONFIG_LUCI_LANG_zh_Hans=y`); every translation whose
parent package is in the image is then enabled by default.

To resize a rootfs on the device, include `e2fsprogs` (`resize2fs`), `parted`, and
`fdisk` in `packages`.

### Ansible management

To let Ansible manage the built router with Python-based modules, include these
packages (a `role: router` variant gets them from `router_requirements.yml`):

| Package | Purpose |
|---------|---------|
| `python3` | Full Python 3 + standard library (pulls `python3-light`, `python3-openssl`, `python3-urllib`, `python3-email`, `python3-logging`, `python3-ctypes`, ...) — the target interpreter for Ansible modules |
| `ca-bundle` | CA certificates for HTTPS/TLS verification (`get_url`, `uri`, feed downloads) |
| `openssh-sftp-server` | SFTP subsystem for Ansible's file transfer |
| `rsync` | `synchronize` module |

Optional, depending on the modules you use: `python3-cryptography` (crypto
modules), `git` (git module), `unzip`/`tar` (unarchive), `python3-pip` (pip
module). If flash is tight, `python3-light` plus the specific `python3-*`
subpackages (`python3-openssl`, `python3-urllib`, `python3-email`,
`python3-logging`) is a smaller alternative to the full `python3`.

`curl`, `vim-full`, `diffutils`, `bind-dig`, `nping`, `conntrack`, and `tcpdump`
are diagnostics; they are useful but not required by Ansible.

## Network

The `network` block configures LAN only; WAN (DHCP/PPPoE) is configured after
first boot.

```yaml
network:
  lan_ip: 192.0.2.1/24
  gateway: ""
  dns: []
  dhcp: true
```

| Key | Meaning |
|-----|---------|
| `lan_ip` | LAN static address (CIDR); empty ⇒ unchanged |
| `gateway` | LAN gateway; empty ⇒ unchanged (main router) |
| `dns` | LAN DNS list; empty ⇒ unchanged |
| `dhcp` | `false` disables the LAN DHCP server (AP/bypass); `true` leaves it on |

- **Main router**: set `lan_ip`, keep `gateway`/`dns` empty and `dhcp: true`.
- **AP / bypass router**: set `lan_ip`, `gateway`, `dns`, and `dhcp: false`.

## System

The `system` module sets the hostname, timezone, and zonename. The hostname
default is empty (keep the base image hostname); the timezone/zonename defaults
are `CST-8` / `Asia/Shanghai`.

```yaml
system:
  hostname: "openwrt-main"
  timezone: "CST-8"
  zonename: "Asia/Shanghai"
```

When the block is present, the module renders `etc/uci-defaults/91-system`. The
log levels (`conloglevel` / `cronloglevel`) are intentionally not part of the
build: they can be adjusted after boot.

## Statistics

The `statistics` module configures collectd/LuCI statistics; the collected
interfaces come from `interfaces`.

```yaml
statistics:
  interfaces: [br-lan, eth1]
  sensors: true
  irq: true
  rrd_timespans: [2hour, 1day, 1week, 1month, 1year]
```

| Key | Default | Meaning |
|-----|---------|---------|
| `interfaces` | `[]` | Interfaces collected by the interface plugin; empty disables it |
| `sensors` | `false` | Enable hardware sensors (`collectd-mod-sensors`) |
| `irq` | `false` | Enable IRQ statistics (`collectd-mod-irq`) |
| `rrd_timespans` | `[2hour, 1day, 1week, 1month, 1year]` | RRD history spans |

The `statistics` module installs its packages (and removes any duplicate
entries from `packages`): `luci-app-statistics` is always added, plus
`collectd-mod-sensors` when `sensors` is true and `collectd-mod-irq` when `irq`
is true.

RRD stands for **Round Robin Database**: a fixed-size circular time-series store
that RRDtool writes and LuCI graphs. RRD data writes to flash; enable it only if
you need the graphs.

## Custom overlay

For anything not covered by a module, set `custom_overlay` to a directory on the
control node. The role copies it over the image rootfs **after** the module
overlays, so it can add files or override module files:

```yaml
custom_overlay: "{{ inventory_dir }}/custom/{{ inventory_hostname }}/{{ build_variant.name }}"
```

Layout (per machine and variant; `inventory/custom/` is part of this repo, so
commit only desensitized files there):

```text
inventory/custom/<machine>/<variant>/
├── etc/uci-defaults/90-custom     # chmod +x; runs on first boot
└── etc/config/...                 # plain files copied verbatim
```

Example `etc/uci-defaults/90-custom`:

```sh
#!/bin/sh
uci set system.@system[0].hostname='custom-router'
uci set network.lan.domain='example.lan'
uci commit system
uci commit network
```

The role preserves file modes, so `chmod +x` the uci-defaults script. Use a
separate directory per variant when the values differ. Custom files may contain
secrets: `inventory/custom/` is tracked, so anything you put there is published
with the repository.

For a reusable feature, add a module to the role instead (`module_names` +
`files/overlay/<name>` or `templates/overlay/<name>`); `custom_overlay` is for
operator-specific one-offs.

## Administration

The `administration` module renders the LuCI Administration settings:

```yaml
administration:
  root_password: ""     # empty = keep the system default; setting it bakes a secret
  ssh:
    interface: ""       # empty = listen on all; e.g. "lan"
    port: ""            # empty = default 22; e.g. "22"
```

- `root_password`: optional **initial** root password; the first-boot script
  sets it once, and you change it after login. Setting it bakes that initial
  password into the image; leave it empty to keep the system default.
- `ssh.interface`: binds dropbear to that interface; empty keeps the system
  default.
- `ssh.port`: sets `dropbear.Port`; empty keeps the default (22).

## Build resources

| Knob | Default | Effect |
|------|---------|--------|
| `source_min_free_gb` | `25` | Preflight refuses to start below this much free space on the volume holding `~/.cache/openwrt-builder` |
| `source.jobs` | `""` | Parallel make jobs; empty derives `min(vCPU, RAM-GB / 2)` from the reported RAM (pin it when the build host balloons) |
| `source.ccache` | `true` | Shared compiler cache under `~/.cache/openwrt-builder/ccache` (`CONFIG_DEVEL=y` + `CONFIG_CCACHE=y` + `CONFIG_CCACHE_DIR`) |
| `source.clean` | `false` | `make clean` before the build (keeps `dl/` and `ccache/`) |
| `mirrors.apt` | `""` | Debian suite root (e.g. `https://example.com/debian`) rewritten into the build host's APT sources and passed to the build image's `apt-get`; empty keeps both defaults |
| `mirrors.docker_registry` | `[]` | Docker Hub pull-through mirrors written into the build host's `daemon.json` |

A first full source build takes tens of minutes and roughly 30 GB
(`build_dir` + `dl/` + `ccache/`); an incremental `make world` after that takes
minutes. `make prune PURGE=1` throws the source trees, `dl/` and `image/` away,
so the next build is full again.

`mirrors.apt` only covers the build host's and build image's own Debian packages;
a source build still downloads the firmware sources and `dl/` from the URLs the
tree itself configures. To mirror those, point `source.repo_url` at a mirror of
`openwrt/openwrt`.

## Host security (SSH hardening)

`roles/sshd` manages password login and root SSH through a drop-in under
`/etc/ssh/sshd_config.d/` — the running `sshd_config` is never edited. It runs
at the end of `make build` / `make deploy` (tag `sshd`).

| Knob | Default | Effect |
|------|---------|--------|
| `sshd.permit_root_login` | `"no"` | `no` disables root SSH; `prohibit-password` keeps root reachable by key |
| `sshd.password_authentication` | `false` | `true` keeps SSH password logins open |
| `sshd.kbd_interactive_authentication` | `false` | `true` keeps keyboard-interactive logins open |

When password login is closed, a key-only login must survive it: the `iac`
account's public key (`users.iac.ssh.public_key`) or, for a root-administered
host, root's key (`users.root.ssh.public_key`) with
`sshd.permit_root_login: prohibit-password`. The role verifies the effective
configuration (`sshd -T`), proves a key-only login from the control node and
rolls the drop-in back if either check fails.

## Firmware secrets

No firmware secrets are baked into the image. The WAN (PPPoE/DHCP) and root
passwords are set after first boot (or by a separate provisioning mechanism), so
the built artifact contains no credentials. There is no per-machine firmware
vault; connection credentials live in each machine's `host_vars/<machine>/vault.yml`. An
`administration.root_password` or a `custom_overlay` file is the exception the
operator chooses explicitly.

## Growth path

- **Another machine**: `make prep HOST=<machine> IP=<addr>` and list its
  variants in `host_vars/<machine>/main.yml`.
- **Another variant on a machine**: append an entry to `build_variants` in that
  machine's `main.yml`; no role change.
- **Another target/profile**: change `source.target` and `source.profile`;
  a different target starts from a fresh source tree by design.
- **A custom module**: add `roles/buildroot/files/overlay/<name>/...` (static)
  or `templates/overlay/<name>/...` (templated), add `<name>` to `module_names`
  (presence-based mapping) or `module_flags` (a plain boolean) in
  `roles/buildroot/vars/main.yml`, and expose its variant keys. Its packages
  stay explicit in `packages`.
