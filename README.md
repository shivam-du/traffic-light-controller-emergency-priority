# Two-road traffic controller with emergency priority

![HDL:Verilog](https://img.shields.io/badge/HDL-Verilog-125C83) ![Architecture:Moore FSM](https://img.shields.io/badge/Architecture-Moore%20FSM-08776B) ![Tool:Vivado 2025.2](https://img.shields.io/badge/Tool-Vivado%202025.2-63499E)

A six-state Moore machine controls two sets of red, yellow and green outputs. The [Verilog controller](rtl/traffic_controller.v) uses a state register, a five-bit counter and a separate output decoder. This is a simulation and synthesis exercise in AMD Vivado 2025.2.

[Project report](report/Project_Report_Traffic_Light_Controller.pdf) · [Testbench](tb/traffic_controller_improved_tb.v) · [Vivado figures](images/)

[State diagram](#state-diagram) · [Follow the state transitions](#follow-the-state-transitions) · [Emergency request example](#emergency-request-example) · [Reproduce the waveform](#reproduce-the-waveform) · [Synthesis results](#synthesis-results) · [Verification extensions](#verification-extensions)

## State diagram

```mermaid
stateDiagram-v2
    [*] --> S0
    S0 --> S1 : timeout or B request
    S1 --> S2 : timeout and no B request
    S1 --> S5 : timeout and B request
    S5 --> S2 : B clears
    S2 --> S3 : timeout or A request
    S3 --> S0 : timeout and no A request
    S3 --> S4 : timeout and A request
    S4 --> S0 : A clears
```

The state register captures the next state at the rising clock edge. The counter resets whenever the state changes. A separate combinational decoder drives the lights from the current state. As a result, changing an emergency input affects the next transition without directly switching the output lights.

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

With the 10 ns testbench clock, a complete uninterrupted cycle spans 30 clocks, or 300 ns. These are simulation intervals. A real-time implementation would need a clock enable and independently specified phase durations.

## Emergency request example

Suppose road A is green in S0 when **emg_B** goes high. On the next edge, the controller enters S1. At the end of yellow it samples the request again. If the request remains high, S5 holds B green until it clears. If it has already cleared, the controller takes the ordinary S2 path.

S5 and S2 drive identical lamps. The internal state trace distinguishes emergency service from normal operation. When both requests remain high, the active emergency state can persist indefinitely. A request on the already-green road does not automatically extend its normal timer.

## Reproduce the waveform

In Vivado, add the controller as a design source and the [bench](tb/traffic_controller_improved_tb.v) as a simulation source. Set **traffic_controller_improved_tb** as simulation top, add `uut.current_state`, `uut.counter`, the request signals and all six lights to the waveform, then run to completion.

![Simulation of normal operation and emergency requests](images/improved_op_waveform.png)

The bench applies individual and simultaneous requests and a mid-run reset. Check the trace manually for conflicting greens, yellow duration and priority release. Requests are sampled as levels. The design has no explicit fairness policy or all-red clearance state.

| Stimulus | Signals to inspect |
| --- | --- |
| No requests | S0 → S1 → S2 → S3 → S0 and counter reset on transitions |
| Individual requests | Opposing green ends, yellow completes and the request is sampled again |
| Both requests | State selected at the end of yellow and behavior on release |
| Mid-run reset | Immediate return to S0 with the counter cleared |

## Synthesis results

The [utilization report](images/resource_report.png) lists 20 LUTs, 8 flip-flops and 10 I/O pins. Vivado [estimated](images/power_report.png) 1.425 W total on-chip power. No physical board testing was performed.

![Vivado RTL view of state, timing and decode logic](images/rtl_design.png)

![Synthesized controller network](images/synthesized_design.png)

| Resource | Used | Available | Utilization |
| --- | ---: | ---: | ---: |
| LUTs | 20 | 20,800 | 0.10% |
| Flip-flops | 8 | 41,600 | 0.02% |
| I/O | 10 | 106 | 9.43% |

The eight flip-flops are consistent with a three-bit state and five-bit counter. The power estimate comprises 1.352 W dynamic and 0.073 W static, with an estimated junction temperature of 32.1 °C. Activity assumptions and I/O loading affect these estimates.

<details>
<summary>Open the utilization and power reports</summary>

![resource report](images/resource_report.png)

![power report](images/power_report.png)

</details>

## Verification extensions

Automated assertions could check mutual exclusion of green outputs, one active color per road and the exact duration of every yellow phase. An explicit simultaneous-request policy would make it possible to test bounded waiting. This educational model has no field validation.

[Shivam Chaurasiya](https://github.com/shivam-du) · [MIT license](LICENSE)
