# Invisible Pen Pointer: SP8 and Beyond

**A GNOME Mutter patch for hiding the visible pen cursor while preserving normal mouse and touchpad operation.**

## The problem

On Microsoft Surface devices running Linux with GNOME on Wayland, using the Surface Pen can result in an unwanted visible pointer following the pen.

For drawing, handwriting and note-taking, this creates an unnecessary visual distraction and an unnatural interaction experience.

## The solution

This project provides a patch for GNOME Mutter that hides the visible cursor associated with tablet-tool input while preserving normal mouse and touchpad cursor behaviour.

The patch modifies four Mutter source files:

- `clutter/clutter/clutter-actor.c`
- `src/wayland/meta-wayland-tablet-tool.c`
- `src/backends/meta-sprite.c`
- `src/wayland/meta-wayland-seat.c`

The current implementation is provided as a unified diff patch.

## Verified test environment

The patch has been successfully built, installed and tested in the following environment:

| Component | Tested configuration |
|---|---|
| Device | Microsoft Surface Pro 8 |
| Pen | Microsoft Surface Slim Pen 2 |
| Distribution | Fedora Workstation 45 |
| Desktop | GNOME 51.1 |
| Display protocol | Wayland |
| Mutter | 51.1, custom Release 5 |
| Kernel | linux-surface 7.3.6 |

## Verified behaviour

On the tested system:

- The visible pen cursor disappears.
- Pen input remains fully functional.
- The normal mouse cursor remains visible and functional.
- Touchpad operation remains unaffected.
- The behaviour works across the GNOME desktop and applications.

## Patch compatibility

The current patch was developed against Mutter 51.1.

It applies successfully to a clean Mutter 51.1 source tree.

Other Mutter versions have not yet been tested. The underlying code paths may exist in other versions, but compatibility must be verified before applying the patch.

## Installation and recovery

Installation and recovery guidance is available in [INSTALL.md](INSTALL.md).

The guide describes the build and installation process, compatibility checks, and recovery considerations. It is currently intended as guidance rather than a fully validated, general-purpose installation procedure.

No installation should be attempted without checking the target Mutter version and distribution packaging first.

## Latest release

The first public release is available here:

[Invisible Pen Pointer v0.1.0](https://github.com/SwedeNinja/invisible-pen-pointer/releases/tag/v0.1.0)

The release includes the patched Mutter RPM packages for Fedora 45,
the original Fedora packages for rollback, and SHA256 checksum files.

## Related work

A related Linux-Surface discussion concerns pen cursor behaviour under KDE/KWin:

[Linux-Surface issue #2250](https://github.com/linux-surface/linux-surface/issues/2250)

This project addresses GNOME Mutter rather than KDE/KWin.

## Project goals

- Share the working solution with the Linux-Surface community.
- Explore compatibility with additional Surface devices and Mutter versions.
- Provide safe installation and recovery instructions.
- Investigate whether the change could eventually be accepted upstream by GNOME Mutter.

## Current status

**Working prototype: tested on Surface Pro 8 with Surface Slim Pen 2.**

Community testing and review are welcome.

**Project:** Invisible Pen Pointer: SP8 and Beyond

---

## License

This project and its patch are distributed under
the GNU General Public License, version 2 or any later version
(GPL-2.0-or-later), consistent with the licensing terms
of the modified Mutter source files.

See [LICENSE](LICENSE) for the full license text.

## Search keywords

Surface Pro 8, Surface Pro Linux, Surface Slim Pen 2,
Surface Slim Pen 2 cursor fix, Surface Pen cursor fix,
invisible pen cursor, hide pen cursor,
GNOME pen cursor, GNOME Wayland tablet, Mutter patch,
Fedora Surface, Linux Surface pen.
