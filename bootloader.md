# Bootloader
## Bootloader modes
When multiboot support comes out, grub or any multiboot compatible bootloader can load the kernel. (efi/legacy). <br>
Currently only legacy mode is supported. <br>
I want to develop a efi mode, but I would have to switch to 64bit. <br>
If I make 64bit work (I probably will), there will be 2 stages to the kernel. stage 1 being longinit, stage 2 being kernel with userspace.
# Legacy bootloader process
## stage 1
In stage 1, the bootloader is jumped to at 0x7c00 by the bios. <br>
Then we jump to the first bit of memory where the bootloader really starts. <br>
Then we set our registers, because some bios'es may change some registers before jumping, so its just a much more safe idea.
The bootloader calls switch_to_protected (inc/stage2/load_protected.asm), witch calls the .load_gdt subrutine then jumps to .load_protected, witch jumps to load32. <br>
load32 jumps to entry32 witch is in src/stage2/32/entry32.asm (its included in boot.asm).<br>
## stage 2
entry32 is stage 2. <br>
entry32 loads the kernel using the disk driver (inc/stage2/32/lba.asm), then jumps too it.
# Thats it! 
