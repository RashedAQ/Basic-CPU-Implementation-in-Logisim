# 🖥️ Basic Computer Architecture Implementation

A complete implementation of a basic CPU using Logisim, demonstrating fundamental computer architecture concepts through digital logic design.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Instruction Set](#instruction-set)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Technical Details](#technical-details)
- [Screenshots](#screenshots)
- [Learning Outcomes](#learning-outcomes)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This project implements a simplified computer architecture using Logisim, featuring a complete CPU with memory, registers, control unit, and arithmetic logic unit. The design follows the von Neumann architecture principles and demonstrates the fetch-decode-execute cycle through practical implementation.

### Key Components:
- **16×8 bit Memory System** with read/write capabilities
- **7 Registers**: PC, AC, AR, DR, IR, INPR, OUTR (4-bit each)
- **Hardwired Control Unit** with instruction decoding
- **8-bit Common Bus Architecture**
- **Arithmetic Logic Unit (ALU)**
- **Complete Instruction Set** with 16 instructions

## ✨ Features

### 🧠 CPU Components
- ✅ **Program Counter (PC)**: 4-bit register for instruction sequencing
- ✅ **Accumulator (AC)**: 4-bit register for arithmetic operations
- ✅ **Address Register (AR)**: 4-bit register for memory addressing
- ✅ **Data Register (DR)**: 4-bit register for data storage
- ✅ **Instruction Register (IR)**: 8-bit register for instruction storage
- ✅ **Input Register (INPR)**: 4-bit register for input operations
- ✅ **Output Register (OUTR)**: 4-bit register for output operations

### 🔧 Control System
- ✅ **Hardwired Control Unit** with instruction decoding
- ✅ **Timing and Sequencing** with Sequence Counter (SC)
- ✅ **Micro-operation Generation** for each instruction
- ✅ **Control Signal Distribution** to all components

### 💾 Memory System
- ✅ **16×8 bit Memory** with separate address and data buses
- ✅ **Memory Read/Write Operations**
- ✅ **Address Decoding** and memory access control

### 🔢 ALU Operations
- ✅ **Arithmetic Operations**: Addition with carry
- ✅ **Logical Operations**: AND, Complement
- ✅ **Shift Operations**: Circular left/right shifts
- ✅ **Comparison Operations**: Data comparison

## 🏗️ Architecture

### System Block Diagram
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Memory Unit   │    │  Control Unit   │    │      ALU        │
│    (16×8 bit)   │◄──►│  (Hardwired)    │◄──►│   (8-bit)       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         ▲                       ▲                       ▲
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                        8-bit Common Bus                        │
└─────────────────────────────────────────────────────────────────┘
         ▲                       ▲                       ▲
         │                       │                       │
    ┌─────────┐             ┌─────────┐             ┌─────────┐
    │   PC    │             │   AC    │             │   AR    │
    │ (4-bit) │             │ (4-bit) │             │ (4-bit) │
    └─────────┘             └─────────┘             └─────────┘
         ▲                       ▲                       ▲
         │                       │                       │
    ┌─────────┐             ┌─────────┐             ┌─────────┐
    │   DR    │             │   IR    │             │  INPR   │
    │ (4-bit) │             │ (8-bit) │             │ (4-bit) │
    └─────────┘             └─────────┘             └─────────┘
```

### Data Flow
1. **Fetch Cycle**: PC → AR → Memory → IR
2. **Decode Cycle**: IR bits 4-7 → Control Unit → Micro-operations
3. **Execute Cycle**: ALU operations, register transfers, memory access

## 📚 Instruction Set

### Memory Reference Instructions

| Instruction | Opcode | Operation | Description |
|-------------|--------|-----------|-------------|
| AND | 0000 | AC ← AC ∧ M[AR] | Logical AND with memory |
| ADD | 0001 | AC ← AC + M[AR] | Add memory to accumulator |
| LDA | 0010 | AC ← M[AR] | Load accumulator from memory |
| STA | 0011 | M[AR] ← AC | Store accumulator to memory |
| BUN | 0100 | PC ← AR | Branch unconditionally |
| BSA | 0101 | M[AR] ← PC, PC ← AR + 1 | Branch and save return address |
| RET | 0110 | PC ← M[AR] | Return from subroutine |

### Register Reference Instructions

| Instruction | Opcode | Operation | Description |
|-------------|--------|-----------|-------------|
| CLA | 0111 | AC ← 0 | Clear accumulator |
| CLE | 1000 | E ← 0 | Clear E register |
| CMA | 1001 | AC ← AC' | Complement accumulator |
| INC | 1010 | AC ← AC + 1 | Increment accumulator |
| CIR | 1011 | AC ← shr AC, AC(3) ← E, E ← AC(0) | Circular right shift |
| CIL | 1100 | AC ← shl AC, AC(0) ← E, E ← AC(3) | Circular left shift |
| INP | 1101 | AC ← INPR | Input to accumulator |
| OUT | 1110 | OUTR ← AC | Output from accumulator |
| HLT | 1111 | S ← 0 | Halt computer |

## 🚀 Installation

### Prerequisites
- [Logisim](http://www.cburch.com/logisim/) (Version 2.7.1 or later)
- Java Runtime Environment (JRE) 8 or later

### Setup Instructions
1. **Download Logisim**:
   ```bash
   # Download from official website
   wget http://www.cburch.com/logisim/logisim-evolution.jar
   ```

2. **Run Logisim**:
   ```bash
   java -jar logisim-evolution.jar
   ```

3. **Open Project**:
   - Launch Logisim
   - File → Open → Select `Computer_Architecture.circ`

## 📖 Usage

### Running the CPU
1. **Load the Circuit**: Open `Computer_Architecture.circ` in Logisim
2. **Initialize Memory**: Set initial values in the memory component
3. **Set Input**: Configure input values in INPR register
4. **Start Simulation**: Click the clock button to begin execution
5. **Monitor Output**: Observe results in OUTR register and memory

### Testing Instructions
1. **Memory Operations**: Test LDA, STA, AND, ADD instructions
2. **Branch Operations**: Verify BUN, BSA, RET functionality
3. **Register Operations**: Test CLA, CMA, INC, shift operations
4. **I/O Operations**: Verify INP and OUT instructions

### Example Program
```
Memory Address | Instruction | Description
---------------|-------------|-------------
0000           | LDA 0001    | Load value from address 0001
0001           | ADD 0002    | Add value from address 0002
0002           | STA 0003    | Store result to address 0003
0003           | HLT         | Halt execution
```

## 📁 Project Structure

```
Computer_Architecture/
├── Computer_Architecture.circ    # Main Logisim circuit file
├── Screenshots/                  # Project screenshots
│   ├── CPU_Overview.jpg         # Main CPU layout
│   ├── Control_Unit.jpg         # Control unit implementation
│   ├── ALU_Design.jpg           # ALU circuit design
│   └── Memory_System.jpg        # Memory unit design
├── Documentation/                # Project documentation
│   ├── Instruction_Set.pdf      # Detailed instruction set
│   └── Architecture_Guide.pdf   # Architecture documentation
└── README.md                    # This file
```

## 🔧 Technical Details

### Register Specifications
- **Width**: 4-bit registers (PC, AC, AR, DR, INPR, OUTR)
- **IR Width**: 8-bit instruction register
- **Memory**: 16×8 bit addressable memory
- **Bus Width**: 8-bit common bus

### Control Signals
- **PC Control**: PC_LD, PC_INC, PC_BUS
- **AC Control**: AC_LOAD, AC_INR, AC_CLEAR, AC_BUS
- **AR Control**: AR_LD, AR_BUS, AR_INCREMENT
- **DR Control**: DR_LD, DR_BUS
- **IR Control**: IR_LD, IR_BUS
- **Memory Control**: M[AR]_BUS, M[AR]_LD

### Timing and Sequencing
- **Sequence Counter (SC)**: 4-bit counter for timing
- **Clock Cycles**: T0, T1, T2, T3, T4 for instruction execution
- **Micro-operations**: Generated based on instruction and timing

## 📸 Screenshots

### Main CPU Layout
![CPU Overview](Screenshots/CPU_Overview.jpg)

### Control Unit Implementation
![Control Unit](Screenshots/Control_Unit.jpg)

### ALU Design
![ALU Design](Screenshots/ALU_Design.jpg)

### Memory System
![Memory System](Screenshots/Memory_System.jpg)

## 🎓 Learning Outcomes

### Technical Skills Developed
- ✅ **Digital Logic Design**: Practical experience with combinational and sequential circuits
- ✅ **Computer Architecture**: Deep understanding of CPU organization and design
- ✅ **Instruction Set Architecture**: Mastery of ISA design and implementation
- ✅ **Control Systems**: Hardwired control unit design and micro-operation sequencing
- ✅ **Memory Systems**: Memory organization and addressing techniques

### Conceptual Understanding
- **Fetch-Decode-Execute Cycle**: Complete implementation of instruction execution
- **Bus Architecture**: Shared bus system design and data transfer
- **Register Transfer Logic**: Micro-operations and data flow control
- **Timing and Synchronization**: Clock-based sequential logic design

### Tools and Technologies
- **Logisim**: Digital circuit simulation and design
- **Digital Logic**: Boolean algebra and logic gate implementation
- **Computer Organization**: CPU design principles and methodologies

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### How to Contribute
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines
- Follow existing code structure and naming conventions
- Add appropriate comments and documentation
- Test all changes thoroughly in Logisim
- Update documentation as needed



## 🙏 Acknowledgments

- **Course Instructor**: For guidance and project requirements
- **Logisim Development Team**: For providing an excellent simulation tool
- **Computer Architecture Community**: For educational resources and inspiration

## 📞 Contact

-
- **LinkedIn**: https://www.linkedin.com/in/rashedalhajqasem

---

⭐ **If you find this project helpful, please give it a star!**

---

*This project was completed as part of the Computer Architecture course (BLM320) to demonstrate practical understanding of CPU design principles and digital logic implementation.*
