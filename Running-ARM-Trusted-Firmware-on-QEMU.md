Running ARM Trusted Firmware on QEMU
====================================

ARM Trusted Firmware (ATF) is a reference implementation of the bootloader which can 
support TrustZone from ARM. According to the document at GitHub, ATF supports QEMU as
a testing platform so that the developers can test it without a hardware board.

ATF can boot up secure OS in the secure world including OP-TEE, Trusty and Trusted Little
Kernel. Please refer to the `[Firmware Design](https://github.com/ARM-software/arm-trusted-firmware/docs/firmware-design.rst)` for information on how the Trusted Firmware works.


