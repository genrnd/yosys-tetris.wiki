
### To run this project:

  * install **Yosys** and its prerequisites from latest souces at https://github.com/YosysHQ. We work on **Yosys** commit `a728193` and external **ABC** tool commit `37504a4`. Please see [[Installing Yosys]] and [[Our Yosys setup]] wiki pages for more information.
  * clone project repository from https://github.com/genrnd/yosys-tetris
  * launch `run.sh` from project repository in Linux terminal

### Expected compilation results

  * **Yosys** compilation products will be stored in project root directory
  * compilation log will be stored as `yosys.log` in project root directory
  * `vqm` netlist will be stored in project root directory in case of sucessful compile (we don't got it yet)
  * after getting `vqm` netlist please open `yosys-tetris.qpf` project in latest Intel Quartus Lite software and launch compilation
  * resulting `sof` file is suitable for Intel Cyclone V chip, part number 5CGXFC7C7F23C8

### Current project status

Current project status is described on [[Project status]] wiki page