# Low-Power Adiabatic Half Adder

Transistor-level design and comparative power-delay analysis of four half-adder implementations using Cadence Virtuoso in 180 nm technology. This project was completed as part of undergraduate project work at NIT Andhra Pradesh in 2023.

`Cadence Virtuoso` `180 nm` `CMOS` `ECRL` `PFAL` `2N-2N2P`

---

## Contents

- [Project overview](#project-overview)
- [Half adder functionality](#half-adder-functionality)
- [Adiabatic logic principle](#adiabatic-logic-principle)
- [Circuit implementations](#circuit-implementations)
- [Comparative performance analysis](#comparative-performance-analysis)
- [Key findings](#key-findings)
- [Conclusion](#conclusion)

---

## Project overview

The project evaluates low-power logic techniques by implementing the same half-adder function using conventional CMOS, Efficient Charge Recovery Logic (ECRL), Positive Feedback Adiabatic Logic (PFAL) and 2N-2N2P logic.

The work includes transistor-level schematic design, transient simulation, and comparison of power consumption, propagation delay and power-delay product (PDP) for the SUM and CARRY outputs.

| Parameter | Configuration |
| :--- | :--- |
| EDA tool | Cadence Virtuoso |
| Technology | 180 nm |
| Circuit | Half adder |
| Reported operating frequency | 1 GHz |
| Evaluation | Power, delay and PDP |

---

## Half adder functionality

The half adder adds two single-bit inputs without an incoming carry.

- SUM = A XOR B
- CARRY = A AND B

| A | B | SUM | CARRY |
| :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

---

## Adiabatic logic principle

Adiabatic logic uses a time-varying power clock to charge circuit capacitances gradually and recover part of the stored energy during discharge. Instead of dissipating all stored charge through a conventional discharge path, energy-recovery circuits return a portion of it to the power source.

The power and timing benefit depends on circuit topology and operating conditions; it is not guaranteed for every implementation.

---

## Circuit implementations

### Conventional CMOS

The conventional transistor-level implementation serves as the reference for comparing SUM and CARRY performance.

**Schematic**

![Conventional CMOS half adder schematic](schematics/cmos_half_adder.jpg)

**Transient waveform**

![Conventional CMOS half adder transient waveform](waveforms/cmos_transient.jpg)

### Efficient Charge Recovery Logic (ECRL)

ECRL uses cross-coupled PMOS devices with complementary functional pull-down networks to implement energy-recovery logic.

**Schematic**

![ECRL half adder schematic](schematics/ecrl_half_adder.jpg)

**Transient waveform**

![ECRL half adder transient waveform](waveforms/ecrl_transient.jpg)

### Positive Feedback Adiabatic Logic (PFAL)

PFAL uses a positive-feedback latch formed by cross-coupled inverters and functional NMOS networks. The original design study describes operation with a four-phase power clock.

**Schematic**

![PFAL half adder schematic](schematics/pfal_half_adder.jpg)

**Transient waveform**

![PFAL half adder transient waveform](waveforms/pfal_transient.jpg)

### 2N-2N2P logic

This logic style extends the cross-coupled structure with an additional NMOS feedback pair, reducing coupling effects while introducing additional transistor overhead.

**Schematic**

![2N-2N2P half adder schematic](schematics/2n2n2p_half_adder.jpg)

**Transient waveform**

![2N-2N2P half adder transient waveform](waveforms/2n2n2p_transient.jpg)

---

## Comparative performance analysis

The following values are the original reported simulation results. Delay units differ between SUM and CARRY; PDP is reported in femtojoules for both outputs.

| Logic style | Power (µW) | SUM delay (ns) | CARRY delay (ps) | SUM PDP (fJ) | CARRY PDP (fJ) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| CMOS | 34.68 | 8.06 | 184.7 | 279.52 | 6.405 |
| ECRL | 41.53 | 5.14 | 153.2 | 213.46 | 6.362 |
| **PFAL** | **20.74** | **3.72** | **56.4** | **77.152** | **1.169** |
| 2N-2N2P | 29.44 | 6.57 | 81.12 | 193.4 | 2.388 |

[Download numerical results (CSV)](results/performance_comparison.csv)

### Power comparison

![Reported power comparison](results/power_comparison.png)

### SUM power-delay product

![Reported SUM PDP comparison](results/sum_pdp_comparison.png)

### CARRY power-delay product

![Reported CARRY PDP comparison](results/carry_pdp_comparison.png)

---

## Key findings

Relative to conventional CMOS, PFAL achieved the following reductions, calculated from the reported values:

| Metric | Reduction |
| :--- | ---: |
| Power | 40.2% |
| SUM delay | 53.8% |
| CARRY delay | 69.5% |
| SUM PDP | 72.4% |
| CARRY PDP | 81.7% |

ECRL reduced the reported delay and PDP but consumed more power than the CMOS reference. PFAL had the lowest reported power, delay and PDP among the four implementations.

---

## Conclusion

The comparative study demonstrates the trade-offs between conventional CMOS and adiabatic circuit topologies. Under the reported simulation conditions, PFAL provided the most favorable power-delay performance for both half-adder outputs.

The repository documents the schematic-level design and simulation results. Native Cadence design databases, PDK files and licensed technology resources are not distributed.

---

[Back to top](#low-power-adiabatic-half-adder)
