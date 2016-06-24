This project is an experiment about using GPIO Interrupt pin of Dragonboard 410c to replace a MCU to present precise strobe control. GPIO 13 is used as the interrupt pin, and GPIO 12 is set for strobe out pin. /sys/class/strobe/strobe_device/duration supports setting strobe width, whereas /sys/class/strobe/strobe_device/offset does initial delay.

GPIO12, 13, 14, and 15 are reserved to support this driver. It requires modification of arch/arm64/boot/dts/qcom/msm8916-pins.dtsi from dragonboard410c kernel source. It is shared in ...

To build this driver, cross-compile tool can be downloaded in http://releases.linaro.org/14.11/components/toolchain/binaries/aarch64-linux-gnu/gcc-linaro-
4.9-2014.11-x86_64_aarch64-linux-gnu.tar.xz

DROOT should be set as follows.
export DROOT=/your/directory/gcc-linaro-4.9-2014.11-x86_64_aarch64-linux-gnu/bin

You also need to download kernel source for Dragonboard410c, build, and flash it on your device. 
Getting source with "git clone -b gpio_reserve_k16.04 https://github.com/leapmotion/dragon410c.git"

You can get info about building and flashing in http://builds.96boards.org/releases/dragonboard410c/linaro/debian/latest/. 

ROOTDIR in Makefile should be modified according to your kernel source directory.
ROOTDIR := /your/dirctory/dragonboard410c_kernel

