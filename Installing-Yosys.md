### Yosys installation
```
git clone https://github.com/YosysHQ/yosys.git
sudo apt-get install build-essential clang bison flex libreadline-dev gawk \
   tcl-dev libffi-dev git mercurial graphviz xdot pkg-config python3
make config-gcc
make install
```
### Testing Yosys installation
```
make test
```
You will also need latest **Icarus Verilog** to run the tests
* https://github.com/steveicarus/iverilog

### Our setup
Initially we have installed **Yosys** commit `dd5fab69c135135fa46b6325a39c184a2ddc6156` but haven't found `synth_intel` command there. We have found earlier commit

* 9ac560f 2018-01-09 18:42:19 +0100  Add "dffinit -highlow" and fix synth_intel [Clifford Wolf]

that stated `synth_intel` command presence. We tried that, but had compilation error with **abc** tool. **Abc** tool is being used for technology mapping of Yosys's internal gate library to a target architecture. It is, actually, **berkeley-abc** and is a part of **Yosys**. Compilation error were caused by command
* hg clone https://bitbucket.org/alanmi/abc

which is legal, but the repository has been moved from **Bitbucket** to **GitHub** for that time...
* https://github.com/berkeley-abc/abc

So, we chosen to pull commit `37504a4` of **abc**, make that, and set `ABCEXTERNAL` parameter in Yosys' Makefile
```
# set ABCEXTERNAL = <abc-command> to use an external ABC instance
# Note: The in-tree ABC (yosys-abc) will not be installed when ABCEXTERNAL is set.
ABCEXTERNAL ?= /home/const/dev/yosys/abc/abc
```
After that we got **Yosys** installation with `synth_intel` command supported