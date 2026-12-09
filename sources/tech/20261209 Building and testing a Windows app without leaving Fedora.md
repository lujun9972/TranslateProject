[#]: subject: "Building and testing a Windows app without leaving Fedora"
[#]: via: "https://fedoramagazine.org/building-and-testing-a-windows-app-without-leaving-fedora/"
[#]: author: "Igor Giamoniano https://fedoramagazine.org/author/igorgbr/"
[#]: collector: "lujun9972/lctt-scripts-1705972010"
[#]: translator: " "
[#]: reviewer: " "
[#]: publisher: " "
[#]: url: " "

Building and testing a Windows app without leaving Fedora
======

![][1]

Tulip Nebula. Image by DKovich [cropped]

At home, my wife (whom I have not yet converted to Linux) needed to lock the Windows keyboard for a few minutes, and the options in the Microsoft Store were all paid. I decided to write the app myself. The catch: I only program on Linux.

That is how KeyPause was born: a keyboard locker written in Rust, with a tray icon and a Ctrl+Alt+L shortcut. Creation was entirely on Fedora, from the first cargo new to the final .exe.

Windows only ran inside a virtual machine, as a test target. Fedora was the base for everything.

### Cross-compiling with Fedora packages

My first mistake was running rustup target add. There is no rustup here: Rust came from dnf, and Fedora packages the Windows target separately. It takes two packages using this command:

```

    sudo dnf install rust-std-static-x86_64-pc-windows-gnu mingw64-gcc

```

The Rust standard library compiled for the Windows target is rust-std-static-x86_64-pc-windows-gnu. mingw64-gcc is the MinGW-w64 linker, part of the toolchain that produces Windows binaries on Linux.

With that, the build works as usual:

```

    cargo build --target x86_64-pc-windows-gnu
    cargo build --release --target x86_64-pc-windows-gnu

```

The main dependency is the windows crate, which exposes the Win32 API. Features are enabled one at a time as needed: Win32_UI_WindowsAndMessaging for the window and the hook, Win32_UI_Shell for the tray, Win32_System_LibraryLoader for loading the icon. It is a large crate, and compiling only what you use makes a difference in build time.

### Icons embedded in the .exe

The package mingw64-gcc brings in x86_64-w64-mingw32-windres, the MinGW resource compiler. With it, you can embed icons in the .exe without any Windows tool.

In Cargo.toml, the embed-resource crate is added as a build dependency and compiles keypause.rc, which lists the icons. The icons themselves are generated with Python and Pillow, also on Fedora. (The original plan was to draw them in an image editor, however, Claude did a fairly decent job in Python.)

### Test with a Windows 11 VM using virt-manager

To test, I created a Windows 11 VM with QEMU/KVM and virt-manager using these packages:

```

    sudo dnf install @virtualization swtpm edk2-ovmf
    sudo systemctl enable --now libvirtd
    sudo usermod -aG libvirt $USER

```

To take effect, libvirt requires that you log out and back in.

The VM had 8 GB of RAM, 4 vCPUs, a 64 GB qcow2 disk, and the default libvirt NAT network, which puts the host at 192.168.122.1.

#### Windows 11 has two gotchas

##### First Gotcha

Windows 11 requires UEFI with Secure Boot and TPM 2.0. When creating the VM, check "Customize configuration before install" and make sure the firmware is OVMF with Secure Boot (the secboot variant) and that a TPM is emulated by swtpm (CRB model, version 2.0).

![Selecting the OVMF firmware with Secure Boot \(secboot\) in virt-manager][2]

![An emulated TPM, CRB model, version 2.0][3]

##### Second Gotcha

virt-manager warns that the emulator may not have search permission on the ISO path. The VM runs as the qemu user, which cannot traverse your home directory. Answering "Yes" applies an ACL to the folders in the path. The alternative is to move the ISO to /var/lib/libvirt/images/, which also avoids SELinux denials.

Inside the VM, I installed SPICE Guest Tools and enabled Developer Mode.

### The bridge between Fedora and the VM: http.server

#### Moving the application

To get the compiled binary into the Windows VM, the simplest solution was Python's built-in HTTP server running on Fedora, with Edge running inside the VM downloading the files. Zero configuration: Python already ships with Fedora, and Edge already ships with Windows. No shared folder (virtiofs requires WinFsp and virtio drivers on Windows), no Samba, no SSH.

(If you are old school, you are probably thinking: "back in my day, this was not that simple." I call it the ecosystem growing up.)

There is one firewalld detail: virbr0, the VM network interface, sits in the libvirt zone, which blocks ports by default. Without opening the port, the VM cannot reach the server:

```

    sudo firewall-cmd --zone=libvirt --add-port=8000/tcp

```

The rule lasts until reboot. To make it permanent, use --permanent and then --reload. It opens the port only to the VM network, not to the outside network.

#### Moving the icons

Here I came across the most annoying bug of the project. The new icons did not show up in the VM. Comparing file sizes, I saw the VM was receiving a 15,068,559-byte .exe instead of the 15,117,825-byte one.

The cause: I had started the server after a cd into a build folder that Cargo recreated when I added build.rs. The process was running in the old, by then deleted, directory. The fix is the -d option, which resolves the path on every request:

```

    python3 -m http.server -d target/x86_64-pc-windows-gnu/debug

```

A similar problem: Edge was serving a cached version. The fix was to add the version to the URL using ?v=N and change N on every build.

One problem remained unsolved: Ctrl+V between Fedora and the VM did not work, even with the SPICE agent running. My suspicion is the virt-manager clipboard on Wayland. The workaround was to use the same HTTP server to deliver the long texts and commands as an HTML page. If you know the cause, let me know in the comments. 🙂

### Why I did not test on Wine

KeyPause uses a global keyboard hook (WH_KEYBOARD_LL), and that hook is what makes the lock work. That was exactly the part that needed testing on real Windows. I did not want a test to pass on Wine and the app to fail on my wife's computer. Hence the VM.

### What steps remain on Windows

Only the packaging. There is no official Microsoft tool to generate .msix packages on Linux.

The layout (executable, manifest, and logos) was assembled on Fedora by a script. On the VM, only the Windows SDK's makeappx.exe ran:

```

    winget install Microsoft.WindowsSDK.10.0.26100

```

To test the package without a signature, with Developer Mode enabled:

```

    cd $HOMEDownloadskeypause-layout
    Add-AppxPackage -Register .AppxManifest.xml

```

Publishing the app is done through in the Microsoft Store so the final signature is done by the Store itself at submission.

One idea for the future is to run makeappx on a GitHub Actions Windows runner and take even that step off my machine (in my head, it will work).

Everything else was done on Fedora: code, build, icons, MSIX layout, manifest, and git/GitHub.

### The day-to-day flow

Edit on Fedora, build with cargo build --target x86_64-pc-windows-gnu, refresh the page in the VM with a new ?v=N, test, repeat.

```

    Fedora: editor -> cargo build -> target/x86_64-pc-windows-gnu
       |
       | python3 -m http.server -d target/...
       v
    VM: Edge -> http://192.168.122.1:8000/keypause.exe?v=N -> test

```

### What I learned

Three lessons stuck.

First: check dnf before installing a toolchain from elsewhere. The Rust Windows target is available in Fedora as a package. This removes the need for rustup.

Second: when the problem looks like it is in the code, first check whether the binary you are testing is the binary you just compiled. The file size in Properties settles the question in seconds.

Third: the simplest tool solved what a shared folder would have complicated. An http.server and the VM's browser were enough.

The code is on GitHub under GPL-3.0: <https://github.com/coisadedev-apps/keypause>. A Linux version (evdev/udev, RPM in COPR) is in planning.

### AI note

_Claude Code assisted in writing the Rust code. Every build was tested on the VM, and I solved the environment problems myself._

--------------------------------------------------------------------------------

via: https://fedoramagazine.org/building-and-testing-a-windows-app-without-leaving-fedora/

作者：[Igor Giamoniano][a]
选题：[lujun9972][b]
译者：[译者ID](https://github.com/译者ID)
校对：[校对者ID](https://github.com/校对者ID)

本文由 [LCTT](https://github.com/LCTT/TranslateProject) 原创编译，[Linux中国](https://linux.cn/) 荣誉推出

[a]: https://fedoramagazine.org/author/igorgbr/
[b]: https://github.com/lujun9972
[1]: https://fedoramagazine.org/wp-content/uploads/2026/12/build-windows-app-in-fedora-816x345.jpg
[2]: https://fedoramagazine.org/wp-content/uploads/2026/12/keypause-virt-manager-firmware-secboot.png
[3]: https://fedoramagazine.org/wp-content/uploads/2026/12/keypause-virt-manager-tpm-2-0.png
