# 2-Bit Comparator using Verilog

## 📌 Description

This project implements a **2-bit Comparator** using Verilog HDL.

A comparator compares two binary numbers and determines whether:

* A is greater than B
* A is equal to B
* A is less than B

## 🔌 Inputs

* `A[1:0]` – First 2-bit number
* `B[1:0]` – Second 2-bit number

## 📤 Outputs

* `A_greater_B` – 1 when A > B
* `A_equal_B` – 1 when A = B
* `A_less_B` – 1 when A < B

Only one output is HIGH (`1`) at a time.

## 📊 Truth Table

| A  | B  | A > B | A = B | A < B |
| -- | -- | ----- | ----- | ----- |
| 00 | 00 | 0     | 1     | 0     |
| 00 | 01 | 0     | 0     | 1     |
| 00 | 10 | 0     | 0     | 1     |
| 00 | 11 | 0     | 0     | 1     |
| 01 | 00 | 1     | 0     | 0     |
| 01 | 01 | 0     | 1     | 0     |
| 01 | 10 | 0     | 0     | 1     |
| 01 | 11 | 0     | 0     | 1     |
| 10 | 00 | 1     | 0     | 0     |
| 10 | 01 | 1     | 0     | 0     |
| 10 | 10 | 0     | 1     | 0     |
| 10 | 11 | 0     | 0     | 1     |
| 11 | 00 | 1     | 0     | 0     |
| 11 | 01 | 1     | 0     | 0     |
| 11 | 10 | 1     | 0     | 0     |
| 11 | 11 | 0     | 1     | 0     |

## 📁 Project Structure

```text
Comparator-Verilog/
│
├── src/
│   └── comparator.v
│
├── testbench/
│   └── comparator_tb.v
│
├── simulation/
│   └── expected_output.txt
│
└── README.md
```

## 🛠️ Tools Used

* Verilog HDL
* Icarus Verilog
* ModelSim / Vivado

## ▶️ Simulation using Icarus Verilog

Compile the design and testbench:

```bash
iverilog -o comparator_sim src/comparator.v testbench/comparator_tb.v
```

Run the simulation:

```bash
vvp comparator_sim
```

## ✅ Expected Output

```text
A  B  | A>B  A=B  A<B
----------------------
00  00 |  0    1    0
01  00 |  1    0    0
00  01 |  0    0    1
10  10 |  0    1    0
11  10 |  1    0    0
01  11 |  0    0    1
11  11 |  0    1    0
```

## 📚 Learning Outcomes

* Understanding digital comparators
* Comparing binary numbers
* Writing combinational Verilog
* Creating a Verilog testbench
* Running simulations
* Verifying simulation results

## ⭐ Conclusion

The 2-bit comparator successfully compares two 2-bit binary numbers and produces the correct output for greater-than, equal-to, and less-than conditions.
