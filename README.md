# gtk3-patched-filechooser-icon-view & glib2-patched-thumbnailer

Patches for GTK3 and Glib2 derived from Dudemanguy's original patch, with a couple fixes (icon zoom level being reset on its own and thumbnails not being properly read from cache) and large performance improvements (thumbnail display/caching moved to a different thread from the window itself).

To build this on Arch and derivatives, simply clone the gtk3-patched-filechooser-icon-view and glib2-patched-thumbnailer repos from the AUR and replace the PKGBUILD and .patch files with the ones from the repo, then compile with 'makepkg -Ccrs'. To install, simply install the resulting .pkg.tar.zst file with 'pacman -U' and reboot.

Tested on a Thinkpad T480 running Artix Linux with Xfce 4.20.
