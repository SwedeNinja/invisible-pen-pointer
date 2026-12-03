# Installation and Recovery Guide

## Invisible Pen Pointer

A Mutter patch that hides the on-screen cursor when using an active pen, while preserving normal mouse and touchpad pointer behaviour.

> [!CAUTION]
> **STOP! READ BEFORE INSTALLING**
>
> This package replaces parts of Mutter, the core GNOME window and compositing manager. An incorrect installation can make your graphical desktop unusable.
>
> **Before proceeding:**
>
> 1. Download and keep the original Fedora rollback RPM packages included in this release.
> 2. Verify the SHA256 checksums of both the modified and original packages.
> 3. Make sure you know how to switch to a text console using `Ctrl + Alt + F3`.
> 4. Read the complete installation and recovery instructions before running any installation commands.
>
> **Do not skip the recovery preparation.**

## 1. Compatibility

**Tested configuration:**

- Fedora Workstation 45
- GNOME / Mutter 51.1
- Wayland
- Microsoft Surface Pro 8
- Surface Slim Pen 2

The prebuilt RPM packages in this release are specifically for Fedora 45, x86_64.

Other distributions, Fedora releases, Mutter versions, Surface devices and pens have not been verified.

**Do not install these packages on another distribution or Fedora release.**

## 2. Release contents

This release contains:

| File | Purpose |
|---|---|
| `mutter-51.1-5.fc45.x86_64.rpm` | Modified Mutter |
| `mutter-common-51.1-5.fc45.noarch.rpm` | Modified common files |
| `SHA256SUMS` | Checksums for modified packages |
| `mutter-51.1-1.fc45.x86_64.rpm` | Original Fedora Mutter package |
| `mutter-common-51.1-1.fc45.noarch.rpm` | Original Fedora common package |
| `SHA256SUMS-ROLLBACK` | Checksums for original packages |

The modified RPM packages are locally built and **unsigned**. The original Fedora rollback packages are signed.

SHA256 checksums help detect file corruption or unexpected changes. They do not independently establish the identity of the publisher.

Only install the modified packages if you trust their source.

## 3. Before installation

Make sure that:

- You are running Fedora Workstation 45.
- Your system uses x86_64.
- The installed Mutter packages are version `51.1-1.fc45`.
- Your session uses Wayland.
- You have downloaded all release files into the same directory.
- You have access to a text console (TTY) if the graphical desktop fails.
- You have a way to restore the original packages.

Check your system:

```bash
cat /etc/fedora-release
uname -m
echo "$XDG_SESSION_TYPE"
rpm -q mutter mutter-common
```

The expected results are Fedora 45, `x86_64`, `wayland`, and Mutter packages at `51.1-1.fc45`.

**Do not proceed if your installed package versions differ.**

## 4. Verify the downloaded files

Open a terminal in the directory containing the downloaded release files.

Verify the modified packages:

```bash
sha256sum -c SHA256SUMS
```

Verify the original rollback packages:

```bash
sha256sum -c SHA256SUMS-ROLLBACK
```

Every listed file must report `OK`.

Also verify the Fedora signatures on the original rollback packages:

```bash
rpm -K mutter-51.1-1.fc45.x86_64.rpm \
mutter-common-51.1-1.fc45.noarch.rpm
```

Both packages must report successful checksum and signature verification.

Do not continue if a verification fails.

## 5. Install the modified packages

Keep the original rollback packages in a safe location.

Run:

```bash
sudo dnf install ./mutter-51.1-5.fc45.x86_64.rpm \
./mutter-common-51.1-5.fc45.noarch.rpm
```

Read the proposed DNF transaction carefully before confirming.

The expected transaction upgrades only:

- `mutter`
- `mutter-common`

If DNF proposes removing unrelated packages, changing other critical components, or performing unexpected operations, cancel the transaction.

After successful installation, reboot:

```bash
sudo reboot
```

## 6. Verify the result

After logging back in, test:

- The active pen still writes and interacts normally.
- The pen cursor is invisible.
- The mouse pointer remains visible and works normally.
- The touchpad pointer remains visible and works normally.
- Pen input works in more than one application.
- The desktop remains stable.

Also test suspend and resume if possible.

If anything important stops working, restore the original packages.

## 7. Recovery

If the graphical desktop becomes unusable:

1. Switch to a text console using `Ctrl + Alt + F3`.
2. Log in with your normal account.
3. Navigate to the directory containing the original rollback RPM files.
4. Restore the original packages:

```bash
sudo rpm -Uvh --oldpackage --replacepkgs \
./mutter-51.1-1.fc45.x86_64.rpm \
./mutter-common-51.1-1.fc45.noarch.rpm
```

5. Reboot:

```bash
sudo reboot
```

This recovery procedure was successfully tested on the project maintainer's Fedora 45 system.

It restores the original Fedora 45 Mutter packages included in this release. It is not a universal recovery procedure for other Fedora versions or distributions.

## 8. Known limitations

The patch currently targets Mutter 51.1.

The following have not yet been verified:

- Other Mutter versions.
- Other Fedora releases.
- Other Linux distributions.
- Other Surface models.
- Other active pens.
- Different GNOME Wayland configurations.

A patch applying successfully does not guarantee correct runtime behaviour.

## 9. Project philosophy

The goal is to make active pen interaction on Linux more natural without sacrificing normal mouse and touchpad operation.

Safety and reversibility are essential.

**Never sacrifice a working desktop just to hide a pointer.**
