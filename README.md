# 🧠 Momo - Helwan Linux Smart Diagnostics Tool

**Author:** Saeed Badrelden · **License:** GPL-3.0 · **Platform:** Linux (Arch / Helwan Linux) · **Version:** 1.2.0

Momo is a text-based (curses TUI) diagnostic tool. Every test ends with a **verdict - OK / WARN / FAIL -
and a plain-language summary**, so you don't have to read raw tool output to know if your machine is healthy.

```bash
sudo momo        # recommended: SMART, NVMe, memtester, hdparm and kernel log need root
```

## ✨ What's new in 1.2.0

* **Verdict engine** - SMART attributes (bad/pending sectors, temperature, CRC errors), NVMe wear/spare/media
  errors, temperatures, memory errors, packet loss, latency, disk fullness, battery wear, kernel hardware errors.
* **Quick Health Check (`F`, ~1 minute)** and **Full Diagnosis (`A`)** - both finish with a **report**
  (TXT + HTML) containing an overall verdict and recommendations, saved in `~/.momo/reports/`.
* **Log browser (`L`)** - view and delete logs, mark any two runs of the same test and **compare** them
  (metrics marked BETTER / WORSE, plus an output diff). Each new run is also automatically compared with the
  previous run of the same test.
* **Settings (`S`)** - ping / mtr targets, **iperf3 server list with automatic fallback**, folder and size for
  the safe disk tests. Values are validated and saved in `~/.momo/config.json`.
* **Safe disk tests** - *Disk Write Speed* and *Disk Random R/W* use a temporary **file** (always deleted, even if you stop
  the test). Raw disks are only ever **read**.
* **SMART on every disk** in batch mode (not only the first one).
* New tests: System Overview, Battery Health, Kernel Errors (dmesg), Failed Services (systemd), Top Processes,
  Disk Speed (hdparm).
* Stability: Q/S really kills the test (whole process group), UI never freezes, results stay on screen and are scrollable,
  no sudo password prompt inside the TUI, Ctrl+C is safe.

## 🧩 Tests and how they are judged

| Test | Tool | WARN / FAIL when |
| --- | --- | --- |
| System Overview, RAM Details, CPU Info, Swap, Top Processes | uname, cat, lscpu, swapon, ps | information only |
| RAM Usage | free | < 10 % available (WARN), swap > 80 % used (WARN) |
| RAM Stress / Endurance, CPU Stress | stress-ng | non-zero exit (FAIL) |
| Memtester 512M (x5) | memtester | any `FAILURE` line (FAIL) |
| Memory Speed | sysbench | < 1000 MiB/s (WARN) |
| Smart Status | smartctl | health ≠ PASSED, `FAILING_NOW` (FAIL); reallocated/pending/uncorrectable sectors (WARN, FAIL at 100 / 10); CRC errors; temp ≥ 55 / 65 °C |
| NVMe Smart Info | nvme | critical warning, media errors, spare < threshold, ≥ 90 % life used (FAIL); ≥ 80 % used, ≥ 70 °C (WARN) |
| Disk IOPS (Fio) | fio | read-only random read on the raw disk; < 50 IOPS (WARN), I/O errors (FAIL) |
| Disk Speed (hdparm) | hdparm | buffered read < 30 MB/s (WARN) |
| Disk Write Speed / Random R/W (Safe File) | fio | temporary file in the folder set in Settings |
| Disk Usage | df | fullest filesystem ≥ 90 % (WARN) / 95 % (FAIL) |
| Sensors | sensors | ≥ 80 °C (WARN) / 90 °C (FAIL) |
| Battery Health | /sys/class/power_supply | < 70 % of design capacity (WARN) / < 50 % (FAIL) |
| Kernel Errors | dmesg / journalctl | any error (WARN); disk/RAM/filesystem/MCE errors (FAIL) |
| Failed Services | systemctl | any failed unit (WARN) |
| Network Ping | ping | packet loss (WARN), 100 % loss / DNS failure (FAIL), avg > 150 ms (WARN) |
| Network Bandwidth | iperf3 | no server reachable (FAIL) - change servers in Settings |
| Network Path Quality | mtr | last-hop loss > 0 (WARN), ≥ 20 % (FAIL) |

## ⌨️ Keys

| Key | Action |
| --- | --- |
| ↑ ↓ / Home / End | Move |
| Enter | Run selected item |
| **F** | Quick Health Check |
| **A** | Run all tests (full diagnosis) |
| **L** | Log browser: Enter view · **C** mark two logs to compare · D delete · X clear marks |
| **S** | Settings |
| **Q / S** (while a test runs) | Stop the test |
| ↑ ↓ PgUp PgDn End (while running / viewing) | Scroll / follow output |
| Q | Quit |

## 📁 Files

```
~/.momo/logs/       one log per test run (output + verdict + metrics)
~/.momo/reports/    report_<date>.txt / .html from batch runs
~/.momo/config.json durations + settings
~/.momo/tmp/        temporary file for safe disk tests (auto-deleted)
```
(When running with `sudo`, `~` is `/root`.)

## 🧩 Dependencies

```bash
sudo pacman -S stress-ng memtester sysbench smartmontools hdparm lm_sensors fio iperf3 mtr nvme-cli
```
Missing tools are shown as `[MISSING]` and are skipped in batch runs.

## 🔒 Safety notes

* Raw disks are never written to. The only write tests use a temporary file and need free space (checked first).
* Stress, endurance and memtester tests load the machine heavily - make sure cooling is fine and save your work.
* The default iperf3 servers are public and may change or disappear; set your own (e.g. a server on your LAN) in Settings.

> © 2025 Helwan Linux. Proudly made in Egypt 🇪🇬
