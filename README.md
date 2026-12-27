# Two-road traffic controller with emergency priority

A six-state Moore machine controls two sets of red, yellow and green outputs. The [Verilog controller](rtl/traffic_controller.v) uses a state register, a five-bit counter and a separate output decoder. This is a simulation and synthesis exercise in AMD Vivado 2025.2.

[Project report](report/Project_Report_Traffic_Light_Controller.pdf) · [Testbench](tb/traffic_controller_improved_tb.v) · [Vivado figures](images/)

## Follow the state transitions

| State | Road A | Road B | Exit condition |
| --- | --- | --- | --- |
| S0 | Green | Red | A timer expires or B requests priority |
| S1 | Yellow | Red | Enter S5 if B still requests priority at timeout, otherwise S2 |
| S2 | Red | Green | B timer expires or A requests priority |
| S3 | Red | Yellow | Enter S4 if A still requests priority at timeout, otherwise S0 |
| S4 | Green | Red | A request clears, returning to S0 |
| S5 | Red | Green | B request clears, returning to S2 |

Reset selects S0. During normal operation, the counter starts at zero and transitions when it reaches the threshold. Thresholds of 10 and 3 therefore give **11 green cycles and 4 yellow cycles** between state changes.

## Reproduce the waveform

In Vivado, add the controller as a design source and the [bench](tb/traffic_controller_improved_tb.v) as a simulation source. Set **traffic_controller_improved_tb** as simulation top, add `uut.current_state`, `uut.counter`, the request signals and all six lights to the waveform, then run to completion.

![Simulation of normal operation and emergency requests](images/improved_op_waveform.png)

The bench applies individual and simultaneous requests and a mid-run reset. Check the trace manually for conflicting greens, yellow duration and priority release. Requests are sampled as levels. The design has no explicit fairness policy or all-red clearance state.

## Synthesis results

The [utilization report](images/resource_report.png) lists 20 LUTs, 8 flip-flops and 10 I/O pins. Vivado [estimated](images/power_report.png) 1.425 W total on-chip power. No physical board testing was performed.

[Shivam Chaurasiya](https://github.com/shivam-du) · [MIT license](LICENSE)
