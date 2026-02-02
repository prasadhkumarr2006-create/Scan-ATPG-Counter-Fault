Scan Insertion and ATPG-Based Testability Analysis of a Counter Using Fault
Overview

This repository presents the scan insertion and ATPG-based testability analysis of a counter circuit using the Fault framework. The objective is to demonstrate how Design for Testability (DFT) techniques improve fault detection in sequential circuits by enabling efficient Automatic Test Pattern Generation (ATPG).

The project covers both manual scan insertion concepts and an automated scan insertion flow, followed by fault modeling, ATPG, fault coverage analysis, and test compaction using an industry-style testing methodology.

Objectives

To understand the importance of DFT in sequential circuits

To analyze scan-based testing of a counter

To perform ATPG and fault coverage analysis

To study test compaction techniques

To understand the need for cut operations in fault flow as discussed in IEEE literature

To demonstrate automated scan insertion using the Fault framework

Design for Testability (DFT)

Design for Testability (DFT) refers to design techniques that improve the controllability and observability of internal nodes of a digital circuit. Sequential circuits such as counters are difficult to test due to internal state dependencies. DFT techniques convert sequential testing into a combinational testing problem, making ATPG feasible and efficient.

Scan Insertion
Scan Design Concept

Scan design is a widely used DFT technique in which:

All flip-flops are replaced with scan flip-flops

Flip-flops are connected in a scan chain

The circuit operates in two modes:

Functional mode

Scan (test) mode

Manual Scan Insertion (Conceptual)

Manual scan insertion involves:

Replacing D flip-flops with scan-enabled flip-flops

Stitching flip-flops into a scan chain

Adding scan control signals (Scan Enable, Scan In, Scan Out)

Verifying functional correctness

This approach helps in understanding scan architecture but is not scalable for large designs.

Automated Scan Insertion

In this project, scan insertion is automated using the Fault framework, which:

Identifies sequential elements

Replaces flip-flops with scan flip-flops

Automatically stitches scan chains

Prepares the design for ATPG

Automation reduces human error and improves scalability and reliability.

Fault Modeling

The project uses the single stuck-at fault model, where each net can have:

Stuck-at-0 (SA0)

Stuck-at-1 (SA1)

A complete fault list is generated and used during ATPG and fault simulation.

Automatic Test Pattern Generation (ATPG)

ATPG generates test vectors that:

Activate a fault

Propagate the fault effect

Observe the fault at primary outputs or scan outputs

The ATPG process is performed on the scan-inserted design, enabling efficient detection of faults in the counter.

Fault Coverage

Fault coverage is used as a metric to evaluate test quality:

Fault Coverage (%)
=
Detected Faults
Total Faults
×
100
Fault Coverage (%)=
Total Faults
Detected Faults
	​

×100

Higher fault coverage indicates better test effectiveness and improved defect detection.

Test Compaction

Test compaction reduces the number of test vectors while maintaining the same fault coverage. This helps in:

Reducing test application time

Minimizing tester memory requirements

Improving manufacturing efficiency

Both static and dynamic compaction concepts are considered.

Cut Operation in Fault Flow

As referenced in IEEE papers provided in the course material, cut operations are required in fault analysis to:

Break feedback loops

Isolate sequential dependencies

Improve fault propagation during ATPG

Cut operations are an important step in making complex designs more testable.

Technology Library

The design uses the OSU 0.35 µm standard cell library, suitable for academic and research purposes.

Library references:

https://www.vlsitechnology.org/html/libraries04.html

https://github.com/AUCOHL/Fault/tree/main/Tech/osu035

Tools Used

Fault – Scan insertion, ATPG, fault simulation, and coverage analysis
Documentation: https://fault.readthedocs.io/en/latest/usage.html

Circuit Under Test

Design: Counter

Type: Sequential circuit

Testing Method: Scan-based ATPG

The counter is chosen due to its clear sequential behavior, making it suitable for demonstrating scan insertion benefits.

Conclusion

This project demonstrates how scan insertion and ATPG significantly improve the testability of sequential circuits. By automating the scan insertion process and using systematic fault analysis, high fault coverage and efficient test generation are achieved. The methodology reflects industry-standard testing practices and aligns with IEEE-referenced fault analysis techniques.
