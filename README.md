# The development repo for mainline RV1103 support

In this repo I develop RV1103 support for mainline linux kernel and mesa teflon userspace support.

## How to run

## Files

- `linux/` submodule, patched based on drm-misc-next and [rk3576 series v19](https://lore.kernel.org/lkml/cover.1797916149.git.gahing@gahingwoo.com/) rebase picks
- `mesa/` submodule, patched based on mesa main branch
- `buildroot/` to build a sysroot
- `app/` the example tflite app to test
- `Makefile` to build all above

4 patch series branches should later be rebased to each maintainer trees
