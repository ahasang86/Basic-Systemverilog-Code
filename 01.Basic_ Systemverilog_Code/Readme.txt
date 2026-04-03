# SystemVerilog Essentials — 11 Practical RTL Designs

This repository contains 11 essential SystemVerilog practice modules, each paired with a clean and fully working testbench.  
All examples are written with clear English comments and are ready to run on EDAPlayground or any SV simulator.

These designs cover the most important RTL concepts used in FPGA/ASIC development.

---

## 📘 Included Modules (1–11)

### **1. Basic Logic Gates**
- AND / OR / XOR using `assign`
- Intro to `logic` and combinational design

### **2. 1-bit Full Adder**
- XOR/AND/OR logic
- Combinational arithmetic design

### **3. 4-bit Ripple Carry Adder**
- Module instantiation
- Carry propagation chain

### **4. 4-bit Register**
- Sequential logic using `always_ff`
- Synchronous reset

### **5. 4-bit Up Counter**
- Sequential increment logic
- Clock + reset behavior

### **6. 4-bit Comparator**
- Relational operators (`==`, `<`, `>`)
- Combinational decision logic

### **7. 4-to-1 Multiplexer**
- `case` and conditional selection
- Datapath fundamentals

### **8. 2-to-4 Decoder**
- Enable-controlled decoding
- Clean `case`-based logic

### **9. 4-to-2 Priority Encoder**
- `casez` pattern matching
- Priority resolution logic

### **10. Moore FSM (Sequence Detector 101)**
- `enum`-based state machine
- `always_ff` + `always_comb`
- Moore-style output logic

### **11. Simple FIFO (4-entry, 8-bit)**
- `struct` and arrays
- Read/write pointers
- Full/empty logic

---

## 🧪 Testbenches
Each module includes:
- Clock generation (where needed)
- Reset handling
- Stimulus patterns
- `$display`-based output
- Randomized tests (`$urandom_range`) where appropriate

All testbenches are self-checking and easy to extend.

---

## 🛠 How to Run
1. Open **EDAPlayground**
2. Select **SystemVerilog** simulator
3. Copy `design.sv` and `testbench.sv`
4. Run and view waveform/output

---

## 🎯 Purpose
This collection is designed for:
- Students learning SystemVerilog
- Engineers preparing for RTL interviews
- FPGA/ASIC beginners
- Anyone wanting clean, minimal, industry-style examples

---

## 📄 License
MIT License — free to use, modify, and learn from.

---

## 🤝 Contributions
Feel free to add more modules, improve testbenches, or extend functionality.

