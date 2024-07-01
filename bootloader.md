# Bootloader
## wow
the bootloader loads the kernel. the bootloaders stage 1 is in src/stage1/boot.asm, stage 2 is in src/stage2/32/entry32.asm. the kernel entry is in src/kernel/kernel.sasm (just .asm (i need the build system to compile stuff in order))