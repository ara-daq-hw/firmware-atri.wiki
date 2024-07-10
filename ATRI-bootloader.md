This page details the ATRI "bootloader." The bootloader is a small piece of firmware that is the "default" power on firmware. Its _only function_ is to allow talking to the onboard SPI flash which contains the actual "design" FPGA firmware, and additionally to allow "rebooting" the FPGA, reloading it with the design firmware.

This is done via a second Xillybus implementation which creates 3 interfaces:

1. /dev/xillybus_spi_in : this device file accepts 8-bit data which goes _to_ the SPI flash
2. /dev/xillybus_spi_out : this device file produces 8-bit data coming _from_ the SPI flash
3. /dev/xillybus_icap : this device file accepts 16-bit data which goes to the onboard ICAP device (internal configuration access port)

