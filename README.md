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



