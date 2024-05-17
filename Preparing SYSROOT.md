The preparation of SYSROOT proposed here is rather complicated but it is intended to use with various cross-compilers
and various linkers. We're using files from **balenalib/rpi-debian:bookworm-build** Docker image.
Here `{{.RPIROOT}}` is a source path to *Raspberry Pi* files and `{{.SYSROOT}}` is a destination path.

```yaml
rpi-sysroot:
    cmds:
      - mkdir -p {{.SYSROOT}}/usr
      - cp -a {{.RPIROOT}}/usr/lib/arm-linux-gnueabihf {{.SYSROOT}}/usr/
      - mv {{.SYSROOT}}/usr/arm-linux-gnueabihf {{.SYSROOT}}/usr/lib
      - mkdir -p {{.SYSROOT}}/usr/lib/gcc
      - cp -a {{.RPIROOT}}/usr/lib/gcc/arm-linux-gnueabihf/*/* {{.SYSROOT}}/usr/lib/gcc
      - mv {{.SYSROOT}}/usr/lib/gcc/*.o {{.SYSROOT}}/usr/lib/
      - cp -a {{.RPIROOT}}/usr/include {{.SYSROOT}}/usr/
      - ln -sr {{.SYSROOT}}/usr/lib {{.SYSROOT}}/usr/lib/arm-linux-gnueabihf
      - ln -sr {{.SYSROOT}}/usr/lib {{.SYSROOT}}/lib
      - ln -sr {{.SYSROOT}}/usr/include {{.SYSROOT}}/include
      - task: fix-lib-symlinks
```
