<div align="center">

# Voxtype on Omarchy

### Press a key. Speak. Release.

Local push-to-talk dictation for Linux.<br/>
Whisper-quality transcription. No cloud. No subscription. No telemetry.

<br/>

**The fix for voxtype on modern kernels and Arch Linux.**<br/>
<sub>If your built-in microphone went silent after a kernel update — this is the guide.</sub>

</div>

---

## Why this exists

On a class of modern Alder&nbsp;Lake and Raptor&nbsp;Lake laptops — Razer&nbsp;Blade, several Lenovo and ASUS models, and others where the BIOS ships a zero-byte NHLT ACPI table — recent Linux kernels load the wrong SOF audio topology and the built-in microphone goes silent. Voxtype runs, the daemon listens, the hotkey fires — and Whisper transcribes only `"you"` from silence.

This guide is the end-to-end fix. It walks you from a fresh [Omarchy](https://omarchy.org) (or any modern Arch + Hyprland) install to working push-to-talk dictation in under fifteen minutes, including [the kernel module workaround](#the-dmic-fix) that brings the internal DMIC back to life on affected hardware.

You hold **Right&nbsp;Control**. You speak. You release. Your words land at the cursor as if you had typed them. Everything runs locally. The model lives on your disk. Your microphone never leaves the room. There is no account, no quota, no terms of service. The sentence ends when you let go.

<br/>

---

## What you get

<table>
<tr><td><strong>Engine</strong></td><td><a href="https://voxtype.io">Voxtype</a> daemon, GPU-accelerated, model on disk</td></tr>
<tr><td><strong>Hotkey</strong></td><td>Right&nbsp;Control — push-to-talk, configurable</td></tr>
<tr><td><strong>Status bar</strong></td><td>Waybar icon: idle, recording, transcribing</td></tr>
<tr><td><strong>Audio</strong></td><td>System default source — auto-prefers headset when plugged in</td></tr>
<tr><td><strong>Latency</strong></td><td>~1&nbsp;s per sentence on a modern laptop GPU</td></tr>
<tr><td><strong>Model</strong></td><td><code>small.en</code> by default; switch to <code>large-v3-turbo</code> for accuracy</td></tr>
</table>

<br/>

---

## Compatibility

This guide is written for **Omarchy** (Hyprland, Waybar, PipeWire). It will work on most Wayland Arch setups with minor adaptation. The DMIC troubleshooting section specifically targets laptops with **empty BIOS NHLT** — common on Razer Blade and several other Alder&nbsp;Lake / Raptor&nbsp;Lake notebooks.

| Tier | What |
|------|------|
| **Tested** | Omarchy 3.5+, kernel 6.19, Razer Blade 17 (2022), NVIDIA RTX 30-series |
| **Should work** | Any Omarchy / Arch + Hyprland + PipeWire system with a working microphone |
| **Likely needs the DMIC fix** | Alder&nbsp;Lake / Raptor&nbsp;Lake laptops where the BIOS exposes a 0-byte `/sys/firmware/acpi/tables/NHLT` |

<br/>

---

## Quick start

```bash
omarchy-voxtype-install
```

That's it for a default Omarchy install. The script installs the `voxtype-bin` AUR package, downloads the Whisper model (~150&nbsp;MB), sets up the systemd user service, and restarts Waybar.

Default hotkey out of the box: `Super + Ctrl + X` (toggle).<br/>
Continue below to switch to **Right Control push-to-talk** and add the polish.

<br/>

---

## Setup

### 1 &nbsp; Install

```bash
omarchy-voxtype-install
```

Verify:

```bash
voxtype --version
systemctl --user status voxtype.service
```

The service should report `active (running)`. If you have an NVIDIA or AMD GPU, voxtype will use Vulkan automatically — confirm with `journalctl --user -u voxtype.service | grep -i vulkan`.

<br/>

### 2 &nbsp; Hotkey: Right Control, push-to-talk

The default toggle binding is fine, but push-to-talk on a single modifier is faster for short dictations and avoids accidental hot-mic. Edit `~/.config/voxtype/config.toml`:

```toml
[hotkey]
enabled = true
key = "EVTEST_97"      # Right Control
mode = "push_to_talk"
```

Find the keycode for any other key with:

```bash
sudo evtest
```

Press the key you want, copy the `EVTEST_<n>` value, paste into the config. Restart the daemon:

```bash
systemctl --user restart voxtype.service
```

<br/>

### 3 &nbsp; Status bar icon

Omarchy's default Waybar config already includes the `custom/voxtype` module. If you've installed a third-party Waybar theme that omits it, add this to `~/.config/waybar/config.jsonc`:

```jsonc
"custom/voxtype": {
  "exec": "omarchy-voxtype-status",
  "return-type": "json",
  "format": "{icon}",
  "format-icons": {
    "idle":         "",
    "recording":    "󰍬",
    "transcribing": "󰔟"
  },
  "tooltip": true,
  "on-click":       "omarchy-voxtype-model",
  "on-click-right": "omarchy-voxtype-config"
}
```

Place `"custom/voxtype"` in your `modules-left`, `modules-center`, or any group. The icon is intentionally invisible at idle and appears in your accent color while recording, with a different glyph during transcription.

```bash
omarchy-restart-waybar
```

<br/>

### 4 &nbsp; Audio source

Voxtype reads from the system default source. On Omarchy that's whatever PipeWire decides — usually the laptop's built-in microphone, or a headset if one is connected. To be deliberate:

```bash
pactl list sources short            # see what's available
pactl set-default-source <name>     # set it for this session
```

To make a choice persistent across reboots, drop a wireplumber rule. The example below makes any **Apple EarPods** automatically take priority when plugged in, falling back to the internal mic when unplugged:

```bash
mkdir -p ~/.config/wireplumber/wireplumber.conf.d
cat > ~/.config/wireplumber/wireplumber.conf.d/51-headset-priority.conf <<'EOF'
monitor.alsa.rules = [
  {
    matches = [
      { node.name = "~alsa_input.usb-Apple__Inc._EarPods.*" }
    ]
    actions = {
      update-props = {
        priority.driver  = 2000
        priority.session = 2000
      }
    }
  }
]
EOF
systemctl --user restart wireplumber.service
```

Adapt the `node.name` regex to match your headset; check `pactl list sources short` for the exact string.

<br/>

---

## Use it

Open any text field. Hold **Right&nbsp;Control**. Say a sentence. Release.

The Waybar icon shows you what's happening:

| Glyph | State |
|-------|-------|
| *(none)* | Idle |
| 󰍬 | Recording |
| 󰔟 | Transcribing |

Click the icon to switch model. Right-click to open the config.

<br/>

---

## The DMIC fix

> *Skip this section if your built-in microphone already works.*

Some laptops — including the **Razer Blade 17 (2022)** and several other Alder&nbsp;Lake / Raptor&nbsp;Lake models — ship with a BIOS that exposes a **zero-byte NHLT ACPI table**. The Linux SOF (Sound Open Firmware) driver depends on this table to discover the digital MEMS microphone (DMIC) array. With an empty NHLT, the driver loads `sof-hda-generic-2ch.tplg` (analog HDA only — no DMIC routing). PulseAudio still exposes a "Digital Microphone" source, but no audio ever flows through it.

The symptom: voxtype works perfectly with a headset, but with the internal mic it transcribes only `"you"` or `"Thanks for watching!"` — Whisper's signature hallucinations on silence.

### Diagnosis

Check whether your BIOS exposes NHLT data:

```bash
ls -l /sys/firmware/acpi/tables/NHLT
sudo wc -c /sys/firmware/acpi/tables/NHLT
```

If the file is **0 bytes**, you have this problem. Confirm by checking which topology the kernel loaded:

```bash
journalctl -k -b 0 | grep "Topology file:"
```

If the line ends with `sof-hda-generic-2ch.tplg` (no `-pdm1`), that's the wrong topology for a machine with DMICs.

### The fix

Two kernel module parameters tell SOF to load a topology file *with* the PDM/DMIC graph included, and to read the NHLT data from the topology blob instead of the empty BIOS table:

```bash
sudo tee /etc/modprobe.d/sof.conf <<'EOF'
# Workaround for empty BIOS NHLT on Razer Blade 17 (2022) and similar laptops.
# Without these, the kernel loads sof-hda-generic-2ch.tplg and the built-in
# DMIC array is silent.

options snd_sof tplg_filename=sof-hda-generic-2ch-pdm1.tplg
options snd_sof_intel_hda_common sof_use_tplg_nhlt=1
EOF
```

Confirm modprobe parses both options:

```bash
modprobe --show-config snd_sof | grep tplg_filename
modprobe --show-config snd_sof_intel_hda_common | grep sof_use_tplg_nhlt
```

Bundle the new options into the initramfs / UKI. Omarchy's `mkinitcpio.conf` includes the `modconf` hook by default, so:

```bash
sudo mkinitcpio -P
```

Reboot.

### Verify

After reboot:

```bash
journalctl -k -b 0 | grep "Topology file:"
# expect: ... sof-hda-generic-2ch-pdm1.tplg
```

Record a few seconds of speech directly from the source and check the levels:

```bash
DEFAULT=$(pactl get-default-source)
timeout 5 parecord --device="$DEFAULT" /tmp/test.wav
ffmpeg -hide_banner -i /tmp/test.wav -af volumedetect -f null - 2>&1 \
  | grep -E "mean_volume|max_volume"
```

You should see `max_volume` between roughly **−10&nbsp;dB and −3&nbsp;dB** during normal speech, with no `histogram_0db` line (clipping). If yes, voxtype will work.

### Recovery

If the modprobe options break audio entirely, your safety nets are:

- **`linux-lts`** — install with `sudo pacman -S linux-lts linux-lts-headers` *before* applying the fix. Limine will offer it as a boot entry.
- **Limine snapshots** — Omarchy's `limine-snapper-sync` automatically preserves the previous kernel as a btrfs snapshot. Choose it from the boot menu.
- **Edit cmdline at boot** — Limine lets you press `e` on a menu entry to edit kernel parameters, so you can disable the option for one boot.

To remove the workaround entirely:

```bash
sudo rm /etc/modprobe.d/sof.conf
sudo mkinitcpio -P
sudo systemctl reboot
```

<br/>

---

## Troubleshooting

### Voxtype only types `you` or `Thanks for watching!`

Whisper's hallucinations on silent or near-silent audio. Three causes, in order of likelihood:

1. **No audio reaching the mic.** See [The DMIC fix](#the-dmic-fix) above. Check default source levels with the `parecord` + `ffmpeg -af volumedetect` snippet.
2. **Audio clipping.** If `max_volume` is `0.0 dB` and `histogram_0db` shows thousands of saturated samples, lower the source volume with `wpctl set-volume @DEFAULT_AUDIO_SOURCE@ 1.0` (or use `alsamixer` for hardware-level controls like `Mic Boost` and `Dmic0`).
3. **Wrong default source.** `pactl get-default-source` and verify it's the mic you expect. Pin a specific source with the wireplumber rule shown earlier.

### Hotkey doesn't trigger

Check that voxtype detected your keyboard:

```bash
journalctl --user -u voxtype.service -b 0 | grep "Listening for"
```

You should see a line like `Listening for KEY_RIGHTCTRL ... on N device(s)` with N ≥ 1. If `N = 0`, the daemon couldn't open `/dev/input/event*` — typically a permissions issue. Most Omarchy installs handle this with the `input` group; confirm with `groups | grep -q input`.

### Waybar icon doesn't change

The `custom/voxtype` module relies on `voxtype status --follow`, which is a streaming exec. If your bar got reloaded out of order, restart it:

```bash
omarchy-restart-waybar
```

If the module is missing entirely (third-party theme), add the snippet from [Setup §3](#3----status-bar-icon).

### After a kernel update, the DMIC stops working again

The module options live in `/etc/modprobe.d/sof.conf` and are baked into the UKI on every `mkinitcpio -P` run, which happens automatically on kernel updates via Pacman hooks. So this should be persistent. If something does regress, re-run `sudo mkinitcpio -P` and reboot.

If a future kernel fixes BIOS NHLT autodetection upstream, the two options become harmless redundancy. You can remove the file safely.

<br/>

---

## Configuration reference

### Files this guide touches

| Path | What |
|------|------|
| `~/.config/voxtype/config.toml` | Hotkey, model, audio device, output mode |
| `~/.config/waybar/config.jsonc` | `custom/voxtype` module |
| `~/.config/wireplumber/wireplumber.conf.d/51-headset-priority.conf` | Auto-prefer headset when connected |
| `/etc/modprobe.d/sof.conf` | DMIC topology workaround (only if needed) |

### Useful commands

| Command | What |
|---------|------|
| `omarchy-voxtype-install` | One-shot install on Omarchy |
| `omarchy-voxtype-config` | Open config in editor |
| `omarchy-voxtype-model` | Switch Whisper model interactively |
| `omarchy-voxtype-remove` | Uninstall |
| `voxtype status` | Daemon state (idle / recording / transcribing) |
| `voxtype setup --download` | (Re-)download a model |
| `systemctl --user restart voxtype.service` | Restart the daemon |

<br/>

---

## Credits

- [Voxtype](https://voxtype.io) — the daemon doing the heavy lifting.
- [Whisper](https://github.com/openai/whisper) — the speech-recognition model.
- [whisper.cpp](https://github.com/ggerganov/whisper.cpp) — the runtime.
- [Omarchy](https://omarchy.org) — the opinionated Arch + Hyprland distro this guide assumes.
- [Sound Open Firmware](https://thesofproject.github.io/) — the DSP stack at the heart of the DMIC fix.

<br/>

---

<div align="center">

<sub>Made on a Razer Blade with too much patience for empty ACPI tables.</sub>

</div>
