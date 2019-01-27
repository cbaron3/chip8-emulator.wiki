# Intro
Chip 8 is a software emulation platform designed in the 70s to allow for easy game development for simple 8 bit hardware.

Due to the target devices, the language used by Chip8 is simple and similar to assembly.

# Chip 8 Platform Breakdown
Due to the simplicity of Chip8, we can break it down 6 main categories:

1. Memory Map
2. Register List
3. Opcodes
4. Graphics
5. Controller
6. Stack

A full spec doc for Chip8 can be found at: [Chip8 Spec Sheet](devernay.free.fr/hacks/chip8/C8TECH10.HTM)

## 1. Memory Map
The total amount of space that is addressed by Chip8 is 4 kilobytes, 4096 bytes.

### 0x00 to 0x1FF
The first 512 bytes is where the interpreter for Chip8 was found. Since the point of emulation is to recreate the interpreter, we do not need to use this memory space. But, we can still make use of it for a different part of the program. This will be discussed in 4. Graphics.

### 0x200
A Chip8 program starts at 0x200.

### 0x200 to 0xFFF
The rest of the memory space is devoted to the Chip8 program and data spaces


