# Compile and install from source

The default 8-bit build installs six kernel modules, including `xt_ids.ko` and
`nft_regex.ko`, and automatically builds/installs the IDS userspace extension.
Use a C toolchain, matching kernel headers, xtables development headers, and
pkg-config. On Debian/Ubuntu:

```sh
sudo apt-get install build-essential linux-headers-$(uname -r) libxtables-dev pkg-config git
git clone https://github.com/smcho-kr/kpcre.git
cd kpcre
make CODE_WIDTH=8 modules
sudo make CODE_WIDTH=8 modules_install
```

Use `make clean` before rebuilding after kernel or library ABI changes. Normal
installation does not load modules or create firewall rules. Exercise runtime
changes in an isolated VM before deployment. Review the
[JIT requirements](https://github.com/smcho-kr/kpcre/blob/master/docs/kernel-jit-executable-memory.md)
for stock-kernel compatibility, Kprobes, lockdown, IBT/CFI, and module signing.

## iptables text search and IDS

Load the intended engine after installation:

```sh
sudo modprobe ts_pcre
# Or, for the separate connection-aware match:
sudo modprobe xt_ids window_packets=4
```

`-m string --algo pcre` and `-m string --algo regex` retain their existing
interfaces. The separate IDS match uses `-m ids --regex PATTERN`, with
`window_packets=1..8` and default 2. See the
[IDS module guide](https://github.com/smcho-kr/kpcre/wiki/IDS-Module-Guide)
for rule placement, configuration, and limits. Inspection failures can drop
packets even with a LOG target.

## Native nftables

Build the regex-enabled native command explicitly:

```sh
make nft_userspace
```

The build reports the executable's location. Use that command for every rule
operation involving the native regex expression. Kernel/DKMS installation does
not replace the system `nft` command or shared libraries. Explicit command
replacement uses the supplied verified backup/restore procedure.

The native module supports TCP `window_packets=1..8` with default 1. UDP remains
per-datagram. Native and IDS configuration/state are independent. See the
[native nftables guide](https://github.com/smcho-kr/kpcre/wiki/Native-nftables-Regex)
for frontend dependencies, installation, examples, and failure behavior.

For automatic kernel-update installation, follow the
[DKMS installation guide](https://github.com/smcho-kr/kpcre/wiki/Step-by-step-installation-guide).
