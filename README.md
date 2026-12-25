# PEACE OS

A Linux-powered operating-system project with a custom PEACE desktop and applications.

## Project direction

PEACE OS is moving from the original custom-kernel prototype toward a Debian-based Linux distribution. The original prototype is being preserved as a reference while the Linux foundation and PEACE desktop are developed separately.

## Development principles

- Preserve the original prototype before changing or replacing components.
- Keep source code separate from generated build artifacts and disk images.
- Build and test incrementally in QEMU before attempting installation on physical hardware.
- Document each subsystem so the work also develops practical operating-systems engineering skills.

## Planned architecture

- Linux kernel and Debian userspace
- PEACE desktop environment and system utilities
- Hardware support, networking, storage, audio, and security
- Application management
- Later compatibility work for selected Windows and Android applications

## Initial import

The original `Peace.zip` prototype should be retained under `backups/` and its extracted source placed under `legacy-prototype/`. Generated `.o`, `.bin`, disk-image, and log files should not be mixed into the maintained source tree; keep them in a separate release/build-artifacts area only when needed.

## Status

Repository initialized. The original prototype import and Linux-based build system are the next steps.
