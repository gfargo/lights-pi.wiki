# Troubleshooting

Common issues and how to fix them.

## Common Pitfalls

The four issues most likely to bite you. Read this section first.

### `./lightsctl.sh update` doesn't deploy your code

**Symptom:** You pushed new code, ran `./lightsctl.sh update`, hard-refreshed the browser — and the Pi is still running the old version.

**Diagnosis:** `update` only runs `sudo apt update && apt upgrade` on the Pi. It's an OS-package updater, not a code deployer. There is no git pull happening on the Pi.

**Fix:** Deploy from your workstation:

```bash
bash scripts/deploy.sh
```

This rsyncs `control-server/`, `scripts/`, and `lightsctl.sh` to the Pi and restarts `lighting-control.service`.

---

### Stale UI after deploy

**Symptom:** Code deployed, service restarted, but the browser still shows the old layout / old colors / missing tab.

**Diagnosis:** The PWA service worker (and ordinary browser cache) is serving cached CSS and JS.

**Fix:** Hard refresh — **⌘⇧R** (Mac) or **Ctrl⇧R** (Windows/Linux). On iOS Safari, close the tab and reopen, or use Settings → Safari → Advanced → Website Data to clear `lights.local`.

---

### `lighting-mcp: not installed` on the Pi-health card

**Symptom:** The Diagnostics tab shows `lighting-mcp: not installed` in a muted/grey state.

**Diagnosis:** Expected behavior if you haven't installed the MCP server. As of v2.13.1, the diagnostics distinguish "not installed" (the systemd unit doesn't exist) from "inactive" (the unit exists but is stopped) — the former is muted, the latter is red.

**Fix:** Only install MCP if you actually want to drive the rig from Claude Desktop / ChatGPT / Cursor / a custom agent:

```bash
./lightsctl.sh mcp-install
```

If you're happy with the Chat tab in the web UI, leave it uninstalled.

---

### Template changes not reflected after deploy

**Symptom:** You edited a Jinja template under `control-server/templates/`, ran `bash scripts/deploy.sh`, and the page still renders the old template.

**Diagnosis:** Flask caches templates in memory at process start. The deploy script restarts the service automatically, but if you rsynced manually you'll need to restart yourself.

**Fix:**

```bash
ssh lights.local 'sudo systemctl restart lighting-control'
```

(Or just use `bash scripts/deploy.sh`, which does this for you.)

---

### Scenes fail with "Failed to apply scene … via WebSocket"

**Symptom:** Every scene, colour or channel change times out while QLC+ and
the lights themselves look fine.

**Diagnosis:** The control server's link to QLC+ is stuck. Before v2.16.2 an
eventlet threading bug could freeze it permanently. Check
`curl http://lights.local:5000/healthz`: `qlc_bridge_ok: false` or a rising
`qlc_consecutive_timeouts` confirms it.

**Fix:** Upgrade to v2.16.2 or later, where the link is replaced
automatically after three consecutive timeouts. On older versions, or if it
persists, run `sudo systemctl restart lighting-control` on the Pi; QLC+
keeps the current look.

---

## Quick Diagnostics

Start with these commands to identify issues:

```bash
./lightsctl.sh doctor      # Full health check
./lightsctl.sh validate    # Pre-flight validation
./lightsctl.sh diagnose    # Detailed diagnostic dump
```

### From an MCP Agent

If you've installed the MCP server (`mcp-install`), three diagnostic tools are available to any connected LLM client:

| Tool | What it checks |
|------|----------------|
| `test_dmx` | Runs a known-good R → G → B sweep across every fixture's color channels and restores prior state. Visible confirmation that DMX is reaching the rig. |
| `get_logs(service, n?)` | Tails the systemd journal for `qlcplus-web`, `lighting-control`, `lighting-mcp`, or `nginx`. |
| `get_system_info()` | Pi-level health: CPU temperature, load, memory, disk, uptime, USB devices, service status. |

Tell your agent *"the lights aren't responding, what's wrong?"* — it can call all three in sequence to triage without SSHing in.

## ENTTEC Not Detected

**Symptoms:**
- `test-dmx` command fails
- No DMX output from fixtures
- USB device not showing in `lsusb`

**Solutions:**

### Verify USB Connection

```bash
./lightsctl.sh test-dmx
./lightsctl.sh lsusb
```

### Check User Permissions

```bash
./lightsctl.sh ssh
groups $USER   # should include dialout
```

### Replug Device

Unplug and replug the ENTTEC. If `harden` was run, it should appear at `/dev/dmx0`.

---

## QLC+ Service Won't Start

**Symptoms:**
- Web UI not accessible
- Service status shows failed
- Logs show Qt platform errors

**Solutions:**

### Check Service Logs

```bash
./lightsctl.sh logs
./lightsctl.sh logs-errors
```

### Fix Qt Platform Issues

```bash
./lightsctl.sh qlc-headless
./lightsctl.sh restart
```

### Verify Installation

