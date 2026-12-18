# FSM_for_Sequence_Detector
# EXP NO.6.A. Sequence Detector Using Moore Machine and Mealy Machine

# Aim
To design and simulate a Finite-State-Machine-for-Sequence-Detector-1011 using Verilog HDL, and verify its functionality through a testbench in the Vivado 2023.1 environment.

# Apparatus Required
Vivado 2023.1
 
# Procedure
1.  Launch Vivado 2023.1 Open Vivado and create a new project.
2.  Design the Verilog Code Write the Verilog code for the RAM,ROM,FIFO Create the Testbench Write a testbench to simulate the memory behavior.
3.  The testbench should apply various and monitor the corresponding output.
4.  Create the Verilog Files Create both the design module and the testbench in the Vivado project. Run Simulation Run the behavioral simulation to verify the output.
5.  Observe the Waveforms Analyze the output waveforms in the simulation window, and verify that the correct read and write operation.
6.  Save and Document Results Capture screenshots of the waveform and save the simulation logs. These will be included in the lab report.

# Code
# Mealy 1011

# Verilog code
```

module mealy_1011(
    input clk,
    input rst,
    input din,
    output reg dout
);

reg [1:0] state;

parameter S0 = 2'b00,
          S1 = 2'b01,
          S10 = 2'b10,
          S101 = 2'b11;

always @(posedge clk or posedge rst)
begin
    if (rst)
    begin
        state <= S0;
        dout <= 0;
    end
    else
    begin
        dout <= 0;

        case(state)

            S0:
            begin
                if(din)
                    state <= S1;
                else
                    state <= S0;
            end

            S1:
            begin
                if(din)
                    state <= S1;
                else
                    state <= S10;
            end

            S10:
            begin
                if(din)
                    state <= S101;
                else
                    state <= S0;
            end

            S101:
            begin
                if(din)
                begin
                    dout <= 1;
                    state <= S1;
                end
                else
                    state <= S10;
            end

            default: state <= S0;

        endcase
    end
end

endmodule

```
# Test bench
```

module mealy_1011_tb;

reg clk, rst, din;
wire dout;

mealy_1011 uut(
    .clk(clk),
    .rst(rst),
    .din(din),
    .dout(dout)
);

always #5 clk = ~clk;

initial
begin
    clk = 0;
    rst = 1;
    din = 0;

    #10 rst = 0;

    // Input sequence: 1011011
    #10 din = 1;
    #10 din = 0;
    #10 din = 1;
    #10 din = 1;
    #10 din = 0;
    #10 din = 1;
    #10 din = 1;

    #20 $finish;
end

initial
begin
    $monitor("Time=%0t din=%b dout=%b",
             $time, din, dout);
end

endmodule

```
# output Waveform
<img width="1575" height="927" alt="image" src="https://github.com/user-attachments/assets/50790e23-989e-4489-aec6-33cacce4f2d4" />

# Moore 1011
# write verilog code
```

module moore_1011(
    input clk,
    input rst,
    input din,
    output reg dout
);

reg [2:0] state;

parameter S0    = 3'b000,
          S1    = 3'b001,
          S10   = 3'b010,
          S101  = 3'b011,
          S1011 = 3'b100;

always @(posedge clk or posedge rst)
begin
    if(rst)
        state <= S0;
    else
    begin
        case(state)

            S0:
                if(din)
                    state <= S1;
                else
                    state <= S0;

            S1:
                if(din)
                    state <= S1;
                else
                    state <= S10;

            S10:
                if(din)
                    state <= S101;
                else
                    state <= S0;

            S101:
                if(din)
                    state <= S1011;
                else
                    state <= S10;

            S1011:
                if(din)
                    state <= S1;
                else
                    state <= S10;

            default:
                state <= S0;

        endcase
    end
end

always @(*)
begin
    if(state == S1011)
        dout = 1;
    else
        dout = 0;
end

endmodule

```
# Test bench
```

module moore_1011_tb;

reg clk, rst, din;
wire dout;

moore_1011 uut(
    .clk(clk),
    .rst(rst),
    .din(din),
    .dout(dout)
);

always #5 clk = ~clk;

initial
begin
    clk = 0;
    rst = 1;
    din = 0;

    #10 rst = 0;

    // Input sequence: 1011011
    #10 din = 1;
    #10 din = 0;
    #10 din = 1;
    #10 din = 1;
    #10 din = 0;
    #10 din = 1;
    #10 din = 1;

    #20 $finish;
end

initial
begin
    $monitor("Time=%0t din=%b dout=%b",
             $time, din, dout);
end

endmodule

```
# output Waveform
<img width="1572" height="926" alt="image" src="https://github.com/user-attachments/assets/7170a08c-283f-4255-afe3-9a9bddd25c77" />

# Conclusion 
The Mealy and Moore state machine for sequence 1011 was designed and successfully simulated using Verilog HDL. The testbench verified both the write and read functionalities by simulating the sequence operations and observing the output waveforms.

