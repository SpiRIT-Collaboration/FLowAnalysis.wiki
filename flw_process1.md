## flw_process1.C, h, sh

TPC, BigRIPS, KATANA, Kyoto and NeuLAND data are combined into one root file.
If you don't like to read some of them, change the analysis flag in the shell script.
 

### Edit flw_process1.sh

1.  Set "RUNNUMBER1" as you want to analyze. 

`
\# *****> <Edit Here>
\# Set run number you want to analize. 
\# See **_procRun.sh_**

RUNNUMBER1=(\
"2542" "2543" "2544" "2545" "2546" "2547" "2548" "2549" \
"2550" "2551" "2552" "2553" "2554" "2555" "2556" "2557" "2558" "2559" \
"2560" "2562" "2563" "2564" "2565" "2566" "2567" "2568" "2569" "2570" \
"2571" "2572" "2573" "2574" "2575" "2576" "2578" "2579" "2580" "2581" \
"2582" "2583" "2584" "2585" "2586" "2587" "2588" "2589" "2590" "2591" \
"2592" "2593" "2594" "2595" "2596" "2597" "2598" "2599" "2600" "2601" \
"2603" "2604" "2605" "2607" "2609" "2610" \
"2613" "2617" "2618" "2619" "2620" "2621" "2622" "2623" \
"2624" "2632" "2633" "2634" "2643" "2645" "2646" "2647" "2648" \
"2649" "2650" "2652" "2653" \
)
`

2. Set VERSION={number}

This number is added to the output root file.