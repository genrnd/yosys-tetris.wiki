This project purpose is to modify and adapt **yafpgatetris** code to make it friendly to current version of **Yosys** framework. Below is a description of major modifications we had to implement.

Most modifications refer to lack of support for multi-dimentional and composite data types in **Yosys**. One and only multi-dimentional data type supported should be written like this:
```
  reg [3:0] mem [0:15] [0:15];
  always @(posedge clk) begin
    y <= mem[a][b];
    mem[a][b] <= c;
  end
```
:warning::warning::warning: Space between square brackets is mandatory

This memory type is very restrictive. Particularly, memories can't be sliced. This forced us to flatten all SystemVerilog packed arrays to one-dimentional Verilog-style vectors. That is not a rewarding job.

Linmited support for multi-dimentional and composite data types decreases relevance of using **Yosys** for larger projects.