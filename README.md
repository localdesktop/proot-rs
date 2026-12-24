# proot-rs

[PRoot](https://proot-me.github.io) in Rust, for arm64. It runs a Linux root filesystem without root, on Android and on Linux.

It comes from [Local Desktop](https://github.com/localdesktop/localdesktop.github.io), an Android app that runs Arch Linux and its desktop with it:

![Arch Linux with its desktop, on an Android device without root](https://raw.githubusercontent.com/localdesktop/proot-rs/main/desktop.webp)

This is not the [`proot-rs` of the PRoot project](https://github.com/proot-me/proot-rs), which is a separate program with the same goal.

## Install

```sh
cargo install proot-rs
```

This installs two programs, `proot-rs` and `proot-rs-loader`. Keep them in the same folder, or set `PROOT_LOADER` to the path of the second.

## Try it

On any arm64 Linux, as a normal user. This downloads Alpine Linux, installs git in it, and changes the owner of a file:

```sh
curl -sL https://dl-cdn.alpinelinux.org/alpine/v3.25/releases/aarch64/alpine-minirootfs-3.25.1-aarch64.tar.gz |
    tar xz --one-top-level=alpine
proot-rs -r alpine --bind=/dev --bind=/proc --bind=/sys --bind=/etc/resolv.conf /bin/sh
```

```text
# id -un
root
# grep PRETTY /etc/os-release
PRETTY_NAME="Alpine Linux v3.25"
# apk add git
( 1/12) Installing brotli-libs (1.2.1-r0)
...
(12/12) Installing git-init-template (2.56.1-r0)
OK: 21.4 MiB in 28 packages
# git --version
git version 2.56.1
# echo hi > a; chown 5:6 a; ln a b; ls -ln
-rw-r--r--    2 5        6                3 Dec 24 07:42 a
-rw-r--r--    2 5        6                3 Dec 24 07:42 b
```

Outside, both files still belong to the user who started it. `apt` in Debian and `pacman` in Arch Linux work the same way.

## Use

```sh
proot-rs -r ./rootfs --bind=/dev --bind=/proc --bind=/sys /bin/sh
```

| Option | |
|---|---|
| `-r PATH` | The root filesystem |
| `--bind=HOST[:GUEST]` | Show a file or folder of the host in there, can be repeated |
| `-w PATH` | The folder to start in, `/` by default |

Always on: programs see themselves as root, with owners and modes that are remembered. Hard links work where Android refuses them, and System V IPC without the kernel's. When the first program ends, the others are ended too.

| Variable | |
|---|---|
| `PROOT_LOADER` | The path of `proot-rs-loader` |
| `PROOT_TMP_DIR` | A writable folder, `/tmp` by default |
| `PROOT_VERBOSE` | 1 for warnings, 2 for programs, 3 for system calls |
| `PROOT_NO_SECCOMP` | Stop at every system call, to find problems with the filter |

## Limits

- Only arm64, both the device and the programs in the root filesystem.
- `strace` and `gdb` don't work inside.
- Hard links are symlinks with absolute paths, so they break when the root filesystem is moved.
- It is not a sandbox. Don't run programs with it that you don't trust.
- On Android, an app can only start programs that came with its APK. Package both as `lib*.so` and set `PROOT_LOADER`.

## License

GPL-3.0-or-later. Based on [PRoot](https://github.com/proot-me/proot), Copyright (C) 2015 STMicroelectronics, and [Termux's fork](https://github.com/termux/proot), both under GPL-2.0-or-later.
