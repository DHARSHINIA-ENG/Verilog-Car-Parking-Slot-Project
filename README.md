# **Simulation of Automatic Parking Slot Controller using Verilog HDL**

---

## **Aim**
To design an automated Verilog-based parking controller that detects vehicle entry and exit, maintains real-time slot availability using memory and counters, and displays the available slots using a seven-segment display.

---

## **Apparatus Required**
- Computer with **Vivado Design Suite** installed  
---

## **Objective**

The objective of this project is to design a Parking Controller System that can:
1. Automatically detect when vehicles enter or exit using sensors.
2. Maintain a count of occupied and available slots.
3. Store the slot status using memory arrays.
4. Control the gate using a finite state machine.
5. Display the number of available slots on a seven-segment display.

---
## Block Diagram 
<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/784c6edb-95b8-42f4-8c07-625bee818d8e" />


## Verilog Code 
```
`timescale 1ns/1ps
module parking_system(
    input clk,
    input rst,
    input entry_sensor,
    input exit_sensor,
    output reg gate_open,
    output [6:0] seg,
    output reg [3:0] available
);

parameter TOTAL_SLOTS = 4;
reg slot_mem [0:TOTAL_SLOTS-1];
reg [3:0] count;

parameter IDLE = 0, CHECK_ENTRY = 1, CHECK_EXIT = 2, OPEN_GATE = 3;
reg [1:0] state;

reg [6:0] seg_r;
assign seg = seg_r;

integer i;
reg found;

always @(posedge clk or posedge rst) begin
    if (rst) begin
        count <= 0;
        available <= TOTAL_SLOTS;
        gate_open <= 0;
        state <= IDLE;
        for (i = 0; i < TOTAL_SLOTS; i = i + 1)
            slot_mem[i] <= 0;
    end
    else begin
        case (state)

            IDLE: begin
                gate_open <= 0;
                if (entry_sensor)
                    state <= CHECK_ENTRY;
                else if (exit_sensor)
                    state <= CHECK_EXIT;
            end

            CHECK_ENTRY: begin
                if (count < TOTAL_SLOTS) begin
                    found = 0;
                    for (i = 0; i < TOTAL_SLOTS; i = i + 1) begin
                        if (!slot_mem[i] && !found) begin
                            slot_mem[i] <= 1;
                            count <= count + 1;
                            available <= TOTAL_SLOTS - (count + 1);
                            found = 1;
                        end
                    end
                    if (found)
                        state <= OPEN_GATE;
                    else
                        state <= IDLE;
                end
                else
                    state <= IDLE;
            end

            CHECK_EXIT: begin
                if (count > 0) begin
                    found = 0;
                    for (i = TOTAL_SLOTS-1; i >= 0; i = i - 1) begin
                        if (slot_mem[i] && !found) begin
                            slot_mem[i] <= 0;
                            count <= count - 1;
                            available <= TOTAL_SLOTS - (count - 1);
                            found = 1;
                        end
                    end
                    if (found)
                        state <= OPEN_GATE;
                    else
                        state <= IDLE;
                end
                else
                    state <= IDLE;
            end

            OPEN_GATE: begin
                gate_open <= 1;
                state <= IDLE;
            end

        endcase
    end
end

always @(*) begin
    case (available)
        0: seg_r = 7'b1000000;
        1: seg_r = 7'b1111001;
        2: seg_r = 7'b0100100;
        3: seg_r = 7'b0110000;
        4: seg_r = 7'b0011001;
        default: seg_r = 7'b1111111;
    endcase
end

endmodule
```

## Testbench 
``` 
module parking_system_tb();

reg clk, rst;
reg entry_sensor, exit_sensor;
wire gate_open;
wire [6:0] seg;
wire [3:0] available;

parking_system UUT(
    .clk(clk),
    .rst(rst),
    .entry_sensor(entry_sensor),
    .exit_sensor(exit_sensor),
    .gate_open(gate_open),
    .seg(seg),
    .available(available)
);

initial begin
    clk = 0;
    forever #5 clk = ~clk;
end

initial begin
    rst = 1; entry_sensor = 0; exit_sensor = 0;
    #20 rst = 0;

    #20 entry_sensor = 1; #20 entry_sensor = 0;
    #40 entry_sensor = 1; #20 entry_sensor = 0;
    #60 entry_sensor = 1; #20 entry_sensor = 0;
    #80 exit_sensor = 1; #20 exit_sensor = 0;
    #60 entry_sensor = 1; #20 entry_sensor = 0;
    #60 exit_sensor = 1; #20 exit_sensor = 0;
    #60 exit_sensor = 1; #20 exit_sensor = 0;

    #200 $finish;
end

endmodule
```

## Simulation Output 
---

<img width="1920" height="1080" alt="Screenshot 2025-11-14 112409" src="https://github.com/user-attachments/assets/c79282bc-d95e-4b69-a08b-2d0d303b3de3" />

## FPGA Implementation

![WhatsApp Image 2025-11-19 at 14 08 59_52a64836](https://github.com/user-attachments/assets/d5ddbedb-6a4e-4505-af56-def076dcd7f7)


---
## Result
The system successfully detected vehicle movements, updated slot status accurately, and displayed the correct number of available parking spaces, fulfilling all functional objectives of the parking controller design.
