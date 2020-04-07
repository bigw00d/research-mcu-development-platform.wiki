# Quick start mbed cli in windows

1. download [installer](https://github.com/ARMmbed/mbed-cli-windows-installer/releases/tag/v0.4.10) & install
2. import project
```txt
C:¥mbed>mbed import https://developer.mbed.org/teams/mbed-os-examples/code/mbed-os-example-blinky
C:¥>cd mbed
```
3. edit mbed_settings.py
```py
# GCC ARM
GCC_ARM_PATH = "C:\Program Files (x86)\GNU Tools ARM Embedded\6 2017-q2-update\bin"
```
4. compile
```txt
C:¥mbed>mbed import https://developer.mbed.org/teams/mbed-os-examples/code/mbed-os-example-blinky
C:¥>cd mbed
C:¥mbed¥mbed-os-example-blinky>mbed config root .
C:¥mbed¥mbed-os-example-blinky>mbed target LPC1768
C:¥mbed¥mbed-os-example-blinky>mbed toolchain GCC_ARM
C:¥mbed¥mbed-os-example-blinky>mbed deploy
C:¥mbed¥mbed-os-example-blinky>mbed compile
C:¥mbed¥mbed-os-example-blinky>copy BUILD\LPC1768\GCC_ARM\mbed-os-example-blinky.bin D:\
```

## references

1. [mbed CLIをWindowsで使ってみる（環境構築編）](https://os.mbed.com/users/ytsuboi/notebook/ja-setup-mbed-cli-on-windows/)
1. [mbed cli(github)](https://github.com/ARMmbed/mbed-cli)