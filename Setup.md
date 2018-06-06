Installation
Before installtion define two	environments like

export SPIRITROOT=SpiRITROOT.06

export SPIRITROOTPATH=/cache/scr/spirit/mizuki/$SPIRITROOT

***

$ mkdir build

$ cd build

$ cmake ../ -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++

$ make -j

$ source config.sh

$ cd macros

$ soruce flw_process1.sh


***
 Run list is seen in runList.sh

 Edit FLowAnalysis/macros/flw_process1.sh
