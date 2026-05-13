# CLAUDE.md — nftables Port Forwarding Manager

## Project Overview

This repository contains a single interactive Bash script that manages **nftables DNAT port forwarding rules** on Linux. The entire codebase lives in `README.md` (the script is stored there directly). The tool supports multiple firewall backends (firewalld, UFW, iptables) and handles persistence, logging, and diagnostics.

**Script version:** v1.1  
**Language:** Bash  
**Requires:** Root privileges, Linux with nftables support

---

## Repository Structure

```
nft-/
└── README.md    # The complete Bash script (shebang: #!/usr/bin/env bash)
```

There are no subdirectories, no build system, and no external dependencies beyond system packages (`nft`, `ss`, `sysctl`, `systemctl`, `ip`).

---

## Script Architecture

### Constants (top of file)
| Variable | Value | Purpose |
|---|---|---|
| `CONF_DIR` | `/etc/nftables.d` | Directory for nftables config fragments |
| `CONF_FILE` | `/etc/nftables.d/port-forward.conf` | Main forwarding rules file |
| `BACKUP_DIR` | `/etc/nftables.d/backups` | Timestamped config backups |
| `MAIN_CONF` | `/etc/nftables.conf` | System-wide nftables config |
| `SYSCTL_CONF` | `/etc/sysctl.d/99-nft-forward.conf` | Kernel parameter persistence |
| `LOG_FILE` | `/var/log/nft-forward.log` | Action log |
| `TABLE_NAME` | `port_forward` | nftables table name |

### In-memory state
- `RULES` — bash array, each element formatted as `"local_port|dest_ip|dest_port"`
- Loaded from `CONF_FILE` by `load_rules()`, written back by `write_conf_file()`

### Function groups

**Validation**
- `validate_port PORT` — rejects non-numeric, leading-zero, out-of-range values
- `validate_ip IP` — rejects malformed IPs and leading-zero octets

**Config I/O**
- `load_rules` — parses `CONF_FILE`, populates `RULES[]`
- `write_conf_file` — regenerates `CONF_FILE` atomically from `RULES[]` using a `.tmp.$$` temp file + `mv`
- `backup_conf` — copies `CONF_FILE` to `BACKUP_DIR` with timestamp
- `reload_rules` — flushes and reloads the nftables table from `CONF_FILE`

**Firewall integration** (handles firewalld → UFW → iptables priority)
- `firewall_open_port LPORT DEST_IP DPORT`
- `firewall_close_port LPORT DEST_IP DPORT [force]`
- `dest_still_used DEST_IP DEST_PORT EXCLUDE_LPORT` — prevents removing shared FORWARD rules

**System setup**
- `enable_ip_forward` — sets `net.ipv4.ip_forward=1`, persists to `SYSCTL_CONF`
- `enable_bbr_fq` — enables TCP BBR + fq qdisc if kernel supports it
- `detect_pkg_manager` — returns `apt | dnf | yum | pacman | unknown`
- `get_local_ip` — resolves outbound-route IP via `ip route get 1.1.1.1`

**Menu actions**
- `do_install` — installs nftables, backs up existing configs, initialises structure
- `do_list` — pretty-prints current rules
- `do_add` — interactive wizard to add a forwarding rule
- `do_delete` — interactive deletion by index
- `do_clear_all` — bulk-delete all rules after confirmation
- `do_diagnose` — checks ip_forward, nftables install, service state, firewall policy, and optionally tests TCP connectivity to each target

**Entry point**
- `check_root` → `main_menu` (infinite loop over `do_*` functions)

---

## Key Conventions

### Input validation
- All user-supplied ports go through `validate_port`; all IPs go through `validate_ip`.
- Both functions explicitly reject leading zeros to avoid bash octal ambiguity (`010` ≠ `10`).

### Atomic writes
Config file writes use a `CONF_FILE.tmp.$$` temp file followed by `mv -f` to prevent corrupt state on partial writes.

### Firewall backend priority
The code always checks `firewalld` first, then `UFW`, then raw `iptables`. Never mix backends in one invocation — firewalld manages its own iptables chains and manual insertions get wiped on reload.

### Shared FORWARD rules
`dest_still_used` guards FORWARD/route rules that may be shared across multiple local ports forwarding to the same `dest_ip:dest_port`. Only remove them when no other rule references the same destination.

### Logging
Every state-changing action calls `log_action "message"` which appends a timestamped line to `LOG_FILE`. Output helpers `info`, `warn`, `err` write coloured stdout using `printf` (not `echo -e`).

### No external dependencies
All logic uses only POSIX/bash builtins and standard Linux utilities. Do not add Python, Node.js, or any interpreted-language dependencies.

---

## Development Workflow

### Testing changes
Because the script requires root and real nftables, test in a Linux VM or container with nftables available:

```bash
# Make executable
chmod +x README.md

# Syntax check (no execution)
bash -n README.md

# Dry-run with ShellCheck
shellcheck README.md

# Run (requires root + nftables)
sudo bash README.md
```

### Adding a new menu option
1. Write a `do_newaction()` function following the existing pattern.
2. Add an entry to `main_menu`'s `case` block.
3. Update the menu display text.
4. Call `log_action` for any state-changing operations.
5. Call `backup_conf` before modifying `RULES[]`.

### Modifying firewall integration
- Always maintain the `firewalld → UFW → iptables` priority order.
- Test each backend independently; never assume only one is present.
- For `iptables`, use `-C` (check) before `-I` (insert) to avoid duplicate rules.

### Config file format
The generated `CONF_FILE` is a valid nftables script with this structure:

```nft
#!/usr/sbin/nft -f
define LOCAL_IP = <auto-detected-ip>
table ip port_forward {
    chain prerouting {
        type nat hook prerouting priority -100; policy accept;
        tcp dport <lport> dnat to <dip>:<dport>
        udp dport <lport> dnat to <dip>:<dport>
    }
    chain postrouting {
        type nat hook postrouting priority 100; policy accept;
        ip daddr <dip> tcp dport <dport> ct status dnat snat to $LOCAL_IP
        ip daddr <dip> udp dport <dport> ct status dnat snat to $LOCAL_IP
    }
}
```

The `$LOCAL_IP` define is regenerated on every `write_conf_file` call via `get_local_ip`.

---

## Important Notes for AI Assistants

- **The script is in `README.md`**, not a `.sh` file. When editing, target `README.md`.
- **Chinese-language UI**: All user-facing strings (menus, prompts, messages) are in Simplified Chinese. Maintain this convention — do not translate to English.
- **No unit tests exist.** Validate logic changes manually in a VM.
- **Idempotency matters**: `do_install` must be safe to re-run. It backs up existing configs before overwriting.
- **BBR enablement is best-effort**: `enable_bbr_fq` silently skips if the kernel doesn't support BBR — do not make it fatal.
- **The RULES array index is 1-based in UI** (menus show `1..N`) but 0-based in bash (`RULES[$((choice-1)))`). Keep this offset consistent.
- **Avoid breaking atomic write pattern**: Any function that writes `CONF_FILE` must use the `tmp.$$` + `mv` pattern.
