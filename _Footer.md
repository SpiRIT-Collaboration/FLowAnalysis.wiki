# Manual for Flow Analysis

$ Edit run_analysis.sh
`
DBVERSION=25  --> Database version if it doesn't exist, no database is loaded.

VERSION=25    --> Output file version run####_BTt.v25.root

RUNNUMBER1=(${RNF132}) --> $RNF132 is defined in runList.sh
> 1. 
$ source run_analysis.sh

$ process &     --> run for files defined by RUNNUMBER1

$ exec          --> test run with run2841

$ execb         --> test run with run2843
> 
## DoFlow.C
Make plots for v1 and v2 as a function of rapidity and pt for each rapidity bin. 