This is a continuation of README from [rpi0-cross-compile](https://github.com/RoEdAl/rpi0-cross-compile) project.

# Two-step build

Let's investigate more. Build `hello-world` application in two steps (compilation+linking):

```sh
arm-linux-gnueabihf-gcc -c -marm -mcpu=arm1176jzf-s -mfloat-abi=hard -mfpu=vfp -o hello-world.o hello-world.c
arm-linux-gnueabihf-gcc -marm -mcpu=arm1176jzf-s -mfloat-abi=hard -mfpu=vfp -o hello-world hello-world.o
```

and examine object file:

```sh
$ arm-linux-gnueabihf-readelf -A hello-world.o
Attribute Section: aeabi
File Attributes
  Tag_CPU_name: "6KZ"
  Tag_CPU_arch: v6KZ
  Tag_ARM_ISA_use: Yes
  Tag_THUMB_ISA_use: Thumb-1
  Tag_FP_arch: VFPv2
  Tag_ABI_PCS_wchar_t: 4
  Tag_ABI_FP_denormal: Needed
  Tag_ABI_FP_exceptions: Needed
  Tag_ABI_FP_number_model: IEEE 754
  Tag_ABI_align_needed: 8-byte
  Tag_ABI_align_preserved: 8-byte, except leaf SP
  Tag_ABI_enum_size: int
  Tag_ABI_VFP_args: VFP registers
  Tag_ABI_optimization_goals: Aggressive Debug
  Tag_CPU_unaligned_access: v6
  Tag_Virtualization_use: TrustZone
```

The CPU architecture of object file is (almost) correct but architecture of final executable is wrong:

```sh
$ arm-linux-gnueabihf-readelf -A hello-world
Attribute Section: aeabi
File Attributes
  Tag_CPU_name: "7-A"
  Tag_CPU_arch: v7
  Tag_CPU_arch_profile: Application
  Tag_ARM_ISA_use: Yes
  Tag_THUMB_ISA_use: Thumb-2
  Tag_FP_arch: VFPv3-D16
  Tag_ABI_PCS_wchar_t: 4
  Tag_ABI_FP_rounding: Needed
  Tag_ABI_FP_denormal: Needed
  Tag_ABI_FP_exceptions: Needed
  Tag_ABI_FP_number_model: IEEE 754
  Tag_ABI_align_needed: 8-byte
  Tag_ABI_align_preserved: 8-byte, except leaf SP
  Tag_ABI_enum_size: int
  Tag_ABI_VFP_args: VFP registers
  Tag_CPU_unaligned_access: v6
  Tag_Virtualization_use: TrustZone
```

# Listing libraries and objects used by linker

We can easily list all object files and libraries used by linker by passing [`--trace`](https://sourceware.org/binutils/docs/ld/Options.html) option:

```sh
$ arm-linux-gnueabihf-gcc -marm -mcpu=arm1176jzf-s -mfloat-abi=hard -mfpu=vfp -Wl,--trace -o hello-world hello-world.o
/usr/lib/gcc-cross/arm-linux-gnueabihf/11/../../../../arm-linux-gnueabihf/lib/Scrt1.o
/usr/lib/gcc-cross/arm-linux-gnueabihf/11/../../../../arm-linux-gnueabihf/lib/crti.o
/usr/lib/gcc-cross/arm-linux-gnueabihf/11/crtbeginS.o
hello-world.o
/usr/lib/gcc-cross/arm-linux-gnueabihf/11/libgcc.a
/usr/lib/gcc-cross/arm-linux-gnueabihf/11/libgcc_s.so
/usr/lib/gcc-cross/arm-linux-gnueabihf/11/../../../../arm-linux-gnueabihf/lib/libgcc_s.so.1
/usr/lib/gcc-cross/arm-linux-gnueabihf/11/libgcc.a
/usr/lib/gcc-cross/arm-linux-gnueabihf/11/../../../../arm-linux-gnueabihf/lib/libc.so
/usr/arm-linux-gnueabihf/lib/libc.so.6
/usr/arm-linux-gnueabihf/lib/libc_nonshared.a
/usr/arm-linux-gnueabihf/lib/ld-linux-armhf.so.3
/usr/arm-linux-gnueabihf/lib/libc_nonshared.a
/usr/arm-linux-gnueabihf/lib/ld-linux-armhf.so.3
/usr/lib/gcc-cross/arm-linux-gnueabihf/11/libgcc.a
/usr/lib/gcc-cross/arm-linux-gnueabihf/11/libgcc_s.so
/usr/lib/gcc-cross/arm-linux-gnueabihf/11/../../../../arm-linux-gnueabihf/lib/libgcc_s.so.1
/usr/lib/gcc-cross/arm-linux-gnueabihf/11/libgcc.a
/usr/lib/gcc-cross/arm-linux-gnueabihf/11/crtendS.o
/usr/lib/gcc-cross/arm-linux-gnueabihf/11/../../../../arm-linux-gnueabihf/lib/crtn.o
```

and then investigate `crtbeginS.o` for example:

```sh
$ arm-linux-gnueabihf-readelf -A /usr/lib/gcc-cross/arm-linux-gnueabihf/11/crtbeginS.o
Attribute Section: aeabi
File Attributes
  Tag_CPU_name: "7-A"
  Tag_CPU_arch: v7
  Tag_CPU_arch_profile: Application
  Tag_ARM_ISA_use: Yes
  Tag_THUMB_ISA_use: Thumb-2
  Tag_FP_arch: VFPv3-D16
  Tag_ABI_PCS_wchar_t: 4
  Tag_ABI_FP_denormal: Needed
  Tag_ABI_FP_exceptions: Needed
  Tag_ABI_FP_number_model: IEEE 754
  Tag_ABI_align_needed: 8-byte
  Tag_ABI_align_preserved: 8-byte, except leaf SP
  Tag_ABI_enum_size: int
  Tag_ABI_VFP_args: VFP registers
  Tag_ABI_optimization_goals: Aggressive Speed
  Tag_CPU_unaligned_access: v6
```

As we see the linker uses object files with wrong CPU architecture. Consequently the final executable has wrong CPU architecture also :confused:.

# Sysroot

The solution is to use proper libraries and object files taken from *Raspberry Pi OS* and then specify path to these files using `--sysroot` option.

There're many ways to do this. Here we're using files from *Docker* image. See [[Preparing SYSROOT]] page for more info.

Assuming that *sysroot* is prepared in `/home/vscode/sysroot` directory:

```sh
$ arm-linux-gnueabihf-gcc --sysroot=/home/vscode/sysroot -L =/usr/lib -L =/usr/lib/gcc -marm -mcpu=arm1176jzf-s -mfloat-abi=hard -mfpu=vfp -Wl,--trace -o hello-world hello-world.o
/usr/lib/gcc-cross/arm-linux-gnueabihf/12/../../../../arm-linux-gnueabihf/lib/Scrt1.o
/usr/lib/gcc-cross/arm-linux-gnueabihf/12/../../../../arm-linux-gnueabihf/lib/crti.o
/usr/lib/gcc-cross/arm-linux-gnueabihf/12/crtbeginS.o
hello-world.o
/home/vscode/sysroot/usr/lib/gcc/libgcc.a
/home/vscode/sysroot/usr/lib/gcc/libgcc_s.so
/home/vscode/sysroot/usr/lib/libgcc_s.so.1
/home/vscode/sysroot/usr/lib/gcc/libgcc.a
/home/vscode/sysroot/usr/lib/libc.so
/home/vscode/sysroot/lib/arm-linux-gnueabihf/libc.so.6
/home/vscode/sysroot/usr/lib/arm-linux-gnueabihf/libc_nonshared.a
/home/vscode/sysroot/lib/ld-linux-armhf.so.3
/home/vscode/sysroot/usr/lib/arm-linux-gnueabihf/libc_nonshared.a
/home/vscode/sysroot/lib/ld-linux-armhf.so.3
/home/vscode/sysroot/usr/lib/gcc/libgcc.a
/home/vscode/sysroot/usr/lib/gcc/libgcc_s.so
/home/vscode/sysroot/usr/lib/libgcc_s.so.1
/home/vscode/sysroot/usr/lib/gcc/libgcc.a
/usr/lib/gcc-cross/arm-linux-gnueabihf/12/crtendS.o
/usr/lib/gcc-cross/arm-linux-gnueabihf/12/../../../../arm-linux-gnueabihf/lib/crtn.o
```

Options `-L =/usr/lib -L =/usr/lib/gcc` specifies library search paths relative to *sysroot*.

All libraries are taken from *sysroot* but *startup files* aren't :disappointed_relieved:.

# Dealing with *startup files*

There's no easy way - such as command line option - to specify custom startup files.
Due to searching procedure of *startup files* we have to rename or move preinstalled ones to another location.
See [[Startup files explained]] page for more info.
The safest way to do this is to use [`dpkg-divert`](https://manpages.debian.org/bookworm/dpkg/dpkg-divert.1.en.html) command:

```sh
dpkg-divert --rename /usr/lib/gcc-cross/arm-linux-gnueabihf/12/../../../../arm-linux-gnueabihf/lib/Scrt1.o
dpkg-divert --rename /usr/lib/gcc-cross/arm-linux-gnueabihf/12/../../../../arm-linux-gnueabihf/lib/crti.o
dpkg-divert --rename /usr/lib/gcc-cross/arm-linux-gnueabihf/12/crtbeginS.o
dpkg-divert --rename /usr/lib/gcc-cross/arm-linux-gnueabihf/12/crtendS.o
dpkg-divert --rename /usr/lib/gcc-cross/arm-linux-gnueabihf/12/../../../../arm-linux-gnueabihf/lib/crtn.o
```

> [!IMPORTANT]
> Use `sudo` command to invoke `dpkg-divert`.

Now we may try to compile `hello-world` again:

```sh
$ arm-linux-gnueabihf-gcc --sysroot=/home/vscode/sysroot -L =/usr/lib -L =/usr/lib/gcc -marm -mcpu=arm1176jzf-s -mfloat-abi=hard -mfpu=vfp -Wl,--trace -o hello-world hello-world.o
/home/vscode/sysroot/lib/arm-linux-gnueabihf/Scrt1.o
/home/vscode/sysroot/lib/arm-linux-gnueabihf/crti.o
/home/vscode/sysroot/lib/arm-linux-gnueabihf/crtbeginS.o
hello-world.o
/home/vscode/sysroot/usr/lib/gcc/libgcc.a
/home/vscode/sysroot/usr/lib/gcc/libgcc_s.so
/home/vscode/sysroot/usr/lib/libgcc_s.so.1
/home/vscode/sysroot/usr/lib/gcc/libgcc.a
/home/vscode/sysroot/usr/lib/libc.so
/home/vscode/sysroot/lib/arm-linux-gnueabihf/libc.so.6
/home/vscode/sysroot/usr/lib/arm-linux-gnueabihf/libc_nonshared.a
/home/vscode/sysroot/lib/ld-linux-armhf.so.3
/home/vscode/sysroot/usr/lib/arm-linux-gnueabihf/libc_nonshared.a
/home/vscode/sysroot/lib/ld-linux-armhf.so.3
/home/vscode/sysroot/usr/lib/gcc/libgcc.a
/home/vscode/sysroot/usr/lib/gcc/libgcc_s.so
/home/vscode/sysroot/usr/lib/libgcc_s.so.1
/home/vscode/sysroot/usr/lib/gcc/libgcc.a
/home/vscode/sysroot/lib/arm-linux-gnueabihf/crtendS.o
/home/vscode/sysroot/lib/arm-linux-gnueabihf/crtn.o
```

As we see. Now **all** files are taken from *sysroot* and CPU architecture of generated binary is finally correct :smiley::

```sh
$ arm-linux-gnueabihf-readelf -A hello-world
Attribute Section: aeabi
File Attributes
  Tag_CPU_name: "6KZ"
  Tag_CPU_arch: v6KZ
  Tag_ARM_ISA_use: Yes
  Tag_THUMB_ISA_use: Thumb-1
  Tag_FP_arch: VFPv2
  Tag_ABI_PCS_wchar_t: 4
  Tag_ABI_FP_rounding: Needed
  Tag_ABI_FP_denormal: Needed
  Tag_ABI_FP_exceptions: Needed
  Tag_ABI_FP_number_model: IEEE 754
  Tag_ABI_align_needed: 8-byte
  Tag_ABI_align_preserved: 8-byte, except leaf SP
  Tag_ABI_enum_size: int
  Tag_ABI_VFP_args: VFP registers
  Tag_CPU_unaligned_access: v6
  Tag_Virtualization_use: TrustZone
```

`hello-world` is ready to work on real hardware. You may also use *QEMU* to test it:

```sh
$ qemu-arm-static -cpu arm1176 -L /home/vscode/sysroot ./hello-world
Hello, World!
```

> [!CAUTION]
> There are other ways to specify custom *startup files* such as [spec files](https://gcc.gnu.org/onlinedocs/gcc-14.1.0/gcc/Spec-Files.html).
> The solution described above is a good choice when working inside *devcontainers*.
> Be careful using `dpkg-divert` on real system.
