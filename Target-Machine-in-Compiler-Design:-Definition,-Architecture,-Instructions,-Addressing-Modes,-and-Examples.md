
Introduction

A target machine is an important concept in compiler design. It refers to the computer architecture or processor for which a compiler generates the final target code. During the code generation phase, a compiler translates intermediate code into instructions that can be executed by the target machine.

To generate correct and efficient code, the compiler must understand the target machine's instruction set, registers, memory organization, addressing modes, and instruction costs.

In this article, we will learn about the target machine in compiler design, its basic structure, instruction set, addressing modes, instruction costs, and examples.

What Is a Target Machine?

A [target machine](https://www.tpointtech.com/target-machine) is the computer system or processor architecture for which a compiler produces executable or machine-level code.

The compiler uses information about the target machine to select suitable instructions and allocate registers while translating the intermediate representation of a program.

For example, if a compiler generates code for a processor with a particular instruction set, the generated instructions must follow that processor's supported operations and formats.

A simple target machine model used in compiler design may contain:

A byte-addressable memory.

General-purpose registers.

An instruction set for arithmetic and data movement.

Different addressing modes.

Instructions for controlling program execution.

Basic Structure of a Target Machine

A simplified target machine can be considered a byte-addressable machine with four bytes per word and a collection of general-purpose registers.

The registers can be represented as:

R0, R1, R2, ... , Rn-1

Here:

R0 is the first general-purpose register.

R1 is the second general-purpose register.

Rn-1 is the last register.

n represents the total number of registers.

Registers are small storage locations inside the processor. They hold operands, intermediate results, and other values required during instruction execution.

The target machine model commonly uses two-address instructions in the following format:

OP source, destination

Where:

OP: Represents the operation code.

Source: Specifies the source operand.

Destination: Specifies the destination operand.

For example:

ADD R0, R1

This instruction adds the value stored in register R0 to the value stored in register R1, storing the result in R1.

Instruction Set of a Target Machine

An instruction set is a collection of operations that a processor can execute. A simplified target machine may support several basic instructions.

1. ADD Instruction

The ADD instruction performs addition between two operands.

Example:

ADD R0, R1

It adds the value of R0 to R1 and stores the result in R1.

2. SUB Instruction

The SUB instruction performs subtraction.

Example:

SUB R0, R1

It subtracts the value of R0 from R1 and stores the result in R1.

3. MOV Instruction

The MOV instruction transfers a value from one location to another.

Example:

MOV R0, R1

It copies the value of R0 into R1.

4. LD Instruction

The LD instruction loads a value from a memory location into a register.

Example:

LD R0, A

It loads the value stored at memory location A into register R0.

5. ST Instruction

The ST instruction stores a register value into a memory location.

Example:

ST R0, A

It stores the value of register R0 at memory location A.

6. BR Instruction

The BR instruction performs an unconditional branch to a specified label.

Example:

BR LOOP

It transfers program execution to the instruction identified by the label LOOP.

Note: Instruction names and operand conventions can differ between processor architectures and simplified machine models.

Addressing Modes in a Target Machine

An addressing mode specifies how an instruction identifies the value or memory address of an operand.

A target machine can support multiple addressing modes to access data efficiently.

The following are common addressing modes used in a simplified target machine model.

1. Absolute Addressing Mode

In absolute addressing, the operand directly specifies a memory address.

General form:

M

Example:

ADD 100, R1

The value stored at memory location 100 is added to register R1.

2. Register Addressing Mode

In register addressing, the operand identifies a processor register containing the required value.

General form:

R

Example:

ADD R0, R1

The value stored in register R0 is added to register R1.

3. Indexed Addressing Mode

In indexed addressing, the effective memory address is calculated by adding a constant displacement to the contents of a register.

General form:

c(R)

Example:

ADD 100(R2), R1

The effective address is calculated as:

100 + contents(R2)

The value stored at that effective address is added to register R1.

4. Indirect Register Addressing Mode

In indirect register addressing, a register contains the address of a memory location. The operand value is obtained from that memory location.

General form:

*R

Example:

ADD *R0, R1

The processor uses the address stored in R0 to access the operand in memory.

5. Indirect Indexed Addressing Mode

In indirect indexed addressing, the machine first calculates an address using a displacement and a register. It then uses the resulting address to obtain another address that identifies the operand.

General form:

*c(R)

Example:

ADD *4(R2), R1

The machine first calculates the address using 4 + contents(R2) and then accesses the memory location indicated by the value stored there.

6. Literal Addressing Mode

In literal addressing, the operand contains a constant value rather than a memory address.

General form:

#c

Example:

ADD #5, R1

The constant value 5 is added to register R1.

Instruction Cost in a Target Machine

Instruction cost represents the amount of storage required for an instruction and its operands in a simplified target machine model.

The total instruction cost depends on the operation and the addressing modes used by its operands.

A commonly used formula is:

Instruction Cost = 1 + Source Mode Cost + Destination Mode Cost

Here:

1 represents the instruction itself.

Source Mode Cost represents the additional storage required by the source operand.

Destination Mode Cost represents the additional storage required by the destination operand.

Example 1: Register-to-Register Instruction

Consider the instruction:

MOV R0, R1

Both operands use register addressing.

Therefore:

Cost = 1 + 0 + 0
     = 1

The total instruction cost is 1.

Example 2: Register-to-Memory Instruction

Consider:

MOV R0, 100

The source uses register addressing, while the destination uses absolute addressing.

Therefore:

Cost = 1 + 0 + 1
     = 2

The total instruction cost is 2.

Example 3: Literal-to-Register Instruction

Consider:

MOV #5, R0

The source uses literal addressing, while the destination uses register addressing.

Therefore:

Cost = 1 + 1 + 0
     = 2

The total instruction cost is 2.

Example 4: Indirect Indexed-to-Memory Instruction

Consider:

MOV *4(R0), 100

The source uses indirect indexed addressing, while the destination uses absolute addressing.

Therefore:

Cost = 1 + 1 + 1
     = 3

The total instruction cost is 3.

Role of the Target Machine in Code Generation

The target machine plays an important role in the code generation phase of a compiler.

A compiler first converts source code into an intermediate representation. The code generator then translates this representation into instructions supported by the target machine.

The target machine influences several code-generation decisions.

1. Instruction Selection

The compiler selects suitable machine instructions for performing the operations represented in the intermediate code.

2. Register Allocation

The compiler decides which values should be stored in available processor registers. Effective register allocation can reduce unnecessary memory access.

3. Addressing Mode Selection

The compiler chooses suitable addressing modes to access constants, registers, and memory locations.

4. Memory Management

The compiler determines how variables and temporary values are represented and accessed in memory.

5. Instruction Optimization

The compiler may select shorter or faster instruction sequences according to the capabilities and costs of the target machine.

Advantages of Understanding the Target Machine

Understanding the target machine provides several benefits during compiler development:

Efficient Code Generation: Helps the compiler generate instructions suitable for the processor.

Better Register Utilization: Supports effective use of available registers.

Improved Performance: Helps reduce unnecessary operations and memory access.

Correct Instruction Selection: Ensures that generated instructions follow the target architecture.

Better Memory Access: Helps the compiler choose suitable addressing modes.

Architecture Compatibility: Allows compiler developers to generate code for different processor architectures.

Conclusion

A target machine is the computer architecture or processor for which a compiler generates target code. It provides the instruction set, registers, memory organization, and addressing modes required to execute a program.

In compiler design, understanding the target machine helps the code generator select appropriate instructions, allocate registers, access memory, and produce efficient target code.

In this article, we discussed the target machine, its basic structure, instruction set, addressing modes, instruction costs, and its role in code generation.

For more tutorials on compiler design, programming languages, computer science, and related technical topics, visit Tpoint Tech.