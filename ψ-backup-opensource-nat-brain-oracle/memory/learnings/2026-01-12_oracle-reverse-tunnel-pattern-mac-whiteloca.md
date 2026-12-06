---
title: ## Oracle Reverse Tunnel Pattern (Mac → <host>)
tags: [oracle, tunnel, ssh, <host>, reverse-tunnel, port-47778, infrastructure]
created: 2026-01-12
source: SSH tunnel test 2026-01-12
---

# ## Oracle Reverse Tunnel Pattern (Mac → <host>)

## Oracle Reverse Tunnel Pattern (Mac → <host>)

### The Setup
Oracle runs on Mac (workstation), <host> needs access via reverse tunnel.

### Correct Port
**47778** - Oracle HTTP server
(NOT 37778 - that's a different service)

### Tunnel Command (from Mac)
```bash
ssh -R 47778:localhost:47778 nat@<host> -f -N
```

- `-R 47778:localhost:47778` - Reverse tunnel, expose Mac's 47778 on <host>
- `-f` - Background
- `-N` - No command, just tunnel

### How It Works
```
Mac (Oracle :47778)
    │
    │ ssh -R (Mac initiates connection)
    ▼
<host>
    └── localhost:47778 → tunnels back to Mac
```

### Test from <host>
```bash
curl http://localhost:47778/
```

### Why Mac → <host> (not reverse)
- Mac's IP changes, not directly reachable
- <host> has stable Cloudflare tunnel
- Mac initiates = works regardless of Mac's network

### Persistent Tunnel (optional)
Add to Mac's startup or use autossh:
```bash
autossh -M 0 -R 47778:localhost:47778 nat@<host> -f -N
```

---
*Added via Oracle Learn*
