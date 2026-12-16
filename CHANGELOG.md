[//]: # ($FrauBSD: bhotkeys-lid-state/CHANGELOG.md 2026-12-15 17:21:58 -0800 Devin Teske $)

# Changelog

Newest first. Each section is a git tag; the bullets are what landed
in that tag (from the previous tag, or from the start of the
repository for 1.0).

## 1.4 (2026-12-15)

- Support FreeBSD 15 lid states (`NONE` or `S1`-`S5` from
  `hw.acpi.supported_sleep_state`); the sleep side writes `S3`
- When suspend-to-idle is not a lid state, a default of `s0ix` writes
  `S3`; `s0ix` and `suspend-s0ix` fail and leave the toggle side unchanged
- Show the sleep glyph for an S-state reply (`S1` through `S5`)

## 1.3.2 (2026-10-17)

- Provide OSD feedback to user when lid-switchd service is not running
- Simplify lid-wake-toggle script
- Adjust whitespace in rc.d/lid-switchd[.in]
- Create lid-switchd service pidfile 0644
- Provide OSD feedback to user when lid-switchd socket is unwritable

## 1.3.1 (2026-10-09)

- fix typo in lid-switchd(8)

## 1.3 (2026-10-09)

- installing the package creates group `lid_switchd`; the rc
  script no longer creates it

## 1.2 (2026-10-05)

- man pages for `lid-wake-toggle`, `lid-policy`, and `lid-switchd`
- `lid-switchd` accepts either `suspend_to_idle` or `s2idle` and applies the
  name `kern.power.supported_stype` lists
- at start, `lid-switchd` keeps the live `hw.acpi.lid_switch_state`; the boot
  value belongs in `sysctl.conf`
- `lid_switchd_switch_state` chooses the toggle sleep side, `s0ix` or `s3`;
  `s3` uses `fw_suspend` (`s2mem` on older kernels)

## 1.1 (2026-10-04)

- `lid-switchd` socket group is `lid_switchd`, not `wheel`

## 1.0 (2026-10-03)

- `lid` plugin: Super+Z runs lid-wake-toggle; offered at the greeter
