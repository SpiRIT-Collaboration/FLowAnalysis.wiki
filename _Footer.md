# Manual for Flow Analysis

## First step 



$ Edit run_analysis.sh

DBVERSION=25  --> Database version if it doesn't exist, no database is loaded.

VERSION=25    --> Output file version run####_BTt.v25.root

RUNNUMBER1=(${RNF132}) --> $RNF132 is defined in runList.sh

$ source run_analysis.sh

$ process &     --> run for files defined by RUNNUMBER1

$ exec          --> test run with the first run

{
$ export MEVT=  --> if run for all events, otherwise, export MEVT=## 

$ execb         --> test run with the first run
}

## Second step

$ Edit DoFlattening.sh

or

RUN={$RNF124} VER=25 SUFX=BTt root -q -b DoFlattening.C\(10\) --> Index 10: full event, 11:sub-event

## Third step

$ Edit DoRPAnalysis.sh


## Fourth step
$LC=0 UC=55 RUN={$RNF132} VER=$MNVERSION OUTVER=$MNOVER root DoFlow_adv.C

root [1] PsiAngleDependence()

$LC=0 UC=55 RUN={$RNF132} VER=$MNVERSION OUTVER=$MNOVER root DoFlow_adv.C

root [1] CentralityDependence()

## The Last step

$ source DoFlow.sh or DoFlow_adv.sh

$ runbatch

Make plots for v1 and v2 as a function of rapidity and pt for each rapidity bin. 