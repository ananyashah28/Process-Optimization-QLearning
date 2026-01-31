# Q-Learning Implementation for Process Optimization

A Q-Learning implementation for finding optimal routes in warehouse/facility environments.

## Overview
This project implements Q-Learning algorithm to optimize process routing through a 12-location warehouse system (A-L).

## Features
- Q-Learning algorithm for route optimization
- Warehouse environment with 12 locations
- Optimal pathfinding with intermediary stops
- Process optimization for logistics

## Usage
```bash
python Code/q_learning.py
```

## Requirements
- Python 3.x
- NumPy

## Algorithm
The implementation uses:
- Gamma (discount factor): 0.75
- Alpha (learning rate): 0.9
- 1000 training iterations
- Reward matrix defining location connections

## Example
Finds optimal route from location E → K → G through the warehouse system.