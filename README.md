# AM5 Bare-Metal Proxmox Bring-Up

Teardown, clean, thermal re-baseline, and Proxmox VE install on an AM5 desktop repurposed as a networking/Linux lab host.

**Status:** Phase 0 complete (backups, BIOS capture, Windows thermal baseline). Phases 1–6 pending.

## Hardware

| Component | Model | Notes |
| --- | --- | --- |
| Case | Lian Li dual-chamber | Glass front/side panels |
| Motherboard | ASUS ROG STRIX B650E-F GAMING WIFI | AM5, 2.5G LAN, BIOS `1616` (`05/16/2023`) |
| CPU | AMD Ryzen 9 7900X | 12C, Radeon 610M iGPU, 65 W Eco Mode limits |
| RAM | 64 GB DDR5 | `4800 MHz` (`Ai Overclock Tuner = Auto`, EXPO off) |
| Cooler | Lian Li AIO | Pump set to `Full Speed` in BIOS |
| GPU | ZOTAC GeForce RTX 3060 Ti LHR | 200 W power limit; zero-RPM idle |
| PSU | Corsair RM850 (850 W, modular) | Use only its own modular cables |

## Storage & Cutover Rule

| Role | Model | Interface | Rule |
| --- | --- | --- | --- |
| Backup (single copy) | Seagate BarraCuda `ST2000DM008` (2 TB) | SATA | Keep untouched; disconnect before Proxmox install |
| Target OS | Samsung 970 EVO Plus (2 TB) | `M.2_2` NVMe | Wipe for Proxmox VE |

## Phase 0 Snapshot

### Guardrails
* Verified BitLocker is off before BIOS or hardware changes.
* Copied two Windows profiles with `robocopy`: `3.1 GB` (`672/672`, `0` failed) and `30.6 GB` (`57,787` files, `9` failed — locked `NTUSER.DAT`).
* Excluded reinstallable program trees, proxy cache, `AppData`, and `.ollama` weights on purpose.
* Captured 15 BIOS screens before teardown.

### BIOS Baseline
* **Virtualization:** `SVM Mode = Enabled`; `IOMMU = Auto` (flip only if doing passthrough).
* **Power cap:** Manual PBO (`PPT 87,800 mW`, `TDC 75,000 mA`, `EDC 150,000 mA`, `Scalar 1X`, Boost Override `Disabled`) — overrides `Ai Tweaker` PBO.
* **Boot:** `Fast Boot = Enabled` (disable before USB install); `Secure Boot` = `Other OS` / `Custom`.
* **Lanes:** `M.2_3 / PCIEX16_2 = Auto` (shared lanes if adding another NVMe).

### Thermal Baseline (Windows, ~22 °C ambient)

| Test (10 min) | Before | After (Phase 5) | Delta |
| --- | --- | --- | --- |
| CPU idle (`Tctl/Tdie`) | `53.2 °C` (`47.5 °C` avg), `40 W` | TBD | TBD |
| CPU load (`OCCT CPU`) | `61.9 °C`, `89 W` | TBD | TBD |
| GPU idle | `35.4 °C` (`46.2 °C` hotspot), `8 W`, fans off | TBD | TBD |
| GPU load (`OCCT 3D Adaptive`) | `73.4 °C` (`87.8 °C` hotspot), `199 W`, `2,190 rpm` | TBD | TBD |

Short bursty loads hit `~5.4 GHz` / `1.45 V` / `70–74 °C`; excluded from the steady-state table.

## Lab Limits (vs. Production Rack)
* Single non-redundant PSU, non-ECC DDR5, no out-of-band BMC (`IPMI`/`Redfish`).
* Backup currently has one copy; do not repurpose the Seagate for VM storage until a second copy exists.
