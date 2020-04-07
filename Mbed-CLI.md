# Install mbed cli in windows

1. download [installer](https://github.com/ARMmbed/mbed-cli-windows-installer/releases/tag/v0.4.10)
1. import project & compile

```c
C:¥mbed>mbed import https://developer.mbed.org/teams/mbed-os-examples/code/mbed-os-example-blinky
C:¥>cd mbed
C:¥mbed¥mbed-os-example-blinky>mbed config root .
C:¥mbed¥mbed-os-example-blinky>mbed target LPC1768
C:¥mbed¥mbed-os-example-blinky>mbed toolchain GCC_ARM
C:¥mbed¥mbed-os-example-blinky>mbed compile
```