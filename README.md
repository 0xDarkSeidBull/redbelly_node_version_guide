# 🔴 Redbelly Node: Upgrading to v1.3.37

Quick upgrade guide for your already-running Redbelly validator to the new **v1.3.37** release.

## 📋 Prerequisites
- VPS already running with Redbelly installed
- File already uploaded: `rbn-installer-mainnet-v1.3.37.run`

---

## 🚀 Upgrade Steps

### Step 1: Make installer executable
```bash
chmod +x ~/rbn-installer-mainnet-v1.3.37.run
```

### Step 2: Stop the running node
```bash
systemctl stop redbelly
```

**Confirm it stopped:**
```bash
systemctl status redbelly
# Should show: inactive (dead)
```

### Step 3: Run the installer
```bash
~/rbn-installer-mainnet-v1.3.37.run
```

**Single question you'll see:**
```
Database detected, do you want to clear the locally stored data and re-download the chain (default: n)?
```

**Answer: `n`** ← Your data is already synced, no need to wipe and re-download everything.

---

## ✅ The installer will automatically:
- Extract the new v1.3.37 binary
- Preserve your existing NodeId, private key, domain, and all settings
- Keep your `/etc/systemd/system/redbelly.service` file exactly as-is
- Restart the service with the new version

No need to re-enter:
- NodeId
- Vote private key
- Domain
- Ports
- Any other installation settings

---

## 🔍 Verify Upgrade Success

### Check version:
```bash
/opt/redbelly/rbbc --version
```
**Expected:** Shows `sevm version 1.3.37 <commit-hash>`

### Check service is running:
```bash
systemctl status redbelly
```
**Expected:** `active (running)` with stable uptime

### Check logs (node resumed from where it stopped):
```bash
journalctl -u redbelly -f
```
**Look for:**
- `Imported new chain segment` or similar sync messages
- Block numbers should resume from where you stopped, not from block 0

### Check sync status:
```bash
LOCAL=$(curl -sk https://localhost:8545 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' \
  | jq -r '.result')

LATEST=$(curl -sk https://governors.mainnet.redbelly.network \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' \
  | jq -r '.result')

echo "Local:  $((LOCAL))"
echo "Latest: $((LATEST))"
echo "Behind: $((LATEST - LOCAL)) blocks"
```
**Expected:** Behind should be < 100 blocks if everything is working fine.



# 🧯 Redbelly v1.3.37 Upgrade: Troubleshooting Guide

For operators whose upgrade from an older installer fails with **layout** or **service refresh** errors. These errors come from empty values in `/etc/redbelly/rbninstaller-config`, not from corrupted data.

## ⚡ Golden rules
1. **Never answer `y` to "Clear chain data"** and never set `OVERWRITE_DB=y` unless you accept a full resync. It deletes your chain DB (13 GB on our node).
2. **Back up before editing anything:**
   ```bash
   sudo cp /etc/redbelly/rbninstaller-config /root/rbninstaller-config.bak
   sudo cp /etc/systemd/system/redbelly.service /root/redbelly.service.bak
   ```
3. **Don't guess values.** Read them from your running node (commands below).
4. Your keys (`/etc/redbelly/.privatekey`, `.identitykey`, `.blsprivkey`) are never touched by these fixes.

---

## 🔍 Quick diagnosis (run before upgrading)

```bash
sudo grep -n -E "^(ID|STATE_SCHEME|GC_MODE|CONSENSUS_PORT|RECOVERY_PORT|FULL_PATH_FOR_CERTIFICATE_FILE|FULL_PATH_FOR_CERTIFICATE_KEY)=" /etc/redbelly/rbninstaller-config
```

If `GC_MODE`, `CONSENSUS_PORT` or `RECOVERY_PORT` is empty (`GC_MODE=`), you will hit the errors below.

---

## ❌ Error 1: Chain data "layout change"

**Prompt and error you see:**
```
Incomplete chain data found. Clear it before continuing (y/n, default: n): n
Error: Incomplete/partial chain data cannot be kept across a layout change.
  Set OVERWRITE_DB=y or clear interactively. DOWNLOAD_SNAPSHOT=y alone is not clear intent.
```

**Why it happens:** The installer treats chain data as "safe" only if it can confirm the layout (`STATE_SCHEME` + `GC_MODE`) from the config or the service file. If `GC_MODE` is empty in both, the layout counts as unknown and the data is flagged as partial. Your data is usually fine.

**Fix:**

1. Find your real values. The node can be stopped, the unit file has them:
   ```bash
   sudo grep ExecStart /etc/systemd/system/redbelly.service
   ```
   Look for `--state.scheme=...` and `--gcmode=...`.

