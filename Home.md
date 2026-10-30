# Practical iptables Examples with ts_pcre

[Native nftables regex](https://github.com/smcho-kr/kpcre/wiki/Native-nftables-Regex) — TCP/UDP payload matching, optional TCP windows, native frontend build, and backup-protected installation.

[IDS module: TCP patterns across configurable packet windows](https://github.com/smcho-kr/kpcre/wiki/IDS-Module-Guide) — installation, N-packet configuration, limits, and VM validation.

[Project overview and regex options](https://github.com/smcho-kr/kpcre/wiki/Project-Overview-and-Regex-Options) | [Installation guide](https://github.com/smcho-kr/kpcre/wiki/Step-by-step-installation-guide)

Use `ts_pcre.ko` with the iptables string match (`-m string --algo pcre`) to inspect packet bytes with Perl-compatible regular expressions. This cookbook covers common filtering and alerting tasks, from restricting a plaintext HTTP service to detecting suspicious requests. For HTTPS-facing services, see section 2.1 for a TLS-terminating reverse proxy and inspection of its separate plaintext backend connection.

**These are illustrative rules, not a complete firewall or a tested production ruleset.** Start with logging in an isolated VM, inspect false positives, and enable blocking only when the behavior is understood. No rules on this page have been executed against your system.

## 1. Prerequisites and pattern syntax

Build and install the modules for the running kernel using the [installation guide](https://github.com/smcho-kr/kpcre/wiki/Step-by-step-installation-guide). The PCRE2 library module and its dependencies must be available as well as `ts_pcre.ko`. Run the firewall commands below as root.

```sh
modprobe xt_string
modprobe ts_pcre
cat /sys/module/ts_pcre/parameters/jit
iptables --version
```

The normal iptables string extension passes the algorithm name to the kernel text-search subsystem; `pcre` is registered by this project, not a built-in upstream string algorithm. The running kernel needs the iptables string match and text-search support. Backend support varies: verify the actual rule insertion on your target system; a native nftables rule is not a drop-in replacement for these commands.

Patterns have the form `/regex/options`. For example:

```sh
iptables -I INPUT 1 -p tcp --dport 80 \
  -m string --algo pcre --string '/User-Agent:[ \t]*ExampleBot/i' \
  -j LOG --log-prefix 'PCRE demo: '
```

This is syntax only; remove this demo rule with the identical command using `-D INPUT` instead of `-I INPUT 1` before continuing.

- Use shell single quotes so the shell preserves regex backslashes. Do not add PHP-style string escaping.
- Escape a literal slash as `\/` inside the slash-delimited expression.
- Supported suffixes are `A` (anchored), `E` (dollar-end-only), `G` (ungreedy), `i` (case-insensitive), `m` (multiline), `s` (dot matches newlines), and `x` (extended). Use `i` rather than relying on `--icase` for this engine.
- The standard `xt_string` interface accepts at most **128 bytes** for the complete pattern, including delimiters and modifiers. Keep signatures short; split larger policies into separate rules.
- The scan includes packet headers, not just application payload. `--from` and `--to` are packet-byte offsets, not HTTP offsets. Do not assume a fixed TCP payload offset such as 40 bytes: IP/TCP options and IPv6 change it.
- Patterns are compiled when rules are installed. JIT is enabled by default in the current source, but compatibility depends on the kernel. See [the README JIT section](https://github.com/smcho-kr/kpcre#jit-on-distribution-kernels-linux-58-x86-64). If JIT is unsupported, remove all rules using this engine before reloading it with `modprobe -r ts_pcre` and `modprobe ts_pcre jit=0`. Do not assume silent fallback after a JIT compilation error.

## 2. Safe rule placement

Back up the existing IPv4 rules first. Use an out-of-band console when changing a remote firewall. Do not flush the ruleset or change default policies to try these examples.

```sh
iptables-save > iptables.before-kpcre.rules
iptables -N KPCRE_HTTP
iptables -I INPUT 1 -p tcp --dport 80 -j KPCRE_HTTP
```

Create this chain only once. Examples 2 through 7 append rules to it; choose the rules you actually want rather than blindly installing the whole page. An unmatched packet returns from the user-defined chain automatically and continues through the existing firewall. These examples do not add an ACCEPT rule, so your existing policy must still permit legitimate HTTP traffic.

The jump must precede broad ACCEPT rules, especially `ESTABLISHED,RELATED` accepts: HTTP data usually arrives after the connection has become established. Restrict the jump further by interface, destination IP, or source network when appropriate. Inserting it at position 1 is suitable for a controlled demonstration, but review your production chain ordering first. Keep applicable anti-spoofing rules, INVALID-state drops, and other mandatory cheap rejection rules ahead of regex inspection; place inspection before ACCEPT rules that would otherwise bypass it.

- `INPUT`: requests to a service on this machine.
- `OUTPUT`: traffic generated by this machine.
- `FORWARD`: traffic routed through a gateway, including many container/VM paths. For a gateway, use a carefully scoped FORWARD jump instead of INPUT, with your real interfaces/subnet and the destination port as seen after DNAT. Installing INPUT rules does not inspect transit traffic.

All commands below use IPv4 `iptables`. IPv6 requires corresponding `ip6tables` rules and verification of module/backend support; otherwise it can bypass the IPv4 policy.

### 2.1. Making HTTP signatures useful behind an HTTPS reverse proxy

Most modern public web applications use HTTPS. The HTTP examples below are useful only where an actual plaintext HTTP segment exists; installing a regex rule on incoming TCP port 443 does not decrypt TLS.

A practical deployment keeps HTTPS on the client side and inspects a separate HTTP connection to the backend:

```text
CLIENT -- HTTPS --> REVERSE PROXY (TLS endpoint) -- HTTP/1.x --> SERVER
                           |
                    iptables + ts_pcre
                    inspect the backend connection
```

**Apache HTTP Server can be the reverse proxy and HTTPS endpoint.** Enable `mod_ssl`, `mod_proxy`, and `mod_proxy_http` using your distribution's module-loading mechanism. A minimal illustrative virtual host is:

```apache
# Ensure Listen 443 is configured once, outside the virtual host.
<VirtualHost *:443>
    ServerName proxy.example.com
    SSLEngine on
    SSLCertificateFile "/path/to/fullchain.pem"
    SSLCertificateKeyFile "/path/to/privkey.pem"

    ProxyRequests Off
    ProxyPreserveHost On
    ProxyPass        "/" "http://192.0.2.10:8080/"
    ProxyPassReverse "/" "http://192.0.2.10:8080/"
</VirtualHost>
```

Replace the hostname, certificate paths, and documentation-only backend address with your own values. This is not a complete Apache/TLS hardening guide. The `http://` backend URL is intentional: Apache terminates client TLS and uses a new, plaintext HTTP connection to the server. `ProxyPassReverse` rewrites applicable backend redirect headers, and `ProxyRequests Off` avoids enabling forward-proxy service. Validate the Apache configuration before applying it; no service configuration is changed by this document.

**On the reverse-proxy host, locally generated backend requests traverse OUTPUT, not INPUT or FORWARD.** As an alternative to the INPUT setup in section 2, create the shared chain once and attach it to the specific backend connection:

```sh
BACKEND_IP=192.0.2.10
BACKEND_PORT=8080
iptables -N KPCRE_HTTP
iptables -I OUTPUT 1 -p tcp -d "$BACKEND_IP" --dport "$BACKEND_PORT" -j KPCRE_HTTP
```

Do not recreate `KPCRE_HTTP` if it already exists. If switching from the earlier INPUT setup, remove that INPUT jump if it is no longer needed. Append any of Examples 2 through 7 to this same chain without changing their regexes. Restricting the jump by backend address and port avoids running the regexes on unrelated outgoing traffic. Keep the rule-ordering precautions from section 2; this alternative adds no ACCEPT rule. For Example 1, use the corresponding scoped OUTPUT jump shown there after creating its IDS chain.

Other deployment details matter:

- Nginx and HAProxy can implement the same TLS-termination pattern. For open-source Varnish Cache, a common arrangement is `CLIENT -- HTTPS --> Hitch -- plaintext --> Varnish -- HTTP --> SERVER`. Hitch handles TLS; Varnish handles HTTP caching/proxying. Varnish Enterprise also has native TLS options. See [Varnish's TLS documentation](https://docs.varnish-software.com/book/operations/tls).
- Inspect actual plaintext **HTTP/1.x** bytes. Frontend HTTP/2 or HTTP/3 is acceptable if the proxy emits HTTP/1.x toward the inspected backend. TLS termination alone does not decode HTTP/2 header compression; Hitch, for example, forwards the negotiated application protocol rather than translating HTTP/2 into HTTP/1.1.
- Backend-path inspection sees only requests actually sent to the backend. A cache hit or a request handled locally by the proxy does not cross that path. To inspect before a cache, use a suitable plaintext HTTP/1.x TCP hop before the cache or the proxy's own application-layer controls. Unix-domain sockets do not pass through iptables.
- For a backend on the same host, an IP connection over loopback can be inspected in OUTPUT; place the jump before any broad loopback ACCEPT. Container/network-namespace deployments may instead require rules inside the proxy's namespace or on the actual host FORWARD path. Confirm the real packet path rather than assuming host OUTPUT applies everywhere.
- The proxy can rewrite paths, methods, and headers; signatures see the backend request, not necessarily the original client request. The sample preserves Host, but other proxy configurations may not. Packet logs normally identify the proxy-side connection, not the original client address; correlate them with trusted proxy access logs.
- Keep plaintext backend traffic on a trusted, isolated network and restrict backend access to the proxy. If backend TLS or mTLS is required, do not disable it merely to enable regex matching; use a WAF or proxy-native filtering instead. TLS termination does not remove the packet/block-splitting limitations or make these signatures a complete WAF. Benchmark actual traffic before making performance claims.

## 3. Practical examples

The HTTP method signatures below are unanchored byte signatures, not validated request lines. They can also match a method-name suffix (for example, `XGET`) or request-like text elsewhere in the scanned bytes. Anchoring with `^` does not turn packet scanning into HTTP parsing.

### Example 1: A lightweight IDS for suspicious HTTP probes

**Use case:** Alert when someone requests common secret/configuration files or a WordPress login endpoint. This can serve as a lightweight, signature-based **intrusion detection system (IDS) instead of Snort for a small, narrowly scoped deployment**. It does not provide Snort's full inspection capabilities (see the limitations below).

```sh
iptables -N KPCRE_IDS
iptables -A KPCRE_IDS -m string --algo pcre \
  --string '/(?:GET|POST)[ \t]+\/(?:\.env|\.git\/config|wp-login\.php)(?:[? \t])/i' \
  -m limit --limit 6/minute --limit-burst 10 \
  -j LOG --log-prefix 'PCRE IDS probe: ' --log-level 4
iptables -A KPCRE_IDS -j RETURN
iptables -I INPUT 1 -p tcp --dport 80 -j KPCRE_IDS
```

For the reverse-proxy deployment in section 2.1, replace the final INPUT jump above with this command **after** creating `KPCRE_IDS`. Use the same backend variables as the HTTP-chain setup:

```sh
iptables -I OUTPUT 1 -p tcp -d "$BACKEND_IP" --dport "$BACKEND_PORT" -j KPCRE_IDS
```

Install this IDS jump after the HTTP-chain jump so insertion at position 1 lets it log before a later HTTP-chain DROP. Otherwise, an earlier DROP can prevent the alert.

This is **alert-only**. LOG is non-terminating; the packet returns to the existing policy, which decides whether it is accepted. The prefix identifies the signature, not a decoded request. Retransmissions may produce duplicate alerts. The limit is shared by this rule, not per source; excess matches are not logged, and counters on this limited rule count only packets that pass the limiter. It is not a complete event record.

```sh
journalctl -k -f
iptables -nvxL KPCRE_IDS --line-numbers
```

On systems without a systemd kernel journal, check your configured kernel/syslog destination. For centralized collection, NFLOG with a configured userspace collector is another option. Neither LOG nor NFLOG automatically creates a Snort-style alert database.

### Example 2: Block requests for accidentally exposed secret files

**Use case:** Add a defense-in-depth rule for `.env` and `.git/config` on a plaintext HTTP service.

```sh
iptables -A KPCRE_HTTP -m string --algo pcre \
  --string '/(?:GET|HEAD|POST)[ \t]+\/(?:\.env|\.git\/config)(?:[? \t])/i' \
  -j DROP
```

This targets those exact root paths, including a following query string. It is not a recursive hidden-file policy. Fix the web server's access controls and remove exposed secrets first. Begin with the rate-limited LOG approach in Example 1 if false positives would be disruptive.

### Example 3: Restrict a plaintext HTTP virtual host

**Use case:** Block requests carrying a particular Host header, such as an old internal virtual host that should no longer be reachable through this service.

```sh
iptables -A KPCRE_HTTP -m string --algo pcre \
  --string '/\r\nHost:[ \t]*legacy\.example\.com(?::80)?[ \t]*\r\n/i' \
  -j DROP
```

Replace the example hostname with your own. The escaped dots and line boundary prevent matching `legacy.example.com.attacker.invalid`. This matches the HTTP Host header, not DNS resolution or the destination IP. It does not block HTTPS, HTTP/2 header compression, or arbitrary alternative ports. Configure virtual-host access rules at the web server for reliable enforcement.

### Example 4: Block obvious automated scanner user agents

**Use case:** Reduce noisy probes advertising common scanner names.

```sh
iptables -A KPCRE_HTTP -m string --algo pcre \
  --string '/\r\nUser-Agent:[^\r\n]*(?:sqlmap|nikto|masscan)/i' \
  -j DROP
```

The bounded header expression avoids consuming later headers. Authorized vulnerability scans may also match, and an attacker can change the header trivially. This is a noise filter, not proof that other clients are safe. A substring can also match a benign user agent containing one of these names.

### Example 5: Detect a simple SQL-injection probe

**Use case:** Alert on a common `UNION SELECT` sequence in a plaintext HTTP request target.

```sh
iptables -A KPCRE_HTTP -m string --algo pcre \
  --string '/(?:GET|POST)[ \t]+[^ \r\n]*union(?:\+|%20|%09)+select/i' \
  -m limit --limit 6/minute --limit-burst 10 \
  -j LOG --log-prefix 'PCRE IDS SQLi: ' --log-level 4
```

The expression handles selected URL encodings of whitespace, not full URL decoding or SQL parsing. It does not cover request bodies, comment-based obfuscation, double encoding, or split packets. Legitimate searches may match. Use parameterized SQL and application-layer validation regardless of this alert.

### Example 6: Block basic directory traversal attempts

**Use case:** Reject visible `../` or `%2e%2e%2f` sequences in an HTTP request target.

```sh
iptables -A KPCRE_HTTP -m string --algo pcre \
  --string '/(?:GET|HEAD|POST)[ \t]+[^ \r\n]*(?:\.\.\/|%2e%2e%2f)/i' \
  -j DROP
```

This is deliberately a small signature. It misses mixed encodings, double decoding, backslash variants, and other normalization tricks. Enforce canonical path validation in the application or reverse proxy; do not treat this rule as a filesystem security boundary.

### Example 7: Disable unwanted HTTP methods

**Use case:** Add a filter for TRACE and TRACK on a service where those methods are never needed.

```sh
iptables -A KPCRE_HTTP -m string --algo pcre \
  --string '/(?:TRACE|TRACK)[ \t]+[^ \t\r\n]{1,64}[ \t]+HTTP\/1\.[01]\r\n/' \
  -j DROP
```

This matches a recognizable HTTP/1.x request line, with a deliberately bounded target length. It may miss longer targets and split request lines; packet-byte scanning can also match request-like text in other content. Disable the methods in the HTTP server too. A dropped packet normally causes a timeout/retransmission, not an HTTP 405 response.

### Example 8: Warn about credentials sent over plaintext HTTP

**Use case:** Detect a local application sending an HTTP Basic authorization header over port 80 instead of HTTPS.

```sh
iptables -I OUTPUT 1 -p tcp --dport 80 \
  -m string --algo pcre \
  --string '/\r\nAuthorization:[ \t]*Basic[ \t]+[A-Za-z0-9+\/=]+/i' \
  -m limit --limit 3/minute --limit-burst 5 \
  -j LOG --log-prefix 'PCRE clear auth: ' --log-level 4
```

This alerts without deliberately logging the credential payload. Keep packet/payload logging disabled and protect access to logs, which still contain network metadata. Basic credentials are encoded, not encrypted. Switch the application to HTTPS. For transit clients, place an appropriately scoped rule in FORWARD instead. This signature cannot see inside TLS and does not cover every possible Basic token or authentication scheme.

### Example 9: Detect plaintext SMTP authentication

**Use case:** Find a local mail client attempting AUTH LOGIN or AUTH PLAIN on a plaintext SMTP connection.

```sh
iptables -I OUTPUT 1 -p tcp -m multiport --dports 25,587 \
  -m string --algo pcre \
  --string '/AUTH[ \t]+(?:LOGIN|PLAIN)(?:[ \t]|\r\n)/i' \
  -m limit --limit 3/minute --limit-burst 5 \
  -j LOG --log-prefix 'PCRE SMTP auth: ' --log-level 4
```

This searches for a command-like byte sequence, not a parsed SMTP command; similar text in message content may also match. AUTH after a successful STARTTLS exchange is encrypted and should not match. Implicit TLS on port 465 is also outside this rule. Use TLS-required mail-client/server settings rather than relying on a signature to protect passwords.

## 4. Testing and troubleshooting

Use a test HTTP server you control. Replace `SERVER_IP` with its IPv4 address; run the following from a client whose packets actually traverse the configured INPUT or FORWARD hook.

```sh
curl --http1.1 --noproxy '*' --max-time 3 http://SERVER_IP/
curl --http1.1 --noproxy '*' --max-time 3 http://SERVER_IP/.env
curl --http1.1 --noproxy '*' --max-time 3 -H 'Host: legacy.example.com' http://SERVER_IP/
curl --http1.1 --noproxy '*' --max-time 3 -A 'sqlmap-test' http://SERVER_IP/
curl --http1.1 --noproxy '*' --max-time 3 'http://SERVER_IP/?q=union%20select'
curl --http1.1 --noproxy '*' --max-time 3 --path-as-is http://SERVER_IP/../private
curl --http1.1 --noproxy '*' --max-time 3 -X TRACE http://SERVER_IP/
```

For the reverse-proxy deployment, keep the client request encrypted and test through the configured proxy hostname instead of connecting directly to the backend. With a valid certificate and a working route to a test backend, for example:

```sh
curl --http1.1 --noproxy '*' --max-time 5 https://proxy.example.com/
curl --http1.1 --noproxy '*' --max-time 5 https://proxy.example.com/.env
iptables -nvxL KPCRE_HTTP --line-numbers
iptables -nvxL OUTPUT --line-numbers
```

Replace the hostname with your own. Generate the curl requests on a test client, and read the counters on the proxy host. Confirm that the request is actually forwarded to the intended backend rather than served from a cache. A DROP on the backend connection may cause a proxy timeout or a 5xx response, not necessarily a client-side TCP timeout. Check counters and proxy/backend logs to distinguish a signature match from a routing or server error.

The normal request is a negative control. The others exercise Examples 1/2, 3, 4, 5, 6, and 7 respectively when the corresponding rule is installed. A timeout alone is not proof of a match: inspect rule counters and logs, and compare with the baseline firewall/server behavior. Segmentation can make even these small test requests miss.

For Examples 8 and 9, generate only dummy credentials from the inspected host to an isolated test server. Never send real credentials over plaintext just to test a rule. Confirm both a known match and a benign nonmatch.

```sh
iptables -nvxL KPCRE_HTTP --line-numbers
iptables -nvxL KPCRE_IDS --line-numbers
iptables -nvxL OUTPUT --line-numbers
iptables -S INPUT
journalctl -k --since '5 minutes ago'
```

If insertion fails, check the module dependencies, kernel log, JIT compatibility, pattern syntax/length, kernel string-match support, and selected iptables backend. If counters remain zero, check hook, direction, IP family, port, NAT, rule ordering, and whether the application uses encryption. A successful insertion proves only that the kernel accepted the rule, not that the signature detects every attack.

## 5. Limits: when to use Snort or an application-layer control

- **No stream reassembly:** the implementation calls PCRE separately for each text-search block. It cannot join a match split across blocks in one skb, or across TCP packets. IP fragment handling depends on the surrounding Netfilter path; this module adds no application stream reconstruction. Attackers can exploit these gaps.
- **No decryption or protocol normalization:** HTTPS, SSH, TLS-protected mail, HTTP/2 compression, and QUIC cannot be inspected as plaintext by these signatures. TLS termination elsewhere does not make the original encrypted INPUT/FORWARD packets visible as decrypted HTTP to these rules. Use the appropriate plaintext backend path or application-layer inspection point.
- **No full Snort rule language:** sharing PCRE syntax does not make Snort rules importable. There are no automatic Snort flow, application-buffer, preprocessor, correlation, or alert-management semantics here.
- **Heuristic matches:** false positives and false negatives are expected. Case-insensitive byte matching is not URL decoding, canonicalization, or authentication. Anchors refer to the current block, not an entire application message. `^`, `$`, `\A`, `\z`, and boundary-sensitive assertions see individual blocks; a block boundary is not necessarily a packet-payload or protocol-message boundary.
- **Kernel-path cost:** untrusted data drives regex execution. Narrow traffic with cheap protocol/port/address matches first, avoid nested ambiguous quantifiers and unbounded wildcards, and measure CPU, latency, memory, and packet loss under realistic hostile traffic. JIT can provide much faster matching on compatible kernels, but does not remove denial-of-service risks. A LOG rate limit placed after the regex limits logging, not regex work.

### Potential speed advantage within the supported scope

For packet-local plaintext signatures that fit this engine's supported scope, JIT-enabled `ts_pcre` **provides much faster detection than a full Snort inspection pipeline**. Matching runs directly in the Netfilter kernel path, without handing each inspected packet to a separate userspace IDS, and avoids stream/protocol processing that these narrowly scoped rules do not require. This is an architectural opportunity for lower inspection overhead, not a comparison of equivalent security coverage: Snort performs additional work that `ts_pcre` does not implement.

The actual advantage depends on the signatures, traffic, CPU, kernel/JIT configuration, logging, and Snort version and configuration. No controlled, apples-to-apples Snort benchmark is presented on this page, so this is a potential benefit, not a measured or guaranteed speedup. Benchmark both approaches on the target workload, including detection misses and false positives as well as throughput, CPU cost, and latency.

For a small set of plaintext signatures, `ts_pcre` plus LOG/NFLOG can replace a small Snort IDS deployment's basic alerting role. Adding DROP rules gives limited inline intrusion prevention (IPS), not just detection. For reliable stream-aware inspection, maintained rule feeds, protocol parsing, or operational alert handling, use Snort, Suricata, a WAF, or the relevant service's native controls instead.

## 6. Cleanup and persistence

Remove all installed jumps before deleting the custom chains. Run only the commands corresponding to the setup you actually used.

For the direct-service INPUT setup:

```sh
iptables -D INPUT -p tcp --dport 80 -j KPCRE_IDS
iptables -D INPUT -p tcp --dport 80 -j KPCRE_HTTP
```

For the reverse-proxy OUTPUT setup, use your actual backend values and delete only the jump(s) you installed:

```sh
BACKEND_IP=192.0.2.10
BACKEND_PORT=8080
iptables -D OUTPUT -p tcp -d "$BACKEND_IP" --dport "$BACKEND_PORT" -j KPCRE_IDS
iptables -D OUTPUT -p tcp -d "$BACKEND_IP" --dport "$BACKEND_PORT" -j KPCRE_HTTP
```

If you used FORWARD or another namespace, remove its jumps there too. After all references to each custom chain have been removed, flush and delete the chains you created:

```sh
iptables -F KPCRE_IDS
iptables -X KPCRE_IDS
iptables -F KPCRE_HTTP
iptables -X KPCRE_HTTP
```

To remove Examples 8 and 9, list OUTPUT with line numbers and delete only the matching rules, re-listing after each deletion because numbers change:

```sh
iptables -nvxL OUTPUT --line-numbers
# Replace N with the current line number of the specific example rule:
iptables -D OUTPUT N
```

Remove the syntax-demo rule from section 1 too if it is still present. Unload `ts_pcre` only after removing every rule that references it, including rules in other tables or IPv6 rulesets.

These commands affect the live ruleset and are not automatically persistent. Save only the validated final rules using your distribution's firewall mechanism. The backup can be restored with `iptables-restore < iptables.before-kpcre.rules`, but that replaces the IPv4 ruleset and discards intervening changes; use it only with a deliberate rollback plan.

## References

- [Project README and JIT requirements](https://github.com/smcho-kr/kpcre#readme)
- [Project overview: regex format and supported options](https://github.com/smcho-kr/kpcre/wiki/Project-Overview-and-Regex-Options)
- [Step-by-step installation guide](https://github.com/smcho-kr/kpcre/wiki/Step-by-step-installation-guide)
- [ts_pcre implementation and block-matching limitation](https://github.com/smcho-kr/kpcre/blob/master/ts_pcre/ts_pcre.c)
- [iptables extensions manual: string, LOG, NFLOG, and limit](https://man7.org/linux/man-pages/man8/iptables-extensions.8.html)
- [Apache HTTP Server reverse proxy guide](https://httpd.apache.org/docs/2.4/howto/reverse_proxy.html)
- [Apache SSL/TLS configuration guide](https://httpd.apache.org/docs/2.4/ssl/ssl_howto.html)
- [Varnish TLS termination and Hitch](https://docs.varnish-software.com/book/operations/tls)
- [Kernel xt_string interface and pattern-size limit](https://github.com/torvalds/linux/blob/master/include/uapi/linux/netfilter/xt_string.h)
