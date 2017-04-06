# NISC Wiki
## The Origin of NISC
I was interested by the article [The ultimate RISC](http://dl.acm.org/citation.cfm?id=48683) in the ACM SIGARCH Computer Architecture News in June of 1988. If you don't have access to that you can read it [here](http://homepage.divms.uiowa.edu/~jones/arch/risc/). The article [The ultimate ultimate RISC](http://dl.acm.org/citation.cfm?doid=65755.65758) in the same journal in December of 1988 carried it further. I liked the simplicity, the elimination of the need for instruction decoding but was concerned that it would take so many instructions to accomplish what a CISC could do in few instructions. As time passed, I thought of ways to make it more efficient with more powerful functions triggered simply by writing to them. At that time the reasonable way to implement it would have been with TTL integrated circuits. Since then FPGAs have become commonplace and are a natural for hosting such an architecture.
## Design Decisions
The original design had 3 registers: PC, Addr, and Temp. The sequence was
- 1: addr := M(PC); PC := PC + 1;
- 2: temp := M(addr);
- 3: addr := M(PC); PC := PC + 1;
- 4: M(addr) := temp;  
  
and mapped the PC, ALU, and accumulator to the high end of memory.  
I liked the idea of putting the PC in low memory so I made it location 0. When I designed NISC5 (32 bit) I had a 74181 style ALU with registers for A and B inputs and a register to hold the control code. I read the flags directly from the ALU. This was very inefficient and was difficult to do an add with carry. NISC6 now has separate locations which, when written, perform the various operations on the accumulator. It is much more efficient and add with carry has no penalty.

With the processor locations mapped into low memory that leaves high memory as the logical choice for bootstrap ROM code. I realized that if Reset loaded all 1s into the PC then the first instruction's Source Address would be fetched from the last location in ROM. Then the Destination Address would be fetched from address 0 which is the PC itself and holds 0 at that time and makes the PC the Destination. Thus the last location in ROM must be a pointer to a location which holds the address of the start of code. It's doubly indirect that way.

I decided to have both a Source Address Register and a Destination Address Register for a couple of reasons. One was because I wanted to fetch both Source Address and Destination Address before moving the data. This allows immediate data to follow the Destination Address rather than coming between Source and Destination Addresses. The other reason for having both register is to allow block operations, repeated reads and writes without having to reload Source and Destination Addresses.
