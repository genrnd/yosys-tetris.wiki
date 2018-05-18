### yosys-tetris project is "in development"

Currently Yosys sucessfully analyzes all project files using Verilog-2005 frontend, makes design hierarchy and some optimization passes. It get stuck on
```
19.9.5.3. Executing OPT_MUXTREE pass (detect dead branches in mux trees).
```
phase, which seems to run indefinitely with no output.

Compilation log file is saved as `yosys.log` in repository root directory

### Detailed task list and status:

- [x] rewrite enums
- [x] rewrite typedefs
- [x] flatten packed vectors or rewrite to memories when possible
- [x] remove fifo from user_input.v
- [x] test VQM netlist import to Quartus
- [x] move PLL from RTL top module to external wrapper
- [x] set up Quartus project
- [ ] synthesize with Yosys
- [ ] import VQM netlist and compile with Quartus
- [ ] compare project resource utilization when synthesizing in Quartus and in Yosys
- [ ] documеntation, wikis, other