# OS-intro-to-programming
in this introduction to OS, applications, programming and types of programming will be covered
# Day 1 — Topic 5: Operating System Fundamentals

**Operating System:** System software that manages hardware, software resources and provides an execution environment for applications.

Examples: Windows, Linux, macOS, Android and iOS.

**Functions of OS:** Process management, memory management, file management, device management, security and network management.

**Booting:** The process of starting a computer and loading its operating system.

Booting sequence:
Power ON → BIOS/UEFI → Bootloader → OS Kernel → Login/Desktop.

**Kernel:** Core component of an operating system that manages critical system resources.

**Shell:** Interface that enables users to interact with the operating system.

**GUI:** Graphical User Interface using icons, windows and menus.

**CLI:** Command Line Interface using text-based commands.

**Program:** Stored set of instructions.

**Process:** An instance of a running program.

**Thread:** A unit of execution within a process.

**Multitasking:** Executing multiple tasks concurrently.

**Multithreading:** Executing multiple threads within a process.

**Virtual memory:** A memory management mechanism that provides virtual address spaces and can use disk-backed storage.

**File system:** A method of organizing, storing and retrieving files.

Examples: NTFS, FAT32, exFAT and ext4.

**File permissions:** Read, Write and Execute.

**Conclusion:** The operating system manages computing resources and enables applications to interact with hardware.
# Day 1 — Topics 6, 7 and 8

## Topic 6: Application

An application is software designed to perform a specific task or solve a particular problem for a user.

Examples: Calculator, WhatsApp, Google Chrome, Microsoft Word and ChatGPT.

Types of applications:
- Desktop applications.
- Web applications.
- Mobile applications.
- Cloud applications.
- AI applications.

Basic working: User Input → Application Processing → Output.

## Topic 7: Program

A program is a set of instructions written in a programming language to perform a specific task.

A program commonly accepts input, processes data and produces output.

Example: A Python program that adds two numbers.

### Program vs Application

A program is a set of instructions that performs a task, whereas an application is software designed to solve a user problem and may contain multiple programs and components.

## Topic 8: Programming

Programming is the process of designing, writing, testing, debugging and maintaining instructions to solve problems using computers.

### Important terminology

- Algorithm: Step-by-step procedure to solve a problem.
- Flowchart: Graphical representation of an algorithm.
- Pseudocode: Informal, human-readable description of program logic.
- Coding: Writing instructions using a programming language.
- Syntax: Rules for writing valid code.
- Logic: Reasoning used to solve a problem.
- Testing: Checking whether a program works correctly.
- Bug: A defect in a program.
- Debugging: Finding and fixing program defects.

### Programming development process

1. Understand the problem.
2. Design an algorithm.
3. Write the code.
4. Execute and test the program.
5. Debug errors if necessary.
6. Maintain and improve the program.

### Coding vs Programming

Coding refers to writing instructions in a programming language. Programming is the complete process of problem-solving, algorithm design, coding, testing and debugging.

### Conclusion

Programming is the process used to create programs, and programs are used to develop applications that solve real-world problems.
# Day 1 — Topics 9, 10 and 11

## Topic 9: Programming Languages

A programming language is a formal language used to write instructions that direct computers to perform specific tasks.

### Types of Programming Languages

1. Machine Language (1GL): Binary-encoded instructions directly executable by a CPU.
2. Assembly Language (2GL): Uses symbolic instructions called mnemonics. Examples: MOV, ADD and SUB.
3. High-Level Language (3GL): Uses human-readable syntax and abstracts hardware-level details. Examples: Python, Java, C and C++.

Low-level languages provide greater direct hardware control but are difficult to write and maintain. High-level languages are generally easier to understand, develop and maintain.

### Programming Paradigms

- Procedural programming: Organizes instructions into procedures and functions.
- Object-oriented programming: Organizes programs using objects and classes.
- Functional programming: Performs computation using functions.
- Declarative programming: Describes the desired result.
- Event-driven programming: Executes logic in response to events.

Python is a high-level, general-purpose, multi-paradigm programming language.

## Topic 10: Language Translators

A language translator converts program instructions from one representation into another.

**Compiler:** Translates source code into another representation, such as machine code or bytecode.

Examples: GCC, Clang and javac.

**Interpreter:** Executes program instructions, often using an intermediate representation.

Example: CPython runtime.

**Assembler:** Converts assembly language into machine code or object code.

Example: NASM.

CPython normally compiles Python source code into bytecode and executes it using the Python Virtual Machine.

## Topic 11: Source Code and Program Execution

- Source Code: Human-readable instructions written by programmers.
- Object Code: Translated code that may require linking.
- Bytecode: Intermediate instructions designed for a virtual machine.
- Machine Code: Binary-encoded instructions executable by a CPU.
- Executable: A file containing code and information needed to run a program.
- Runtime: Software environment supporting program execution.

### C Program Execution

Source Code → Compilation and Assembly → Object Code → Linking → Executable → Execution.

### Python Program Execution

Python Source Code → Compilation → Bytecode → Python Virtual Machine → Execution → Output.

### Types of Programming Errors

1. Syntax Error: Violation of programming language grammar.
2. Runtime Error: Error occurring during program execution.
3. Logical Error: Program executes but produces an incorrect result.

### Conclusion

Programming languages allow developers to express instructions. Language translators and runtimes enable those instructions to be processed and executed by computers.