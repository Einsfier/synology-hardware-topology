# Contributing Guide

**English** | [简体中文](./CONTRIBUTING_zh.md)

## 1. Submit Real-Hardware Data (GitHub Issue)

You do not need to write HTML to contribute. SSH into your Synology NAS as `root` (if using a non-root account or hitting permission errors, switch via `sudo -i`) and run the following 3 read-only commands (preferred):

```bash
lspci -PPvv
syno_slot_mapping
ls -al /sys/block/
```

These commands are read-only and do not output your Synology host serial number. Paste `lspci -PPvv` **in full** (do not trim `LnkCap` / `LnkSta`, or links cannot be checked; keeping `DevCtl` additionally provides MPS/MRRS) into the [Hardware Calibration Issue Template](https://github.com/Einsfier/synology-hardware-topology/issues/new?template=hardware-calibration.yml).

**Notes and optional extras** (all read-only sysfs queries): `ls -al /sys/block/` lists `sata*`, `nvme*` and `sdX` together; if `syno_slot_mapping` is unavailable, read each bay's PCI location (BDF + `ataN`/`hostN`) straight from its link path. For NIC → PCI location, optionally add `ls -l /sys/class/net/` (`lspci` has no NIC names). Physical bay numbers and front-panel LAN numbering must be stated separately (e.g. by unplugging one at a time), otherwise they are not inferred.

### Sample Output (`syno_slot_mapping` & `sysfs`)

```text
# syno_slot_mapping
Internal Disk
01: /dev/sata1
02: /dev/sata2
03: /dev/sata3
04: /dev/sata4
Esata port count: 1
Internal SSD Cache:
01: /dev/nvme0n1
02: /dev/nvme1n1

# ls -al /sys/block/
lrwxrwxrwx 1 root root 0 ... /sys/block/sata1 -> ../devices/pci0000:00/0000:00:01.5/0000:08:00.0/ata1/host0/.../block/sata1
lrwxrwxrwx 1 root root 0 ... /sys/block/sata3 -> ../devices/pci0000:00/0000:00:08.2/0000:0a:00.0/ata6/host5/.../block/sata3
```

---

## 2. Contribute a Model Page (Pull Request)

### Deliverables

1. Create a standalone page at `models/<slug>.html` (replace `+` with `plus`, e.g., `models/ds1522plus.html`).
2. Register the model in the `MODELS` array inside `index.html`.

### Page Requirements

- **Self-Contained & Sanitized**: Inline CSS, Canvas 2D, and Vanilla JS with zero external dependencies. Use generic drive labels (`SATA Bay 1`, `M.2 2280 NVMe #1`) and exclude personal hardware identifiers. Copy must stay objective and free of emojis.
- **Data Provenance**: Derive verified models strictly from SSH outputs (`status: 'verified'`). For models compiled from official specs and teardowns (`status: 'inferred'`), clearly mark inferred links/mappings with `*` or `(Inferred)`. Always cite only the three standard sources (`lspci`, `syno_slot_mapping`, `sysfs`; the fallback commands in Section 1 all count as `sysfs`) — do not introduce other commands such as `dmesg` or `ethtool`. For **verified pages**, check every item against the raw output: device cards must include PCI BDF, link (written as `speed + width`, e.g. `PCIe 3.0 x2 (8GT/s, ~1.97 GB/s)`, not raw `LnkCap` text), driver, and optionally `MPS / MRRS` (from `DevCtl`; omit if absent from the output). Anything not covered by the capture (e.g. unattached expansion units, uncaptured physical numbering) is treated as `inferred` and marked `*`; never infer numbering from enumeration order, and exclude user-installed add-in cards. Slots show official specs, not one sample's negotiated speed. Calculate effective unidirectional bandwidth using 8b/10b (PCIe 1.x/2.x) and 128b/130b (PCIe 3.0/4.0).
- **Canvas Visuals & Cards**: Match the dark theme (`#0a0f1a` / `#111827` / `#24324d` / `#38bdf8`) and `1680 × 1025` HiDPI Canvas layout of `models/ds923plus.html`. Keep routing lines clear of all text and draw port badges after links.
  - **SoC card & hover**: Show core/thread count, clock, TDP, RAM config, iGPU presence, DSM platform, and PCIe lane budget.
  - **Device cards**: Use physical roles/locations as card headers (e.g., `Dedicated 10GbE Slot`, `M.2 Bottom Bay · Slot 1`); list only active NAS blocks in on-die peripherals; place exact PCI BDF / `ataX (hostY)` in hover subtitles (`meta.bdf`) and, when `DevCtl` is present, `MPS / MRRS` in the `mps` field for verified models; without `syno_slot_mapping`, label drives by system name (e.g. `sda`) and onboard ports A–D.
- **Interaction & Chrome**:
  - Bilingual (`zh` / `en`) sharing `localStorage` key `syno_topo_lang`.
  - Pointer Events (`pointermove`, `pointerdown`, `pointerleave`) supporting desktop hover, click-to-pin, touchscreen tap-to-inspect, and viewport-clamped tooltips.
  - HiDPI PNG export that clears active highlights and renders `github.com/Einsfier/synology-hardware-topology` at bottom-right (`y = 1012`).
  - Top `.nav-bar`: `← All Models` (`../index.html`) on the left; on the right, highlight only the current model's full name (e.g., `Synology DS1522+`) followed by a data-source badge matching the index page style (`Verified` / `Teardown + Spec`). Hovering or tapping opens an explanation popover (staying open when moving the cursor onto it) stating how the topology was generated; inferred models must list clickable reference summary links (without showing raw URLs; `target="_blank" rel="noopener noreferrer"`), with **official documentation always listed first** and clearly distinguished from community/third-party sources.
  - Minimal footer with the inline GitHub SVG icon + `Einsfier/synology-hardware-topology`.
  - Copy the inline Base64 SVG `<link rel="icon">` from `index.html` and include bilingual (EN + ZH) `<title>`, SEO/Open Graph/Twitter meta tags, and `<noscript>`.

### `index.html` `MODELS` Entry Schema

```js
{
  id: 'ds1525plus',
  name: 'DS1525+',                       // Omit "Synology" prefix
  released: '2025-06',                   // Official release YYYY-MM (list auto-sorts descending)
  line: 'ds-plus',                       // pas | fs | hd | sa | uc | rs-xs | rs-plus | rs-value | ds-xs | ds-plus | ds-value | ds-j
  href: './models/ds1525plus.html',
  status: 'inferred',                    // 'verified' | 'inferred'
  searchText: 'synology ds1525+ ...',
  soc: ['AMD V1500B', 'x86_64 · 4C/8T'], // [Model, Arch · Cores/Threads]; Arch uses bitness-unified labels (`x86_64` | `x86_32` | `ARM64` | `ARM32` | `PowerPC`, keeping specific ISA such as ARMv7/ARMv5 in detail pages); dual-controller models use `{ zh, en }`: zh appends ` 每控制器` (no `/`, never bare `控`), en appends ` / ctrl` (same for pcie/nic/exp)
  pcie: {
    zh: ['16× PCIe 3.0', '10/16 已分配 (x2 Mini 10G)'], // Allocatable PCIe lanes only (external slots and discrete PCIe controllers; on-die SATA/USB/MAC excluded); mixed generations as `24× PCIe 3.0 + 8× 2.0`; use ['—'] if none (no negative phrasing or repeated arch). Line 2 is always `used/total Allocated` (use a range like `6–7/16` if uncertain), with an open slot noted only in trailing parentheses (never the slot alone on line 2)
    en: ['16× PCIe 3.0', '10/16 Allocated (x2 Mini 10G)']
  },
  bays: { zh: ['5 内置', '10 扩展'], en: ['5 Internal', '10 Expansion'] }, // 1-element array if internal-only; omit expansion unit names
  nvme: '2× PCIe 3.0 x2',                // Use '—' if no M.2 slots
  nic: { zh: ['2× 2.5GbE', '10GbE 扩展槽'], en: ['2× 2.5GbE', '10GbE Slot'] }, // Line 1 = all built-in data ports joined with "+" (incl. mixed speeds; never OOB); line 2 = OOB management port and/or optional add-on slots/cards, joined with "+" (1-element array if none)
  exp: { zh: ['2× USB-C (专用)', 'DX525'], en: ['2× USB-C (Proprietary)', 'DX525'] } // [port, unit model]; port = `[N× ]<connector>[ <speed>]` or `[N× ]<connector> (专用)`: connector name (`InfiniBand`, `Mini-SAS HD`, `eSATA`), no generic wording (`Expansion`) or lane notes (`SATAx4`); speed only for single-link connectors, without parentheses (e.g., `eSATA 6Gbps`); multi-lane (`Mini-SAS HD`, `InfiniBand`) and `(专用)`/`(Proprietary)` ports omit it; append the tag only when a standard-named connector carries a Synology-only protocol (USB-C, InfiniBand); `['—']` if unsupported
}
```

### Verification Checklist

- Valid HTML/JS syntax and zero browser console errors.
- Working bilingual switch, hover/touch tooltip clamping, and PNG export (with bottom-right attribution visible).
- Visual screenshot check confirming zero text overlap or line-over-text collisions.

---

## 3. AI Agent Prompt Template

````markdown
Add a new Synology NAS hardware topology page to this repository.

- Target Model: <e.g., Synology DS1522+>
- Target File: models/<slug>.html (e.g., models/ds1522plus.html)
- Verification Status: <verified | inferred>

Instructions:
1. Read `CONTRIBUTING.md`, `models/ds923plus.html`, and `index.html` first.
2. Follow every page, visual, interaction, SEO, and `index.html` `MODELS` schema requirement in `CONTRIBUTING.md`.
3. Generate `models/<slug>.html`, register the model in `index.html`, and complete all verification checks (syntax, console, touch/hover, PNG export, and visual screenshot review).

Hardware Data (omit if inferred from official specs & teardowns):

### `lspci -PPvv`
```text
<PASTE_OUTPUT_HERE>
```

### `syno_slot_mapping`
```text
<PASTE_OUTPUT_HERE>
```

### `ls -al /sys/block/`
```text
<PASTE_OUTPUT_HERE>
```
````
