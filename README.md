# DFQ+

P4 implementation of [DFQ+](https://doi.org/10.1016/j.comnet.2025.111945) for the BMv2 software switch.

## Source layout

* [dfq.p4](BMv2%20prototype/projects/DFQ%2B/dfq.p4) adjusts the sliding window, controls packet admission and reallocates buffer capacity between queues.
* [v1model.p4](BMv2%20prototype/patch/final/p4include/v1model.p4) declares P4 operations for reading queue lengths, identifying the highest-priority queue and rotating queue priorities.
* [simple_switch](BMv2%20prototype/patch/final/simple_switch) implements these operations and the rotating strict-priority scheduler in C++.

## Attribution

The implementation builds on [BMv2](https://github.com/p4lang/behavioral-model), [p4c](https://github.com/p4lang/p4c) and the rotating priority scheduler in [A2FQ](https://github.com/ants-xjtu/a2fq). See [Apache License 2.0](Apache-2.0.txt) for the third-party components.
