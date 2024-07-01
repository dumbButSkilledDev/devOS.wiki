# The kernel
## what dose it do right now?
it initalizes the IDT, then divides by zero to triger the first interupt (the first interupt is too handle that. I am not joking. x86 be wildin).<br>
Then because I got bored I made it kernel panic right after dividing by zero.<br>
## Where dose the kernel load in?
src/kernel/kernel.sasm, witch calls the kernel_entry (witch is in c).
# Thats all!