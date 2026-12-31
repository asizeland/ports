# ports/ — the Yakimo seed package tree

A small, deliberately diverse recipe tree (ports-style) used to test
Yakimo on a live system before bootstrap. Selection criteria: cover
different build systems and program kinds. Since the stage-1 bootstrap
work, the tree includes the C library itself: `glibc` is built from
source against the packaged `linux-headers`. What is still borrowed
from the host is the *compiler* — recipes build with the host's gcc
and binutils; packaging the toolchain (binutils, gcc) and rebuilding
it against the packaged glibc is the stage-2 bootstrap.

## Layout

```
<category>/<name>/
  pkg-meta.toml    # metadata, [[source]] pins, [build], [scripts], typed [hooks]
  watch.toml       # optional upstream-version policy
  files/           # optional reviewed source patches and other local inputs
```

A managed `build.system` (`autotools`, `meson`, `cmake`, or `make`) supplies the
normal build/install phases and unpacks the source archive. Custom phases are
inline in `[scripts]`. Every recipe in this tree uses the single-file format.
Yakimo still accepts legacy `source.toml` and external phase files in older
external trees, but defining the same sources or phase in both forms is an
error.

## The set

| Package | Kind | Build style | Notes |
|---|---|---|---|
| sys-kernel/linux-headers | kernel UAPI headers | `make headers` + copy | prerequisite for glibc |
| sys-libs/glibc | C library + loader | autotools (separate build dir) | **the real thing** — `slibdir=/usr/lib` makes /usr/lib the loader's compiled-in default search path; `/lib64/ld-linux` is a symlink |
| sys-libs/libxcrypt | C library | autotools | libcrypt; re-enables sysvinit's `sulogin` |
| sys-libs/zlib | C library | custom `configure` | foundational dep |
| sys-libs/bzip2 | C library + tools | plain Makefile | separate shared-lib target |
| sys-libs/ncurses | C library + data | full autotools | compiles terminfo via its own `tic` |
| sys-libs/readline | C library | autotools | links ncurses (`SHLIB_LIBS`) |
| dev-db/sqlite | library + CLI | autoconf | `[options.fts5]` — `abi_affecting = false` demo |
| dev-lang/lua | interpreter | plain Makefile | `[options.readline]` — `add_deps` demo |
| dev-lang/rust | Rust toolchain | vendor binary repack | official glibc `rustc` + `cargo` + matching `rust-std` |
| sys-apps/less | TUI program | autotools | links ncurses |
| app-misc/nano | TUI editor | autotools | links ncursesw, `--disable-nls` |
| sys-apps/btop | resource monitor | plain Makefile | static libstdc++/libgcc, vendored terminal backend |
| app-misc/fastfetch | system info | cmake (custom) | `BINARY_LINK_TYPE=dlopen`, links libc/libm only |
| sys-apps/man-pages | data only | none (install-only) | exercises the minimal-phase path |
| games-misc/tty-solitaire | game | plain Makefile | ncurses; the distro is meant for gaming after all |
| games-misc/steam | game distribution | vendor install script | Valve launcher tarball; client fetches runtime on first run |
| games-misc/lutris | game launcher | install-only Python | expanded Arch-aligned runtime stack (PyGObject, pycairo, dbus-python, requests/urllib3/certifi, lxml/Pillow/yaml, WebKit2-4.0 fallback via webkitgtk, Python moddb/magic/setproctitle/pypresence/pefile/protobuf, portals, helpers, wine, vulkan-loader, 32-bit GL/Vulkan/TLS/D3D12 libs); lutris --version and LutrisApplication verified non-root under Xvfb + session D-Bus |
| app-misc/wine | compatibility layer | autotools | minimal 64-bit Wine 11.0 built from source (`--enable-win64`) |
| games-misc/proton-ge | compatibility layer | vendor binary repack | GE-Proton in `compatibilitytools.d`; bundled Wine-GE runs 64-bit PE |
| net-im/discord | binary blob | repackaging | `[build] binary = true`; **version pin expires** — bump `pkg-meta.toml` + `source.toml` together |
| app-shells/bash | shell | autotools | the chrootable set's `/bin/sh` equivalent |
| sys-apps/coreutils | core tools | autotools | large configure+compile |
| sys-apps/grep | text tool | autotools | `--disable-perl-regexp` keeps pcre2 out of the closure |
| sys-apps/sed | text tool | managed autotools | single-file `pkg-meta.toml` example |
| sys-apps/gawk | text tool | autotools | |
| sys-apps/tar | archiver | autotools | |
| sys-boot/grub | bootloader | autotools | `i386-pc` legacy BIOS GRUB and module tree |
| sys-fs/dosfstools | FAT tools | autotools | `mkfs.vfat`/`fsck.vfat` for boot/FAT partitions |
| sys-fs/mtools | FAT image tools | autotools | mountless FAT manipulation for boot media |
| sys-apps/gzip | compressor | autotools | |
| sys-apps/xz | compressor + liblzma | autotools | watched via git tags |
| sys-apps/sysvinit | init system | plain Makefile | links libxcrypt (`sulogin`); boots as PID 1 |
| dev-util/pkgconf | pkg-config implementation | autotools | `pkg-config` symlink; meson/autotools dep discovery |
| dev-libs/openssl | TLS/crypto library | custom `Configure` (perl) | `--libdir=lib` — the linux-x86_64 default is lib64 |
| dev-libs/expat | XML parser | autotools | |
| app-misc/ca-certificates | data only | none (install-only) | Mozilla CA bundle at /etc/ssl/certs |
| net-misc/curl | HTTP client + libcurl | autotools | openssl + zlib; CA bundle path pinned at configure |
| net-misc/firefox | web browser | vendor binary repack | official Mozilla release build, `/usr/lib/firefox` + launcher |
| media-libs/alsa-lib | ALSA client library | autotools | `libasound.so.2`; runtime dep of vendor Firefox |
| dev-vcs/git | VCS | plain Makefile | `NO_PERL=1` (perl unpackaged); https remote via packaged curl — proven by a real TLS fetch; phase flags must match (GIT-CFLAGS rebuild trap) |
| sys-apps/util-linux | system tool kit | autotools | mount/blkid/fdisk + libuuid/libblkid/libmount; `--libdir=/usr/lib` (its default /lib is off the loader path); two tools scripts need a shebang repoint |
| sys-apps/iproute2 | network tools | custom configure + Makefile | ip/ss/tc; tc needs bison+flex |
| sys-apps/procps-ng | process tools | autotools | ps/top/free; `CC='gcc -std=gnu99'` is forced by its configure, so stdbool.h is force-included |
| sys-fs/e2fsprogs | ext4 tools | autotools (separate build dir) | mkfs.ext4/e2fsck; uses util-linux's libuuid/libblkid |
| net-misc/openssh | SSH client+server | autotools | no PAM; sshd runtime setup is a live-system step |
| dev-lang/python3 | interpreter | autotools | ssl/ctypes/zlib/expat modules link the packaged libs |
| dev-libs/libffi | C library | autotools | python3 ctypes + glib |
| dev-util/meson | build system | install-only | python3 payload + relocatable wrapper (works live and in the sandbox) |
| dev-util/ninja | build tool | bootstrap script (C++) | `-static-libstdc++` — no packaged libstdc++ until stage 2 |
| dev-libs/pcre2 | regex library | autotools | glib's regex backend |
| dev-libs/glib | C utility library | meson | the first meson consumer in the tree |
| dev-libs/gobject-introspection | introspection tools | meson | `g-ir-scanner`, `libgirepository-1.0` and base GLib typelibs |
| dev-python/pygobject | Python bindings | meson | `import gi` against GLib's `girepository-2.0`, with pycairo overrides |
| dev-python/pycairo | cairo Python bindings | meson | `import cairo` + `py3cairo.h`/`py3cairo.pc` |
| dev-python/pillow | Python imaging library | setuptools | `PIL.Image` with JPEG/PNG/FreeType support for Lutris |
| dev-python/lxml | XML/HTML Python bindings | setuptools | `lxml.etree` against packaged libxml2 2.14 + libxslt; pre-generated C sources |
| dev-python/dbus-python | D-Bus Python bindings | meson | `import dbus` and `dbus.mainloop.glib` |
| sys-apps/file | MIME/file-type lib + tool | autotools | `libmagic.so.1` + `magic.mgc`; used by Lutris magic detection |
| dev-libs/vulkan-headers | Vulkan headers/registry | cmake | headers, `vk.xml`, `Vulkan::Headers` CMake config |
| dev-libs/vulkan-loader | Vulkan loader | cmake | `libvulkan.so.1` minimal headless WSI loader |
| sys-libs/lib32-glibc | 32-bit C runtime | autotools | `/usr/lib32` 32-bit libc + `/lib/ld-linux.so.2` from source glibc |
| dev-libs/icu | Unicode/ICU libraries | autotools | shared `libicuuc`/`libicui18n`/`libicudata` for HarfBuzz-ICU and WebKit |
| dev-libs/libgpg-error, libgcrypt | crypto/error libraries | autotools | LibGcrypt for WebKit's required Gcrypt dependency |
| dev-libs/libpsl | public suffix list library | meson | `libpsl` with built-in PSL data; required by libsoup 2 |
| net-libs/libsoup | HTTP client library (2.4 API) | meson | `libsoup-2.4` + `Soup-2.4` typelib for `webkit2gtk-4.0` |
| gnome-base/glib-networking | GIO TLS modules | meson | GnuTLS backend (`libgiognutls`) for libsoup HTTPS |
| media-libs/libwebp | WebP codec libraries | cmake | `libwebp`, `libwebpdemux`, `libwebpmux` shared libraries |
| dev-libs/libxslt | XSLT library | autotools | `libxslt`/`libexslt` without Python bindings or crypto plugin |
| dev-util/unifdef | C preprocessor conditional tool | plain Makefile | `unifdef` binary required by WebKit's CMake configure |
| dev-lang/ruby | Ruby interpreter | autotools | Ruby 3.3 for WebKit's IDL/binding build scripts |
| net-libs/webkitgtk | Web browser engine (GTK 3, API 4.0) | cmake | `libwebkit2gtk-4.0` and `WebKit2-4.0` typelib via `USE_SOUP2` |
| x11-apps/xrandr, sys-apps/pciutils, media-libs/mesa-utils | display/GPU CLI helpers | autotools/Makefile/meson | `xrandr`, `lspci`/`libpci`, `glxinfo` used by Lutris |
| app-arch/7zip, cabextract, unzip, innoextract | archive/installer extractors | Makefile/autotools/cmake | `7z`, `cabextract`, `unzip`, `innoextract` CLI tools for Lutris/winetricks |
| dev-libs/boost | Boost C++ subset | b2 | shared filesystem/system/program_options/iostreams/date_time libs for innoextract |
| games-misc/winetricks | Wine prefix helper | shell script | `winetricks` script with extract/HTTP runtime deps |
| dev-python/evdev | Linux input Python bindings | setuptools | `evdev`/`UInput` C extensions for Lutris joypad support |
| dev-python/{pefile,protobuf,pypresence,python-magic} | Python pure wheels | wheel extract | PE icon parsing, protobuf, Discord RPC IPC and libmagic ctypes wrapper |
| dev-python/{lxml,pillow,...} plus {cffi,pycurl,curl-cffi,brotli,setproctitle,xxhash} | Python C/native extensions | setuptools/wheel | libffi/libcurl/Brotli/PE extensions and static libcurl-impersonate wheel |
| dev-python/{curl-adapter,moddb,beautifulsoup4,soupsieve,typing-extensions,six,python-xlib,pycparser,pkgconfig} | Python helper wheels | wheel extract | `moddb`/`curl_adapter` import chain and `python-xlib` pure-Python X11 client |
| sys-apps/dbus | message bus | meson | system bus; NM talks to wpa_supplicant over it |
| sys-apps/kmod | kernel module tools | meson | modprobe/insmod in /usr/sbin; PKCS#7 via openssl |
| sys-fs/eudev | device manager | autotools | libudev + udevadm |
| dev-libs/gmp | bignum library | autotools | `CC="cc -std=gnu17"` — GCC 15's C23 default rejects its K&R configure probes |
| dev-libs/nettle | crypto primitives | autotools | gnutls backend |
| dev-libs/libtasn1 | ASN.1 library | autotools | ships asn1Parser (p11-kit's build needs it on PATH) |
| dev-libs/p11-kit | PKCS#11 glue | meson | trust paths pinned at the packaged CA bundle |
| dev-libs/libunistring | Unicode library | autotools | gnutls dep |
| net-libs/gnutls | TLS library | autotools | `--disable-cxx` (libtool's C++ hardcode probing misfires in the sandbox); trust store pinned at /etc/ssl/certs |
| dev-libs/libnl | netlink library | autotools | wpa_supplicant's nl80211 driver |
| dev-libs/jansson | JSON library | autotools | NM config parsing |
| net-libs/libndp | IPv6 ND library | hand-compiled | upstream ships git checkouts without configure; single-TU library built directly (soname from its version-info) |
| net-wireless/wpa_supplicant | Wi-Fi auth daemon | .config + Makefile | defconfig + `CONFIG_TLS=openssl`; D-Bus activation file installed |
| net-misc/networkmanager | network daemon | meson | sysvinit/eudev profile: no systemd/polkit, keyfile plugin, internal DHCP, gnutls crypto |
| sys-devel/make | build tool | autotools | |
| sys-apps/diffutils | diff tools | autotools | |
| sys-apps/findutils | find/xargs | autotools | |
| sys-devel/patch | patch tool | autotools | 2.8 — 2.7.6's gnulib predates GCC 15 |
| sys-devel/m4 | macro processor | autotools | 1.4.20 — first C23-clean release |
| sys-devel/bison | parser generator | autotools | runs m4 at runtime |
| sys-devel/flex | scanner generator | autotools | runs m4 at runtime |
| sys-devel/gperf | perfect-hash generator | autotools (C++) | `-static-libstdc++` like ninja |
| sys-devel/gettext | message catalogs | autotools | iconv runtime probe skipped (seed glibc lacks EUC-JP gconv); libtool CXX-tag fallback forced (2.5.4 silently builds static-only otherwise); `--disable-openmp` (no libgomp in the tree) |
| sys-devel/mpfr | FP library | autotools | gcc dep |
| sys-devel/mpc | complex FP library | autotools | gcc dep |
| sys-devel/binutils | assembler + linker | autotools (out-of-tree) | `--disable-gprofng` (libtool C++ link probe misfires in the sandbox) |
| sys-devel/gcc | compiler | autotools (out-of-tree) | C/C++, `--disable-bootstrap`; ships libgcc/libstdc++ — retires ninja/gperf's static-C++ workarounds |
| sys-devel/dkms | kernel-module build manager | shell + Makefiles | real DKMS 3.3.0; invoked by `pkg` after driver/kernel activation |
| sys-apps/openrc | service manager | meson | dependency-ordered services; no runlevels enabled by default |
| sys-devel/bc | build calculator | autotools | kernel build dependency; no readline/libedit |
| dev-libs/elfutils | ELF tools + libraries | autotools | libelf/objtool support for kernel builds |
| app-arch/zstd | compressor + library | Makefiles | extracts NVIDIA run archives; gzip/xz support declared |
| sys-kernel/linux | kernel + modules | kernel Kbuild | configured 6.19.14-yakimo kernel and external-module build tree |
| sys-firmware/intel-microcode | CPU firmware | install-only payload | cumulative normal Intel microcode set; no caveats directory |
| sys-firmware/amd-microcode | CPU firmware | install-only payload | AMD `amd-ucode/` microcode blobs from linux-firmware |
| sys-firmware/amd-gpu-firmware | GPU firmware | install-only payload | `amdgpu/` blobs from linux-firmware |
| sys-firmware/ath-wifi-firmware | Wi-Fi firmware | install-only payload | `ath10k`/`ath11k`/`ath12k` blobs from linux-firmware |
| sys-firmware/mediatek-wifi-firmware | Wi-Fi firmware | install-only payload | MediaTek Wi-Fi blobs from linux-firmware |
| net-wireless/iw | Wi-Fi tool | plain Makefile | nl80211 CLI linked against libnl |
| sys-apps/lm-sensors | hardware monitoring | plain Makefile | libsensors + `sensors` CLI (bison/flex from toolchain farm) |
| x11-base/xorgproto, xorg-macros, xcb-proto | X11 build metadata | meson/autotools | protocol and macro packages for the X11 stack |
| x11-base/xorg-server | X display server | meson | Xorg and Xvfb; GLX/DRI, XKB, udev, and proprietary-driver support |
| x11-libs/* | X11 client and rendering libraries | autotools/meson | XCB, Xlib and extensions, toolkits, fonts, keyboard and input libraries |
| media-libs/mesa | OpenGL + Vulkan implementation | meson | crocus + softpipe + llvmpipe (LLVM 19.1.7 shared) and lavapipe Vulkan ICD (swrast); vulkaninfo llvmpipe Vulkan 1.3 device and GLX llvmpipe OpenGL 4.5 verified |
| x11-drivers/xf86-input-libinput | Xorg input driver | autotools | mouse, keyboard, and touchpad input through libinput |
| x11-apps/xinit, xauth, xterm | session tools and terminal | autotools | working `startx` launch path and Xauthority setup |
| sys-auth/shadow | login/user tools | autotools | `login`, `su`, `passwd`, user/group tools; uses linux-pam stacks |
| sys-auth/consolekit | session tracker | autotools (pre-configured) | ConsoleKit2 daemon + `ck-launch-session`; matches polkit ConsoleKit backend |
| x11-apps/xdm | X display manager | autotools | PAM service `xdm`, built-in greeter, ConsoleKit-wrapped `Xsession` |
| x11-libs/gtk3 | GUI toolkit | meson | GTK 3 X11 backend, accessibility, MIME data, and base icon theme |
| dev-python/mako, markupsafe, packaging, pyyaml | build-time Python modules | install-only | Mesa's template, version, and YAML build requirements |
| dev-python/setuptools | Python packaging tooling | install-only wheel | pure-Python wheel into site-packages; meson Python module check |
| dev-python/{certifi,distro,requests,urllib3,idna,charset-normalizer} | pure-Python HTTP/config modules | install-only wheel | pinned PyPI wheels into site-packages for Lutris runner imports |
| x11-drivers/nvidia-drivers | proprietary GPU driver | vendor run archive + Kbuild | RTX 4070-capable 595.112.07; kernel modules, Xorg driver, and GLX extension |
| sys-apps/base-files | filesystem hierarchy | install-only | standard directories, compatibility links, locked system accounts, and NSS configuration; no machine-specific configuration |
| xfce-base/xfce4-meta | complete XFCE 4.20 desktop | meta-package | session, panel, window manager, Thunar, settings, terminal, notifications, power, screensaver, thumbnails, and removable-media integration |
| x11-misc/adwaita-icon-theme | icon theme | autotools (pre-rendered PNGs) | Adwaita 42.0 icons/cursors; matches default XFCE IconThemeName |
| sys-power/pm-utils | power-management helper scripts | custom | `pm-is-supported` and `pm-suspend`/`pm-hibernate` used by XFCE fallback |
| sys-auth/linux-pam, polkit | authentication and authorization | meson | restrictive PAM policy and D-Bus authorization; no passwordless rules |
| sys-power/upower, sys-fs/udisks, gnome-base/gvfs | desktop device services | meson/autotools | power/storage desktop services without systemd; our gvfs build uses local VFS with udisks2/gudev volume monitors disabled, unit tests pass and gio mount/info/list over session D-Bus verified |

| dev-libs/json-glib | JSON GLib library | meson | GObject JSON parser; meson tests pass |
| media-libs/libsndfile, media-libs/fluidsynth | audio file / SoundFont synth | meson/cmake | libsndfile ctest pass; fluidsynth make check pass and non-silent MIDI-to-WAV render via libsndfile verified |
| games-misc/gamemode, games-misc/lib32-gamemode | GameMode client libraries | meson | 64/32-bit client libraries; daemon omitted (no libsystemd/elogind on distro); 64/32-bit client load tests pass |
| dev-util/dbus-test-runner, dev-python/python-dbusmock | D-Bus test harness | autotools / wheel | dbus-test-runner make check 31 tests pass (incl 16 expected XFAIL); Python dbusmock test module |
| dev-libs/libdbusmenu, dev-libs/libayatana-appindicator | D-Bus menu / Ayatana tray | autotools / cmake | libdbusmenu 13/13 tests pass + GI typelib tests pass; Ayatana typelib installed and 3 upstream suites (dbus, status, unit) pass, while test-libappindicator-fallback fails deterministically (Item 20s unfallback timeout, also outside sandbox) |
| dev-lang/llvm, sys-devel/spirv-headers | LLVM runtime libs / SPIR-V headers | cmake | LLVM 19.1.7 shared runtime for Mesa llvmpipe/lavapipe; SPIRV-Headers ctest pass |
| media-libs/vkd3d, media-libs/lib32-vkd3d | D3D12-to-Vulkan translation | autotools | 64-bit make check pass against lavapipe and vkd3d_create_instance VkInstance verified; 32-bit make check pass and 32-bit libvkd3d-shader API call pass |
| sys-fs/fuse3, media-libs/pipewire | FUSE3 / PipeWire | meson | pipewire 50/50 meson tests pass + live daemon pw-cli socket roundtrip; fuse3 lib + fusermount3 + upstream test helpers built (kernel FUSE mount returns EPERM inside rootless userns on this host) |
| media-libs/gstreamer, media-libs/gst-plugins-base | GStreamer core + base plugins | meson | gstreamer 108 suites in build + dataurisrc 5/5 outside; gst-plugins-base 104 suites in build + libs_tag 17/17 outside; merged plugin scan patched so gst-launch video/audio pipelines pass without env overrides |
| net-libs/xdg-desktop-portal, x11-libs/xdg-desktop-portal-gtk | XDG desktop portals + GTK backend | meson | live session D-Bus tests: portal name owned, 21 interfaces, Settings.Read and FileChooser.OpenFile verified via GTK backend under Xvfb (upstream pytest suite disabled: requires Flatpak/umockdev/pytest-dbusmock harness) |
| dev-libs/lib32-gmp, dev-libs/lib32-nettle, dev-libs/lib32-libtasn1, net-libs/lib32-gnutls, sys-libs/lib32-zlib, sys-libs/lib32-expat | 32-bit math/TLS/zlib libs | autotools | lib32-gnutls TLS 1.3 loopback handshake and encrypted ping/pong exchange verified |
| media-libs/lib32-mesa, media-libs/lib32-libglvnd, dev-libs/lib32-vulkan-loader, sys-apps/lib32-dbus, 32-bit X11/libdrm recipes, dev-libs/lib32-cross-dev | 32-bit X11/GL/Vulkan/D-Bus stack | meson/cmake | 32-bit GLX llvmpipe/softpipe OpenGL 3.3 render, 32-bit Vulkan loader instance, and 32-bit GameMode client calls verified; lib32-cross-dev provides offline -m32 sysroot |
| dev-lang/perl-json | Perl JSON module | Makefile.PL | pure-Perl JSON 4.10 for vkd3d generator scripts; upstream make test pass |
| dev-python/pytest, iniconfig, pluggy, pygments, sortedcontainers, hypothesis, cbor2, pyzstd | Python test/serialization stack | wheel / setup.py | live pytest + hypothesis property test passes (2 passed); cbor2 and pyzstd upstream suites pass plus roundtrips verified |
| games-misc/umu-launcher | umu/Proton launcher | zipapp repack | official umu-launcher zipapp; umu-run --version and --help verified |
| x11-apps/xgamma | X11 gamma client | autotools | links X11/Xxf86vm and queries VidMode cleanly; Xvfb lacks XFree86-VidModeExtension so live gamma set needs real Xorg |

The **chrootable set** (bash through xz above): with
them installed, the root can be chrooted into (`arch-chroot`-style,
after mounting /proc /sys /dev) and testing continues inside —
`e2e/ports.sh` proves this with a bwrap chroot-equivalence run, and
goes one step further: with `sysvinit` installed it boots the tree's
`/sbin/init` as PID 1 inside a user namespace and verifies the inittab
sysinit action runs. The **sys-devel set** closes the loop: `ports.sh`
finishes by compiling and running C and C++ programs with the packaged
gcc+binutils inside that same chroot — the root can rebuild itself.

The hardware section checks the kernel image, module metadata, microcode
files, and NVIDIA userspace without a GPU. It cannot prove that Intel
microcode was applied or that an RTX 4070 initializes; those checks require
the physical machine. NVIDIA modules are built through DKMS after package
activation. A driver change rebuilds every installed kernel; a new kernel
rebuilds every installed DKMS driver. Logs are kept under `/var/log/pkg/`.
Module signing and removal/undo cleanup are not implemented yet.

The desktop section builds X11, GTK3, the full XFCE session, and its local
storage and authorization stack. Through `startx`, Xauth, Xvfb, and private
session and system D-Bus buses, it runs Xterm, a compiled GTK window, Xfwm4, the panel, Xfdesktop,
Xfsettingsd, and Xfce Terminal. It also sends an XFCE notification, generates a
real PNG thumbnail through Tumbler, and checks UPower, Polkit, UDisks, and GVfs
clients without mounting a device. Mesa uses its softpipe renderer. These tests
validate recipes, activation, caches, compiler, services, and client libraries;
they do not prove physical display/GPU operation, active-session authorization,
screen unlocking, suspend, or removable-media mounting.

## Testing one recipe directly

A new or changed recipe does not need a generated repository during development:

```sh
export PKG_ROOT=/tmp/yakimo-recipe-test
pkg fetch ./ports/app-misc/my-package/pkg-meta.toml
pkg build --no-cache ./ports/app-misc/my-package
pkg install --recipe-tree ./ports ./ports/app-misc/my-package/pkg-meta.toml
```

Relative source paths in `pkg-meta.toml` or legacy `source.toml` are resolved
from the recipe directory, and their SHA-256 is checked on every build.
`--recipe-tree` resolves dependencies from the given ports, flat, or generated
repository tree. Alternatively, pass several local recipe directories together
when they depend on one another. Local recipes and trees have no repository
attestations, so Yakimo prints a warning while retaining the hash, sandbox, and
linkage checks.

## Turning the tree into a repository

Use this flow to test the complete tree or prepare repository contents:

```sh
# 1. Download the pinned upstream sources.
sh ports/fetch-distfiles.sh /path/to/distfiles

# 2. Build a signed local repo (also stages recipes/ with commits).
cargo run --offline -p pkg-repo --example ports2repo -- \
    /path/to/repo http://127.0.0.1:8778 --distfiles /path/to/distfiles ports

# 3. Serve it.
python3 -m http.server 8778 --directory /path/to/repo &

# 4. Install recipes into a root and sync.
sh ports/install.sh /path/to/repo            # honors $PKG_ROOT
pkg key trust-root /path/to/repo/root.json
pkg sync
pkg install lua less tty-solitaire
```

> The generated repo uses deterministic **test keys** — it is for
> localhost and pre-bootstrap testing, not distribution.

Adding a package: copy the closest existing recipe, set the manifest, and add
an embedded `[[source]]` pin (`sha256sum` the tarball). A managed build system
may make that the only file you need. Test the recipe by directory path as above. Use the four repository steps when you need to test the complete tree
or publish it. Recipe rules to keep in mind: dependencies are additive-only,
options are declared booleans exported as `PKG_OPT_<NAME>`, every source needs a
SHA-256 pin, and the scanner cross-checks soname linkage against declared `link`
deps.

## Keeping versions current (watch.toml)

Recipes always pin an exact version plus a distfile SHA-256 — that pin
is what makes builds reproducible and what the attestation chain signs,
so there is deliberately no "latest" version grammar a client could
follow. What *is* automated is the bump itself: a recipe may carry a
`watch.toml` describing how to poll its upstream, and

```sh
ports/watch.sh           # report which recipes are behind upstream
ports/watch.sh --apply   # bump version + embedded or legacy source pin
```

walks the tree and reports (or applies) available updates — the same
role Debian's `uscan` plays for `debian/watch`. `--apply` fetches the
new distfile to compute its hash and rewrites exact occurrences of the
old version in `[scripts]` and `[dkms] version` so hardcoded untar/cd
paths follow the bump. Recipes with multiple `[[source]]` pins are
refused by `--apply` and must be bumped by hand. Every bump is a
complete, reviewable tree change that flows through the normal
attestation path; always verify bumped recipes with `pkg build` or
`pkg install` before publishing.

`watch.toml` is flat TOML:

```toml
type = "git-tags"                     # or "release-regex"
url = "https://github.com/madler/zlib.git"
tag_prefix = "v"                      # git-tags: stripped from tag names
regex = 'lua-([0-9.]+)\.tar\.gz'      # release-regex: group 1 = version
stable_regex = '^[0-9]+\.[0-9]+(\.[0-9]+)?$'   # optional filter
url_template = "https://zlib.net/fossils/zlib-{version}.tar.gz"
filename_template = "..."             # optional staged-distfile name
```

Keep `stable_regex` anchored (`^...$`) so release candidates, nightly
tags, and non-version tags are excluded. Three recipes intentionally
have **no** watch.toml: `sqlite` (its archive URL uses a concatenated
version form — 3.45.3 → 3450300 — that a regex poll can't map back
without a transform hook), `discord` (the vendor deletes old tarballs
and publishes no version listing; the pin there is expiry-prone by
nature and must be bumped by hand), and `openssh` (portable releases
use a `10.6p2` suffix that is not a valid Yakimo `Version`).
