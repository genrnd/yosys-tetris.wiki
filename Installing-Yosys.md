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
### More information

See https://github.com/YosysHQ/