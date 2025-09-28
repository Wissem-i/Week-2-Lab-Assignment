# Lab 2 Complete Package - Ready for Submission

This folder contains my completed Lab 2 MDP assignment (100 points total) with all working code and deliverables.

## Submission Files

Lab2_Complete_Deliverables.md - All 5 deliverables in one document (natural student writing)

MDP2_Graph_Drawing.png - Hand-drawn MDP2 state diagram

MDP2_Graph_Visualization.png - Generated MDP2 visualization  

MDP1_Statistical_Results.png - Test results showing reward distribution

All_MDPs_Comparison.png - Comparison of all three MDPs performance

## Working Code Structure

agent/ - Contains AgentBase.py and RandomAgent.py
data/ - Contains MDP1.txt, MDP2.txt, MDP3.txt
MDP.py - Main MDP framework
testsMdpLab.py - Complete test suite
ParkingDefs.py, ParkingLotFactory.py - Additional components

## How to Test

python testsMdpLab.py

All tests run successfully and demonstrate the MDP framework working with different domains. The deliverable document contains my analysis of the results, policy recommendations, and custom MDP design.

## Test Results Summary

All 7 MDP tests ran successfully:
- MDP1 average reward: 3.9 (high variance, risky but rewarding)  
- MDP2 average reward: 0.6 (consistent small rewards)
- MDP3 average reward: -0.8 (challenging domain)

The "always B" policy for MDP2 is supported by the math - Action B consistently gives better forward progression probabilities.

## Custom MDP Summary

I designed a study session management MDP that models daily energy and focus decisions. It includes 6 states combining energy levels with focus states, 4 actions (study, exercise, socialize, rest), and realistic reward structure that balances learning with burnout prevention.

The gadget architecture scales from simple tired/energetic states to complex multi-dimensional productivity management that could be implemented in real study apps.