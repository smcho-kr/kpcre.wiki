# Step-by-step installation guide

This guide installs the current default 8-bit KPCRE package through DKMS,
including `libc.ko`, `libpcre2-8.ko`, `ts_pcre.ko`, `ts_regex.ko`, `xt_ids.ko`, `nft_regex.ko`, and
the iptables userspace extension `libxt_ids.so`. The extension is installed
automatically; no separate userspace installation command is needed.

Perform initial installation and execution in a disposable VM. Module loading
and firewall rules affect the running guest. Existing runtime validation covers
`7.0.0-38-generic`, x86-64, with iptables-legacy/ip6tables-legacy 1.8.11.

## 1. Install prerequisites

Install DKMS, Git, a C toolchain, matching kernel headers, xtables development
headers, pkg-config, and iptables. DKMS alone does not guarantee that all of
these dependencies are present.

On Debian, Ubuntu, or Linux Mint:

```sh
sudo apt-get install dkms git build-essential linux-headers-$(uname -r) libxtables-dev pkg-config iptables
```

On Fedora use the distribution's `dkms` package; on CentOS/RHEL this may require
EPEL. On Arch Linux use `dkms`. In each case also install the matching kernel
headers/development package, xtables headers, pkg-config implementation, and C
toolchain. Package names vary by distribution.

`xt_ids` requires 8-bit PCRE2 JIT, conntrack, and IPv4/IPv6 xtables filter support.
Review the [JIT kernel requirements](https://github.com/smcho-kr/kpcre/blob/master/docs/kernel-jit-executable-memory.md),
including x86-64/Kprobes, lockdown, IBT/CFI restrictions, and module signing policy.
Unsupported JIT configurations reject IDS rule insertion. The native nftables extension has separate frontend requirements described
below. iptables-nft compatibility for the IDS extension remains unvalidated.

## 2. Register a fresh source tree

```sh
git clone https://github.com/smcho-kr/kpcre.git
sudo cp -a kpcre /usr/src/kpcre-1.0.0
sudo dkms add -m kpcre -v 1.0.0
```

These commands assume `/usr/src/kpcre-1.0.0` and that DKMS registration do not
already exist. For an existing installation, inspect `dkms status` and update
its registered source deliberately rather than nesting a new copy or overwriting
it blindly. Keep the registered source available for future kernel updates.

## 3. Build and install everything

```sh
sudo dkms build -m kpcre -v 1.0.0
sudo dkms install -m kpcre -v 1.0.0
dkms status
```

DKMS builds the six kernel modules using `make kernel_modules`. Before copying
them into the kernel's module tree, the executable `PRE_INSTALL` hook runs
`make -B CODE_WIDTH=8 userspace_install` in the registered source tree. This builds
`libxt_ids.so` and installs it into the xtables plugin directory returned by
`pkg-config --variable=xtlibdir xtables`.

The same hook runs during DKMS kernel-update autoinstall and refreshes the
plugin against the current libxtables headers even if an older `.so` exists.
Keep the compiler,
xtables headers, pkg-config, and source available after installation. A missing
plugin directory or compiler failure returns an error; DKMS normally aborts
before installing the kernel modules. Do not bypass a hook failure with `--force`.

If directory discovery is unavailable, repair the xtables development/pkg-config
installation, or provide an absolute directory for a deliberate manual invocation:

```sh
sudo env XTABLES_LIBDIR=/usr/lib/x86_64-linux-gnu/xtables dkms install -m kpcre -v 1.0.0
```

The example path matches the tested distribution; use the intended iptables
binary's directory. An environment-only override must also be available to
future autoinstall invocations. Prefer working pkg-config discovery for unattended
updates. Already installed DKMS versions are skipped by default; inspect their
status before deciding to reinstall.

The plugin is shared across kernels and remains installed when one kernel's
DKMS modules are removed. A later kernel-module installation failure does not
roll back a plugin already installed by the hook.

## Native nftables frontend and optional TCP windows

The sixth kernel module, `nft_regex.ko`, is included in normal builds and DKMS.
The patched native command is built explicitly:

```sh
make nft_userspace
make nft_userspace_check
make nft_check
```

Run these from the repository source root with the extra development packages
listed in the [native nftables guide](https://github.com/smcho-kr/kpcre/wiki/Native-nftables-Regex#build-the-native-nft-frontend).
The build reports the generated executable's location. Normal installation and DKMS
never replace `/usr/sbin/nft` or its shared libraries; explicit command installation
uses the supplied verified backup/restore scripts. The patches are pinned to
nftables 1.1.6 and libnftnl 1.3.1.

Native TCP inspection defaults to `window_packets=1`; set
`options nft_regex window_packets=4` in `/etc/modprobe.d/kpcre-nft-regex.conf`
to enable a four-payload window on the next load. Supported N is 1–8. UDP stays
per-datagram, native settings are independent from `xt_ids`, and changing a loaded
module requires removing its rules before reloading. At N>1, use filter paths
INPUT/FORWARD/OUTPUT after conntrack. Inspection failures drop packets regardless
of the following verdict. See the [native usage guide](https://github.com/smcho-kr/kpcre/wiki/Native-nftables-Regex)
for matching behavior and operating limits.

## 4. Configure and load the IDS module

Installation does not load modules or add firewall rules. For a freshly loaded
module in the test VM:

```sh
sudo modprobe xt_ids window_packets=4
cat /sys/module/xt_ids/parameters/window_packets
modinfo xt_ids
```

`window_packets` accepts 1–8 and defaults to 2. With 4, the search window grows
to `1+2+3+4`, then slides to `2+3+4+5`. ACK-only packets and exact retransmissions
of the last cached payload do not advance it. Larger N increases copying,
search work, and retained memory.

For persistent settings, put this line in `/etc/modprobe.d/kpcre-ids.conf`:

```conf
options xt_ids window_packets=4
```

It takes effect on the next load. To change a loaded module, remove every IDS
rule from IPv4 and IPv6, unload `xt_ids`, reload with the desired parameters,
and restore the intended rules. Reloading clears cached history.

## 5. Confirm the userspace extension and read the usage guide

Inside the test VM:

```sh
iptables-legacy -p tcp -m ids --help
ip6tables-legacy -p tcp -m ids --help
```

Use raw patterns such as `--regex '(?i)example'`, without `/.../` delimiters.
See the [IDS Module Guide](https://github.com/smcho-kr/kpcre/wiki/IDS-Module-Guide)
for rule placement, parameters, examples, and validation.

**Inspection failures drop packets even with a LOG target.** Payload size/flow
limits, missing conntrack state, allocations, and JIT limits can trigger this.
The module joins at most N observed, sequence-adjacent TCP payloads; gaps and
overlaps restart the window. It does not implement complete TCP reassembly or
inspect encrypted content. Existing `-m string --algo pcre` usage remains available.

## Direct Makefile alternative

For installation without DKMS, from the repository root with the same prerequisites:

```sh
make CODE_WIDTH=8 modules
sudo make CODE_WIDTH=8 modules_install
```

The first command builds all kernel modules and the plugin. The second builds
or refreshes and installs the plugin first, then installs the kernel modules.
Root traversal stops on errors. `make userspace_install` is available to repair
only the plugin, and `XTABLES_LIBDIR=/absolute/path` overrides directory discovery.

See [source installation](https://github.com/smcho-kr/kpcre/wiki/How-to-compile-and-install-from-the-source-codes)
and the [IDS module guide](https://github.com/smcho-kr/kpcre/wiki/IDS-Module-Guide)
for configuration and usage.
