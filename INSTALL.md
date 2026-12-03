# Installation and Recovery Guide

## Invisible Pen Pointer: SP8 and Beyond

This document describes the intended installation, verification and recovery process for the Invisible Pen Pointer Mutter patch.

**Important:** The current patch has been tested on Fedora Workstation 45, GNOME/Mutter 51.1, running on a Surface Pro 8 with a Surface Slim Pen 2.

Other distributions, Mutter versions and Surface devices have not yet been verified.

Do not assume that a patch which applies successfully will necessarily behave correctly on another system.

---

## 1. Before installation

Always identify the target system before making changes.

Check:

- Linux distribution and release.
- Installed GNOME and Mutter versions.
- Display protocol (Wayland or X11).
- Device model and pen model.
- Whether Mutter is installed through RPM, DEB, Flatpak or another packaging system.

The patch modifies Mutter itself. It is not a kernel module or a standalone application.

**Never install an RPM built for a different distribution or release.**

## 2. Compatibility verification

The current patch targets Mutter 51.1.

Before attempting to apply it:

1. Obtain the matching Mutter source code.
2. Keep an untouched copy of the source tree.
3. Test patch application using a dry run.
4. Review all four modified source files.
5. Build the patched Mutter packages.
6. Verify that the build completes successfully.

A successful dry run only confirms that the patch applies to the source tree. It does not guarantee a successful build or correct runtime behaviour.

## 3. Build and packaging

The patch should be applied and built using the target distribution's supported packaging process whenever possible.

For Fedora, the tested implementation was packaged as:

- `mutter-51.1-5.fc45.x86_64`
- `mutter-common-51.1-5.fc45.noarch`

These packages were built locally from patched Mutter 51.1 sources.

Do not distribute these Fedora 45 RPM packages as universal installation files.

A separate build should be produced and tested for each supported distribution and release.

## 4. Pre-installation safety checklist

Before installing a modified Mutter package:

- Confirm that the original distribution packages can be restored.
- Record the currently installed Mutter package versions.
- Keep the original package files or ensure that the distribution repositories are accessible.
- Keep a working terminal or TTY recovery route available.
- Ensure that the system can be restarted and accessed without the graphical desktop.
- Never remove the original distribution packages as a preparation step.

Do not proceed if a reliable recovery path is unavailable.

## 5. Recovery procedure

If the modified Mutter package causes problems:

1. Switch to a text console using `Ctrl + Alt + F3`.
2. Log in using your normal account.
3. Ensure that the system has access to the appropriate package repositories or previously saved original packages.
4. Restore the distribution's original Mutter packages using its package manager.
5. Reboot and verify that the graphical session works again.

For Fedora, package restoration may be performed using DNF to synchronize the installed Mutter packages with the distribution repositories.

The exact recovery command must be confirmed against the installed package versions and available repository versions before execution.

**Do not blindly downgrade packages or remove dependencies.**

If recovery through the package manager is unavailable, use the distribution's documented recovery procedure or a previously saved known-good package set.

## 6. Post-installation verification

After installation and reboot, verify:

- Pen input works normally.
- The visible pen cursor is hidden.
- Mouse pointer behaviour is unchanged.
- Touchpad pointer behaviour is unchanged.
- GNOME applications remain functional.
- The system can suspend, resume and restart normally.

Test more than one application before considering the installation successful.

## 7. Known limitations

The current implementation has been verified on one hardware and software configuration.

The following remain to be investigated:

- Compatibility with other Mutter versions.
- Compatibility with other Surface models.
- Compatibility with other active pens.
- Behaviour on other Linux distributions.
- Possible differences between GNOME Wayland configurations.

## 8. Project philosophy

The goal is to make pen interaction on Linux more natural without sacrificing normal mouse and touchpad operation.

Safety and reversibility are essential.

Every supported configuration should have a documented installation method and a tested recovery procedure.

**Never sacrifice a working desktop just to hide a pointer.**