```bash
./lightsctl.sh doctor
./lightsctl.sh health
```

---

## Can't Find Pi on Network

**Symptoms:**
- `lights.local` doesn't resolve
- SSH connection fails
- Can't access web UI

**Solutions:**

### Scan Network

```bash
./lightsctl.sh scan
./lightsctl.sh check
```

### Check WiFi Configuration

Ensure WiFi credentials were set correctly during SD card preparation.
Current Raspberry Pi OS manages Wi-Fi with NetworkManager: use `nmcli` or
`./lightsctl.sh wifi-add-network`, not `wpa_supplicant.conf`, which does not
persist.

### Try Direct IP

Check your router's DHCP leases to find the Pi's IP address, then update `PI_HOST` in `.env`.

---

## Web UI Hangs or Doesn't Load

**Symptoms:**
- Browser connects but page never loads
- Spinning wheel forever
- Interface unresponsive

**Solutions:**

### Remove --operate Flag

```bash
./lightsctl.sh ssh
sudo sed -i 's/--operate//' /etc/systemd/system/qlcplus-web.service
sudo systemctl daemon-reload
sudo systemctl restart qlcplus-web
```

### Restart Service

```bash
./lightsctl.sh restart
./lightsctl.sh health
```

---

## Lights Not Responding

**Symptoms:**
- DMX fixtures don't respond
- Scenes don't affect lights
- Everything else works

**Solutions:**

1. **Check Universe Output** — In QLC+ web UI, go to Inputs/Outputs and ensure universe output is enabled
2. **Verify ENTTEC Selection** — Confirm ENTTEC is selected as the output plugin for the correct universe
3. **Check DMX Addresses** — Verify fixture DMX addresses in QLC+ match their physical DIP switch settings
4. **Test DMX Output:**

```bash
./lightsctl.sh test-dmx
```

---

## QLC+ Web UI Loads Blank

**Symptoms:**
- Service is active (`systemctl is-active qlcplus-web` returns `active`)
- Browser connects to port 9999 but shows an empty page
- No fixtures, scenes, or virtual console visible

**Solutions:**

### Check Workspace Version

The most common cause is a workspace saved in QLC+ 5.x format on a Pi running
4.14.1:

```bash
ssh pi@lights.local "head -10 ~/.qlcplus/default.qxw"
```

If you see `<Version>5.x.x</Version>`, the workspace needs converting. See
[[Customization#qlc-workspace-compatibility]] for the full conversion guide.

### Verify Autostart File

QLC+ 4.14.1 ignores symlinks for autostart. Ensure it's a real file:

```bash
ssh pi@lights.local "ls -la ~/.qlcplus/autostart.qxw"
# Should be a regular file (-rw-r--r--), NOT a symlink (l→)
```

Fix with:

```bash
ssh pi@lights.local "cp ~/.qlcplus/default.qxw ~/.qlcplus/autostart.qxw"
sudo systemctl restart qlcplus-web
```

### Probe WebSocket

Verify QLC+ has fixtures loaded in memory:

```bash
ssh pi@lights.local "python3 scripts/debug/probe_qlc_ws.py"
```

If `getChannelsValues` returns zero channels, the workspace didn't load.

---

## USB DMX Device Disconnects

**Symptoms:**
- ENTTEC / FTDI device drops from `/dev/ttyUSB0`
- Chauvet D-Fi hub stops blinking
- `dmesg` shows repeated connect/disconnect messages

**Solutions:**

### Normal Behavior (QLC+ Detaches Kernel Driver)

When QLC+ starts and binds the DMX USB output, it uses `libftdi` which detaches
the kernel `ftdi_sio` driver. The device disappearing from `/dev/ttyUSB*` is
**expected** — QLC+ talks to the chip directly via libusb.

### Random Disconnects (Power Issue on Pi 3)

If the device drops randomly (common on Pi 3 with USB power limits), check
for undervoltage first with `vcgencmd get_throttled` on the Pi: `0x0` is
clean; bits 0/16 mean undervoltage now/since boot. A marginal supply causes
USB dropouts (flicker) and can escalate to hangs. Use an official 5.1 V
supply. To recover the port without a reboot, reset it via sysfs:

```bash
# Find the USB path
grep -l 0403 /sys/bus/usb/devices/*/idVendor
# Reset (replace 1-1.2 with your path)
sudo sh -c 'echo 0 > /sys/bus/usb/devices/1-1.2/authorized && sleep 1 && echo 1 > /sys/bus/usb/devices/1-1.2/authorized'
```

### Ensure USB Permissions

The `libftdi` library needs raw USB access. Add this udev rule:

```bash
# /etc/udev/rules.d/98-ftdi-dmx.rules
SUBSYSTEM=="usb", ATTR{idVendor}=="0403", ATTR{idProduct}=="6001", MODE="0666", GROUP="plugdev"
```

Then reload:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

---

## Still Having Issues?

- [Report an issue on GitHub](https://github.com/gfargo/lights-pi/issues/new)
- Join the community on Discord