2. Choose `GC_MODE`:
   - `--gcmode=<value>` is present: use that value.
   - `--state.scheme=path` and **no** `--gcmode`: use `full`. For the path scheme the installer accepts only `full` or `archive`, and its own default is `full`. A wrong value makes the installer stop with a "conflicts with existing chain data" error, it doesn't delete anything.
   - `--state.scheme=hash`: the installer forces `archive`.

3. Edit the config (no spaces around `=`):
   ```bash
   sudo sed -i 's/^STATE_SCHEME=.*/STATE_SCHEME=path/; s/^GC_MODE=.*/GC_MODE=full/' /etc/redbelly/rbninstaller-config
   sudo grep -n -E "STATE_SCHEME|GC_MODE" /etc/redbelly/rbninstaller-config
   ```
   Use your own values if they differ.

4. Rerun the installer. Answer `c` (keep configuration). If it asks to clear chain data, answer `n` and stop.

---

## ❌ Error 2: Service refresh fails after the binary is updated

**What you see (after "Applying systemctl service patch"):**
```
Error: Missing Node ID and/or TLS certificate paths; refusing to rewrite redbelly.service.
Error: Failed to refresh redbelly.service after upgrade.
```

**Why it happens:** The message is misleading. If `ID` and the cert paths are fine, the real cause is that **`CONSENSUS_PORT` and/or `RECOVERY_PORT` are empty**. The check function requires both, and it can't recover them from an old unit file that has no port flags.

**State at this point:** The new binary is already installed and the node is stopped. The old unit file is untouched, and chain data and keys are intact.

**Fix:**

1. Find the ports the node actually listens on. If the node is down, start it with the old unit first:
   ```bash
   sudo systemctl daemon-reload && sudo systemctl start redbelly
   sudo ss -tlnp | grep rbbc
   ```
   The consensus and gRPC ports are in that output. On our node: `1888` (consensus), `1111` (gRPC), which are also the installer defaults. If yours differ, use your own values.

2. Set them in the config:
   ```bash
   sudo sed -i 's/^CONSENSUS_PORT=.*/CONSENSUS_PORT=1888/; s/^RECOVERY_PORT=.*/RECOVERY_PORT=1111/' /etc/redbelly/rbninstaller-config
   sudo grep -n -E "CONSENSUS_PORT|RECOVERY_PORT" /etc/redbelly/rbninstaller-config
   ```

3. Rerun the installer (`c`, Enter for Node ID). It stops the node, refreshes the unit and restarts it.

4. If anything goes wrong, roll the unit back:
   ```bash
   sudo cp /root/redbelly.service.bak /etc/systemd/system/redbelly.service
   sudo systemctl daemon-reload && sudo systemctl restart redbelly
   ```

---

## 🔎 Debugging an unknown installer error

When an error message isn't clear, read the installer's own scripts. Extracting doesn't install or delete anything:

```bash
./rbn-installer-mainnet-v1.3.37.run --noexec --keep --target /root/rbn-extract
grep -rn "PART_OF_THE_ERROR_MESSAGE" /root/rbn-extract/*.sh
```

Useful files: `chain_layout.sh` (layout gate), `service.sh` (unit refresh and required params), `utils.sh` (prompts and defaults).

---

## ✅ After a successful upgrade

```bash
/opt/redbelly/rbbc --version                      # sevm version 1.3.37 ...
sudo systemctl status redbelly --no-pager | head -8
sudo ss -tlnp | grep rbbc                         # consensus + gRPC ports listening
sudo tail -n 300 /var/log/redbelly/rbn_logs/rbbc_logs.log | grep -E "Node [0-9]+ state|Committed block|Node status" | tail -5
```

Healthy: `Node <ID> state is 0 after completion of round …`, `Frozen:false`, `isRecoveryComplete=true`, `version="1.3.37 …"`, and the block number increasing.

**Ignore these (normal):** `network=development` label, `Skipping download request … current local block N`, `--statusserver.* has been deprecated`, `signingAddress="Not Set"`.

---

## 📌 Quick reference

| Symptom | Real cause | Fix |
|---|---|---|
| "layout change" error, data flagged partial | `GC_MODE` empty | Set `GC_MODE` (usually `full` for path) |
| "Missing Node ID and/or TLS certificate paths" but they're set | `CONSENSUS_PORT` / `RECOVERY_PORT` empty | Set both from `ss -tlnp` |
| Installer asks to clear chain data | Same as the layout error | Answer `n`, fix the config |
| Node down after a failed refresh | Binary updated, unit not | `daemon-reload` + `start`, then fix the config and rerun |

---

Note: this guide comes from one node (path scheme, full GC, ports 1888/1111). The `GC_MODE=full` choice for the path scheme is based on the installer's own source, but the fix for your node depends on your own unit file. I can combine this with the main upgrade guide into one `README.md` if you want.



