# System Profile

| Component | Specification |
|-----------|---------------|
| CPU Model | 13th Gen Intel(R) Core(TM) i5-1334U |
| CPU Cores | 4 (virtual CPUs in a VMware virtual machine) |
| Total RAM | 1.9 GiB |
| Available RAM | 1.2 GiB |
| Primary Storage | 80.1 GB, HDD |
| Operating System | Kali GNU/Linux Rolling |
| Kernel Version | 6.19.14+kali-amd64 |

## Binary Number Representation

### Convert decimal 75 to binary (divide by 2 each time)

- 75 ÷ 2 = 37 remainder 1
- 37 ÷ 2 = 18 remainder 1
- 18 ÷ 2 = 9 remainder 0
- 9 ÷ 2 = 4 remainder 1
- 4 ÷ 2 = 2 remainder 0
- 2 ÷ 2 = 1 remainder 0
- 1 ÷ 2 = 0 remainder 1

Read the remainders from bottom to top: **75 in binary = 1001011**

Check: 64 + 8 + 2 + 1 = 75

### Convert binary 110101 to decimal (positional weights)

| Bit | 1 | 1 | 0 | 1 | 0 | 1 |
|-----|---|---|---|---|---|---|
| Weight | 32 | 16 | 8 | 4 | 2 | 1 |

(1 × 32) + (1 × 16) + (0 × 8) + (1 × 4) + (0 × 2) + (1 × 1) = 32 + 16 + 4 + 1 = **53**

So **110101 in binary = 53 in decimal**.

### Why computers use binary

Computers use binary because their circuits have only two states, on and off, which are simple and reliable to build.
