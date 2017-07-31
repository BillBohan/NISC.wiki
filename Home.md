# NISC Wiki
## The Origin of NISC
I was interested by the article [The ultimate RISC](http://dl.acm.org/citation.cfm?id=48683) in the ACM SIGARCH Computer Architecture News in June of 1988. If you don't have access to that you can read it [here](http://homepage.divms.uiowa.edu/~jones/arch/risc/). The article [The ultimate ultimate RISC](http://dl.acm.org/citation.cfm?doid=65755.65758) in the same journal in December of 1988 carried it further. I liked the simplicity, the elimination of the need for instruction decoding but was concerned that it would take so many instructions to accomplish what a CISC could do in few instructions. As time passed, I thought of ways to make it more efficient with more powerful functions triggered simply by writing to them. At that time the reasonable way to implement it would have been with TTL integrated circuits. Since then FPGAs have become commonplace and are a natural for hosting such an architecture.
## Design Decisions
The original design had 3 registers: PC, Addr, and Temp. The sequence was
- 1: addr := M(PC); PC := PC + 1;
- 2: temp := M(addr);
- 3: addr := M(PC); PC := PC + 1;
- 4: M(addr) := temp;  
  
and mapped the PC, ALU, and accumulator to the high end of memory. I changed the sequence to
- 1: SAR := M(AP); AP := AP + 1;  (AP=Argument Pointer, same as a Program Counter)
- 2: DAR := M(AP); AP := AP + 1;
- 3: TMP := M(SAR); 
- 4: M(DAR) := TMP;  
  
and mapped the PC and all other registers into low memory.  

I liked the idea of putting the PC in low memory so I made it location 0. I think I may have read a paper where this was done. I try to read any papers I find about Single Instruction Set Computers, especially Move machines. When I designed NISC5 (32 bit) I had a 74181 style ALU with registers for A and B inputs and a register to hold the control code. I read the flags directly from the ALU. This was very inefficient and was difficult to do an add with carry. NISC6 now has separate locations which, when written, perform the various operations on the accumulator. It is much more efficient and add with carry has no penalty. It also allowed me to have locations to read with more information about the contents of the accumulator.  

Many processors use byte addressing even though they may be 16, 32, or 64 bit architectures. That requires incrementing by 2, 4, or 8 to get the next data. I decided to not use byte addressing. Memory consists of 64 Bit Words in this design. Incrementing an address by 1 gives the next 64 Bits.  

It is possible to design a processor with unequal data and address sizes. If the data size is twice the address size it allows fetching both Source and Destination Addresses in a single cycle. Half the word of immediate data is unused. If the data size is half the address size then two cycles are needed to fetch an address. It is possible to use this design in that way by using a bus interface unit which generates a Wait signal until both half-Words are read or written. It's also possible to use a data size one quarter or one eighth the address size in a similar manner. Thus it is possible to attach a byte-wide memory to this processor.

I have seen Harvard architectures with separate code and data space which allows fetching the next instruction while reading and writing data. Although it would nearly double the speed, there must be special provision made for loading program memory and the instruction fetched when executing a Jump or Call instruction would need to be invalidated or would have to be a NOP (No Operation) instruction. I decided to make this a Von Neumann architecture with a single combined program and data memory due to its simplicity.

With the processor locations mapped into low memory that leaves high memory as the logical choice for bootstrap ROM code. I realized that if Reset loaded all 1s into the PC then the first instruction's Source Address would be fetched from the last location in ROM. Then the Destination Address would be fetched from address 0 which is the PC itself and holds 0 at that time and makes the PC the Destination. Thus the last location in ROM must be a pointer to a location which holds the address of the start of code. It's doubly indirect that way. The first instruction executed is a Jump to the start of code.

I decided to have both a Source Address Register and a Destination Address Register for a couple of reasons. One was because I wanted to fetch both Source Address and Destination Address before moving the data. This allows immediate data to follow the Destination Address rather than coming between Source and Destination Addresses. The other reason for having both register is to allow block operations, repeated reads and writes without having to reload Source and Destination Addresses.  

Block instructions work by first loading the BLKCNT register with one less than the desired number of repetitions. If BLKCNT is 1, it will perform 2 repetitions in count down mode. In count up mode, it will attempt to perform 18446744073709551616 repetitions. It won't make it. At 1GHz that's at least 584 years, twice that if it's doing both reads and writes. After the BLKCNT register is loaded nothing special happens until the BLKCTRL register is loaded. Once the BLKCTRL register is loaded with Bit0=1, the next instruction is fetched, the read and the write are performed, BLKCNT is checked for zero and adjusted. It is decremented if BLKCTRL(1)=0 and incremented if BLKCTRL(1)=1. SAR and DAR may be incremented, decremented, or left unchanged depending on Bits 2to5 of BLKCTRL. IF BLKCTRL(6)=0 and BLKCNT was not 0, the read and write will be performed again. If BLKCTRL(6)=1 and BLKCNT was not 0, only the write will be performed again. It will continue until BLKCNT=0, Reset, or power is lost. DMA and interrupts are not accepted during block operation.  

I wanted a full featured processor so I added support for interrupts and DMA. I used the simplest support possible with the intention of having an external interrupt controller and DMA controller. Thus it is possible to have prioritized interrupts and multiple DMA channels. One of the uses of the DMA is for debugging. The DMA controller may assert BUSRQ (Bus Request) from Reset. BUSACK will be granted before the processor performs a cycle. Memory can then be loaded and the AP may also be loaded which will bypass normal startup sequence. The DMA controller can release BUSRQ and reassert it, allowing the processor to perform a single cycle. The contents of the processor may be read out and displayed. Changes can be made and written to the processor before allowing another processor cycle. This requires a DMA controller with its own processor.  

The interrupts are not fully thought out at this time. The interrupt controller and DMA controller may need to work together because currently the only way to fully save and restore the processor state is to DMA it out and back in. One other possibility is to have a separate arithmetic unit for interrupts but that seems to be excessive circuitry. 

Jump instructions are easy. You just load the AP with the target address. I wanted to be able to specify the target address easily and also a way to provide immediate data. I made address 1 read from the location where AP points and increment AP. It made little sense to write to the location where AP points. I also wanted to be able to do a Call instruction. I made a write to location 1 actually write to AP and push AP's previous contents onto the stack.  

Since I was doing call instructions that meant I needed to have a stack. Stacks are very useful and most processors have a stack in RAM and a stack pointer in the processor. I decided to make it possible to have a bunch of stacks. I chose addresses A0 through AF for my stack pointers. Sixteen stacks may be excessive but it is better to have more than needed instead of not having enough. I also wanted to be able to write indirectly, i.e. to write to an address held in a processor register so I made locations B0 to BF write to the locations pointed to by A0 to AF. Stacks can fill upward or downward in memory and the increment  or decrement may be before or after the write. I decided to allow any stack to run in any combination.  
An upward filling stack which preincrements before write must postdecrement after read.  
Locations C0 to CF do this using A0 to AF as stack pointers.  
An upward filling stack which postincrements after write must predecrement before read.  
Locations D0 to DF do this using A0 to AF as stack pointers.  
A downward filling stack which predecrements before write must postincrement after read.  
Locations E0 to EF do this using A0 to AF as stack pointers.  
A downward filling stack which postdecrements after write must preincrement before read.  
Locations F0 to FF do this using A0 to AF as stack pointers.  
Finally I had to decide which stack to use as the system stack. I am used to stacks which work like the last kind so I chose FF as the system stack because it was easy to remember. Even though it makes BF, CF, DF, and EF mostly useless it still seems OK.  

I like random numbers and frequently use pseudorandom number generators. I like LFSRs (Linear Feedback Shift Registers) for generating pseudorandom numbers especially the ones which only need one XOR gate in the feedback loop. For this design I looked at an application note from Xilinx which listed taps for various length shift registers up to 168 bits in length. I picked 168 for the length and made the lowest 64 bits accessible. Because it is simple to determine what multiple bits of feedback will be at once, I fed back 64 bits at a time on every clock cycle. Anyone who wants to replace this part of the design with their own circuit should have no problem doing so.

I thought a counter which counts clock cycles might be handy so I added one. It counts up on every clock cycle after reset. Reset clears it.  

I considered whether I wanted to be able to seed the random number generator or set the counter to a given value and decided against it. This left two locations with undefined write behavior. I thought about what functions would be useful that would require only a write and didn't need to be read back. I decided to make a relative Jump and relative Call function. Whatever is written to these locations is added to the AP in an unsigned add with the carry ignored. For the Call, the previous AP is pushed to the stack before being overwritten. The Jump simply replaces the AP.  

I am used to working with processors with registers so I added 16 Working Registers. For a while I wondered whether they were needed because RAM could also be used in a similar manner. It occurred to me that the difference between these registers and RAM is that RAM can generate Wait states and these registers never will.  

Because not all data will be 64 Bits it will be necessary to be able to extract smaller size data from a Word. I added a CHOP register for packing and unpacking smaller data sizes. There is only one register but it is possible to read or write a part of that register by using other locations. The CHOP register itself is simply a read/write register. Because of the number of ways it may be subdivided there was one extra location to make the block a power of two. I decided to make the location following CHOP an indirect reference to memory.  
The next two locations are 32-Bit half words, low and high.  
The next four locations are 16-Bit quarter words, low to high.  
The next eight locations are Bytes.  
The next sixteen locations are Nibbles.  
The next 32 locations are Pairs of Bits.  
The final 64 locations are individual Bits.  
Whenever any of these locations are read, the data is always in the low bit or bits of the word which is read. The high bits of the word will all be zeroes.  
Whenever any of these locations are written, only the low bit or bits will be written. The high bits written do not matter.  

Because it is often necessary to use small constants and because there is such a huge address space and in order to avoid using small constants as immediate data I have implemented a small constant ROM. It is not really a ROM but is actually a trick of the circuitry which decodes reads in the address range 10000 to 1FFFF and returns the low sixteen bits of the address as data. Thus the Source Address may encode constants up to sixteen bits in length without requiring immediate data. 
