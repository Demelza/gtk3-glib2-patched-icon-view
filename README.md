# gtk3-patched-filechooser-icon-view & glib2-patched-thumbnailer

Patches for GTK3 and Glib2 derived from Dudemanguy's original patch, with a couple fixes (icon zoom level being reset on its own and thumbnails not being properly read from cache) and large performance improvements (thumbnail display/caching moved to a different thread from the window itself).

To build this on Arch and derivatives, simply clone the gtk3-patched-filechooser-icon-view and glib2-patched-thumbnailer repos from the AUR and replace the PKGBUILD and .patch files with the ones from the repo, then compile with 'makepkg -Ccrs'. To install, simply install the resulting .pkg.tar.zst file with 'pacman -U' and reboot.

Tested on a Thinkpad T480 running Artix Linux with Xfce 4.20.

## Update: December 25th, 2026

One particularly bad event happened, not being caused by the patch itself: it seems like GVfs (my system uses 1.62.0, not tested on other versions) causes massive issues with the above patches, because when deleting files from the trash, it checks and deletes metadata one file at a time, even when the file has no metadata. When deleting another folder I was working on for a personal project, comprised of many small files and some larger ones, GVfs completely froze my file manager, file picker, and a few other programs, for 1 HOUR AND 52 MINUTES! WTF.

As a result, I have now included a patch for GVfs that fixes this problem and makes things run normally. It applies the following fixes:
- When emptying trashed directories, metadata cleanup is now batched
- Skips unnecessary metadata cleanup operations for files that are stored without metadata
- Replaces increasingly expensive notification-list searches with a hash table

To use the patch, simply clone the GVfs package repo from your distro's repos (in my case, Artix, it's here: https://gitea.artixlinux.org/packages/gvfs ), and copy the patch file + the PKGBUILD file into that cloned repo, then build it with the same command as the other two patches: 'makepkg -Ccrs'. It'll compile all the GVfs packages, so if you want to know which ones are installed on your system, you can run 'pacman -Qe | grep gvfs' and only install the ones this command returns.

During testing, those changes produced a MASSIVE (quite the understatement) improvement: instead of stalling the programs above for almost 2 entire hours, my logs report absolutely nothing. No stalls, zero bytes written (compared to 1.4GB before), and 167ms of CPU time used. The test folder was 64.4GB in size, and contained 12,082 folders and 181,393 files.