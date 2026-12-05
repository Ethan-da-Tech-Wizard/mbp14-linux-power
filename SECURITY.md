# Security Policy

## Scope

This repository contains root-installed system configuration files (`udev`, `libinput`, `modprobe.d`, `sysctl.d`, `systemd` units) and Python/Shell utilities for managing power limits, fan floors, and touchpad stability on the 2017 MacBook Pro (`MacBookPro14,1`) running Linux.

Security-relevant areas include:
- Privilege boundaries in root installers (`install-system.sh`, `scripts/install_power_root_unit.sh`) and root-owned policy files (`/etc/mbp14/power-policy.json`).
- Input clamping and fail-closed defaults in `scripts/power_policy.py` and `scripts/mbp14_power_apply.py`.
- Read-only guarantees in `scripts/power_stability.py`.

## Supported Versions

Only the latest commit on the `main` branch is actively maintained and supported.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities privately via GitHub Security Advisories:
- Go to the repository **Security** tab -> **Advisories** -> **Report a vulnerability**.

Please include:
- Affected file(s) and line numbers.
- Reproduction steps or proof-of-concept.
- Expected impact (e.g., privilege escalation, unsafe sysfs write, path/command injection).

We will acknowledge reports within 72 hours and work on a fix promptly.
