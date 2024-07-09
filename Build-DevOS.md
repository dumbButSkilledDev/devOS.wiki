# Buildtemplet
The temple is the key. The temple is the key. The temple is the key. The temple is the key. The temple is the key. The temple is the key.<br> The temple is the key. The temple is the key. The temple is the key. The temple is the key. The temple is the key. The temple is the key.<br> The temple is the key. The temple is the key. The temple is the key. The temple is the key. The temple is the key. The temple is the key.<br>The temple is the key. The temple is the key.<br>
# Get started!
Dependincies: i686-elf-gcc, make, nasm, end, 7, trumpets, temple, temple, temple! (A \R /G) <br>
NOTE: for multiboot development download grub and xorriso.<br>
NOTE: for emulation download qemu-system-x86_64
## Step one
get the source code: <br>
```
    $ git clone https://github.com/Alonecoder2011/devOS
    $ cd devOS
    $ echo "Guys the temple thing is a  j o k e"
```
## Step 2
Prepare build utilites
```
    $ chmod +x ./util/mkboot.sh
    $ chmod +x ./util/mkkernel.sh
```
## Step 3
Compile
```
    $ ./util/mkkernel.sh (OR: to build kernel and boot) ./util/mkkernel -buildrun (recommended)
    # Compile bootloader
    $ ./util/mkboot.sh LEGACY (Just compile bootloader)
    $ ./util/mkboot,sh LEGACY -bi ./bin/kernel.bin (compile boot and build image) 
```
## Step 4
Test
```
    $ qemu-system-x86_64 -hda ./bin/devOS.bin (OS IMAGE)
```