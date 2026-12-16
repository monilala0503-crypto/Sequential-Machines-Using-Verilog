# Sequential-Machines-Using-Verilog
## Reg No: 212226370004
## Name: SANTHOSH P
## EXPT. NO. :3 DESIGN OF SEQUENTIAL MACHINES USING VERILOG
## Aim:
To design and simulate a Moore-type Finite State Machine (FSM) using
Verilog HDL and verify its functionality through simulation in Xilinx Vivado.
## Requirement:
1. System Verilog-supported software (ModelSim or Xilinx Vivado)
2. Computer system with a supported operating system (Windows/Linux/Mac)
## Verilog Code:
a. FSM Design (fsm_machine.v)
```
module fsm_machine (
 input clk, reset, in,
 output reg out
);
 reg [1:0] state, next_state;
 // State Encoding
parameter S0 = 2'b00;
parameter S1 = 2'b01;
parameter S2 = 2'b10;
 // State Transition on Clock Edge always
@(posedge clk or posedge reset) begin if
(reset) state <= S0;
 else state <=
next_state; end
 // Next State Logic
always @(*) begin
case (state)
 S0: if (in) next_state = S1;
else next_state = S0; S1: if
(~in) next_state = S2;
else next_state = S1; S2: if
(in) next_state = S0; else
next_state = S2; default:
next_state = S0; endcase
 end
 // Output Logic (Moore Machine - Output Depends Only on State)
always @(*) begin case (state)
 S2: out = 1; // Detects "101"
default: out = 0; endcase
 end
endmodule
```
b. Testbench (fsm_tb.v)
```
module fsm_tb;
 // Inputs
reg clk; reg
reset;
 reg in;
 // Outputs
 wire out;
 // Instantiate the FSM
 fsm_machine uut (
 .clk(clk),
 .reset(reset),
 .in(in),
 .out(out)
 );
 // Clock Generation initial begin clk = 0;
forever #5 clk = ~clk; // 10 ns clock period
end
 // Stimulus initial
begin reset = 1;
in = 0;
 #10 reset = 0; // Deassert reset
 #10 in = 1;
 #10 in = 0;
 #10 in = 1;
 #10 in = 1;
 #10 in = 0;
 #10 in = 1;
#10 $stop;
 end
 // Monitor Output
initial begin
 $monitor("Time = %0d, State = %b, in = %b, out = %b", $time, uut.state, in,
out);
 end
endmodule
```
## Procedure:
1. Create a New Project:
• Launch Vivado and select Create Project.
• Choose RTL Project and provide a project name and location.
• Skip adding sources initially and proceed to the project summary.
2. Add Source Files:
• Add fsm_machine.v as the design source.
• Add fsm_tb.v as the simulation source.
3. Design Verification:
• Click on Run Synthesis to ensure there are no syntax errors.
4. Run Simulation:
• Right-click on the testbench (fsm_tb) and select Set as Top.
• Click on Run Simulation > Run Behavioral Simulation.
5. Analyze Waveform:
• After the simulation starts:
o Right-click on the waveform and select Add All Signals to Waveform.
o Observe how the state transitions based on the input in and how the
output out changes.
## Output:
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/18fd9eb0-f41f-4973-9161-8e084033d4a7" />

## Conclusion:
• A Moore-based FSM was successfully designed and simulated using Verilog
HDL.
• The FSM correctly detected the desired sequence "101" and provided output
accordingly. 
