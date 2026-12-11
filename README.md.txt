VLSI Design Internship – Task 02

Write Verilog | Swynex Technologies

1. Project Overview

This project is part of the Swynex Technologies VLSI Design Internship – Curriculum V2, Task 02.
The objective is to implement a small synthesizable digital logic controller using Verilog HDL and validate its functionality using simulation.
The project uses the synthetic practice dataset provided with the internship task.

2. Objective
* Implement a synthesizable combinational logic module.
* Understand and implement the logic derived from the supplied practice data.
* Develop Verilog testbenches.
* Perform simulation and waveform analysis.
* Validate normal, missing-input and constraint-violation scenarios.
* Document the implementation and validation results.

3. Tools Used
* Verilog HDL
* EDA Playground
* Icarus Verilog Simulator
* EPWave
* GitHub

4. Input Data Description
The supplied practice dataset contains 16 records and six fields.
FieldDescriptioncase_idUnique practice case identifierresetReset inputenableEnable inputinput_aFirst logic inputinput_bSecond logic inputexpected_outputExpected output valueThe original CSV files are preserved separately.


5. Logic Design
The functional expression derived from the supplied practice data is:
Y = ~reset & enable & input_a & input_b
The output becomes HIGH only when:
* reset = 0
* enable = 1
* input_a = 1
* input_b = 1
For all other binary input combinations, the output is LOW.
This expression is a data-derived functional assumption based on the supplied 16 records.


6. RTL Implementation
The project implements a combinational digital controller using Verilog continuous assignment.
Module name: digital_controller
Inputs:
* reset
* enable
* input_a
* input_b
Output:
* output_y
No clock signal is required because the design is combinational.


7. Validation and Simulation
Three independent simulation test cases were developed.
Test IDTest ScenarioExpectedObservedT01Normal input11T02Missing input represented by XXxT03Constraint violation using ZXxAll three observed simulation values matched their expected simulation values.
T01 – Normal Case: Valid binary inputs were applied and the output was verified.
T02 – Missing Input Case: An unknown value (X) was applied to represent a missing input during simulation.
T03 – Constraint Violation Case: A high-impedance value (Z) was applied to an input to test a violation of the documented binary-input constraint.
Note: X and Z are Verilog simulation values. T03 verifies the resulting simulation behavior; it does not demonstrate an input-rejection mechanism in the hardware.

8. Simulation Evidence
Console outputs and waveform screenshots are included in the evidence folder.
The evidence covers:
* T01 – Normal input simulation
* T02 – Missing input simulation
* T03 – Constraint violation simulation

9. Assumptions and Limitations
* The functional logic was derived from the supplied practice dataset.
* The reset input is treated as active HIGH.
* The design is combinational.
* X is used as a simulation representation of a missing input.
* Z is used as a simulation stimulus for the constraint-violation test.
* The design does not include a separate hardware mechanism to detect or reject X/Z values.
* The three validation tests demonstrate the specified simulation scenarios; they do not independently establish complete hardware behavior for every possible external condition.

10. Original-to-Output Workflow
1. Review the original practice data and data dictionary.
2. Derive the functional logic from the supplied records.
3. Implement the Verilog RTL module.
4. Develop individual testbenches.
5. Run simulations using Icarus Verilog.
6. Inspect simulation outputs and waveforms.
7. Record validation results.
8. Collect screenshots and simulation evidence.
9. Prepare the final documentation and submission.

11. EDA Playground Links
* T01 – Normal Case: https://www.edaplayground.com/x/UxeC
* T02 – Missing Input: https://www.edaplayground.com/x/MtSj
* T03 – Constraint Violation: https://www.edaplayground.com/x/VSM9

12. Conclusion

The Task 02 project demonstrates the implementation of a small synthesizable combinational logic module using Verilog HDL.
The three defined simulation scenarios were executed, and their observed simulation values matched the expected values.
The project includes RTL source, testbenches, validation records and simulation evidence to support review and reproducibility.
Project: VLSI Design Internship – Task 02
Organization: Swynex Technologies
Assignment: Write Verilog
 

