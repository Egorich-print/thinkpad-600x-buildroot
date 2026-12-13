# Карта документации — thinkpad-600x-buildroot

> Обновлено: 2026-12-01. Сгенерировано `Tools/project-scaffold.py`.
> Правило: новый документ появляется здесь в тот же день.

## Вход в проект

| Документ | Заголовок | Размер | Когда читать |
|---|---|---|---|
| `AMNEZIA.md` | Amnezia VPN 5.0.1.5 — feasibility report | 2 KB | — |
| `ARCHITECTURE.md` | Architecture | 7 KB | — |
| `BENCHMARKS.md` | Benchmarks | 4 KB | — |
| `BUILD.md` | Build instructions | 6 KB | — |
| `CDE.md` | CDE 2.5.3 — build & runtime integration | 4 KB | — |
| `DECISIONS.md` | Decision Log | 13 KB | — |
| `DEPLOY.md` | Physical deployment — ThinkPad 600X | 2 KB | — |
| `EXECUTIVE_SUMMARY.md` | Executive summary — ThinkPad 600X Linux workstation | 5 KB | — |
| `HARDWARE.md` | Hardware matrix — IBM ThinkPad 600X 2645-4EU | 3 KB | — |
| `INDEX.md` | Карта документации — thinkpad-600x-buildroot | 3 KB | — |
| `INSTALL.md` | INSTALL — ThinkPad 600X (2645-4EU) | 11 KB | — |
| `LOCALE.md` | Language / locale | 4 KB | — |
| `MEMORY.md` | Memory measurements (QEMU, -m 64M, Pentium III TCG) | 4 KB | — |
| `NEOMAGIC.md` | NeoMagic MagicGraph 256ZX — 2D hardware acceleration: findings | 4 KB | — |
| `NEOMAGIC_ACCELERATION.md` | NeoMagic — acceleration integration & validation matrix | 3 KB | — |
| `NEOMAGIC_ARCHITECTURE.md` | NeoMagic 2D acceleration — architecture & X11 integration plan | 4 KB | — |
| `NEOMAGIC_BENCHMARKS.md` | NeoMagic — benchmarks (design + results placeholder) | 1 KB | — |
| `NEOMAGIC_HARDWARE.md` | NeoMagic MagicGraph 256ZX (NM2360) — Hardware | 4 KB | — |
| `NEOMAGIC_HISTORICAL.md` | NeoMagic — historical sources, XAA, and licenses | 4 KB | — |
| `NEOMAGIC_PHYSICAL_TEST.md` | NeoMagic — physical ThinkPad 600X test & benchmark plan | 2 KB | — |
| `NEOMAGIC_REGISTER_MAP.md` | NeoMagic MagicGraph 256ZX (NM2360) — Register Map | 9 KB | — |
| `OPTIMIZATION.md` | Optimization profile | 7 KB | — |
| `RELEASE.md` | RELEASE — IBM ThinkPad 600X minimal CDE workstation | 10 KB | — |
| `STATUS.md` | Status / resume state | 12 KB | — |
| `TAILSCALE.md` | Tailscale — feasibility report | 2 KB | — |
| `X11.md` | X11 / NeoMagic — root cause, fix, and the acceleration reality | 5 KB | — |

## adr/

| Документ | Заголовок | Размер | Когда читать |
|---|---|---|---|
| `ADR-001-target-toolchain.md` | ADR-001 — Target platform & toolchain | 1 KB | — |
| `ADR-002-kernel-612-lts.md` | ADR-002 — Kernel base: Linux 6.12 LTS | 1021 B | — |
| `ADR-003-init-userspace.md` | ADR-003 — Init / userspace: BusyBox init, devtmpfs + mdev | 685 B | — |
| `ADR-004-display-x11.md` | ADR-004 — Display: Xorg + legacy neomagic DDX, RELRO helper preload | 1 KB | — |
| `ADR-005-live-boot-initramfs.md` | ADR-005 — Live media boot via initramfs + overlayfs | 2 KB | — |
| `ADR-006-on-device-installer.md` | ADR-006 — On-device HDD installer | 3 KB | — |
| `ADR-007-input-drivers.md` | ADR-007 — X input without udev: classic mouse/kbd drivers | 1 KB | — |
| `ADR-008-audio-cs46xx.md` | ADR-008 — Audio: Crystal CS46xx with fetched non-free firmware | 1 KB | — |
| `ADR-009-autologin-cde.md` | ADR-009 — Auto-login root and auto-start CDE on the console | 1 KB | — |
| `ADR-010-rust-infeasible.md` | ADR-010 — Rust rejected for the Pentium III (SSE2 baseline) | 1 KB | — |
| `README.md` | ADR index — ThinkPad 600X Buildroot | 1 KB | — |

## Куда писать

- Журнал сессии / handoff → `docs/history/YYYY-MM-DD-<тема>.md`
- Решение → `docs/adr/NNNN-<слаг>.md`
- Текущее состояние → `STATUS.md` (новое сверху)
