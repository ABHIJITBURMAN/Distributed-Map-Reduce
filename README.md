# Distributed MapReduce - MIT 6.824 Lab 1

## Overview

This project implements a simplified MapReduce system based on the original [Google MapReduce paper](https://pdos.csail.mit.edu/6.824/papers/mapreduce.pdf) (Dean & Ghemawat, 2004) as part of MIT's 6.824 Distributed Systems course. The implementation is written in Go and focuses on building a fault-tolerant distributed computing framework.

## Background: MapReduce Programming Model

MapReduce is a programming model designed for processing and generating large datasets across clusters of commodity machines. The model abstracts away the complexities of parallelization, fault tolerance, data distribution, and load balancing.

### Core Concepts

**Map Function**: Processes input key/value pairs and generates a set of intermediate key/value pairs.

**Reduce Function**: Merges all intermediate values associated with the same intermediate key, producing an aggregated set of output values.

**Key Features**:
- **Automatic Parallelization**: The runtime system automatically distributes computations across multiple machines
- **Fault Tolerance**: Built-in recovery from machine failures by re-executing failed tasks
- **Scalability**: Capable of processing terabytes of data across thousands of machines
- **Data Locality**: Optimizes by scheduling Map tasks on machines holding input data replicas

## Lab 1 Assignment Objectives

The primary goals of this lab are to:
1. Gain experience programming in Go
2. Understand fundamental concepts of fault-tolerant distributed systems
3. Build a working MapReduce implementation with coordinator-worker architecture

## System Architecture

### Components to Implement

#### 1. Worker Process (`mr/worker.go`)
- Calls application-defined Map and Reduce functions
- Handles reading input files and writing output files
- Communicates with coordinator via RPC to:
  - Request tasks
  - Execute assigned tasks
  - Report task completion status

#### 2. Coordinator Process (`mr/coordinator.go`)
- Single coordinator instance manages the entire system
- Distributes Map and Reduce tasks to workers
- Tracks task execution status
- Implements fault tolerance by detecting worker failures
- Re-assigns tasks if workers fail to complete within timeout (typically 10 seconds)

#### 3. RPC Communication (`mr/rpc.go`)
- Defines RPC interfaces for worker-coordinator communication
- Handles task assignment requests and status updates

### Execution Flow

1. **Input Splitting**: Input data is divided into multiple pieces for parallel processing
2. **Map Phase**: 
   - Map tasks process input splits in parallel
   - Generate intermediate key/value pairs
   - Write intermediate results to files (naming convention: `mr-X-Y` where X = map task number, Y = reduce task number)
3. **Shuffle Phase**: Intermediate data is partitioned and grouped by key
4. **Reduce Phase**:
   - Reduce tasks collect intermediate files
   - Merge values for each unique key
   - Produce final output

## Implementation Details

### Fault Tolerance Requirements

- Detect worker crashes and unresponsive workers
- Reassign incomplete tasks to healthy workers
- Ensure system makes progress despite worker failures
- Handle both Map and Reduce task failures

### Provided Resources

- Scaffolding code with main routines for coordinator and worker
- Example MapReduce applications:
  - Word count
  - Text indexer
- Test script (`test-mr.sh`) for verification

### Testing

The assignment includes comprehensive tests for:
- Correctness of Map and Reduce operations
- Parallel execution
- Crash recovery and fault tolerance
- Edge cases and race conditions

## Key Challenges

1. **Concurrency**: Managing parallel task execution and shared state
2. **Fault Detection**: Identifying and handling worker failures
3. **Task Scheduling**: Efficiently distributing work across available workers
4. **Data Management**: Handling intermediate file creation and cleanup
5. **RPC Communication**: Implementing reliable worker-coordinator communication

## Reference Paper

This implementation is based on:
> Dean, J., & Ghemawat, S. (2004). MapReduce: Simplified Data Processing on Large Clusters. 
> *OSDI'04: Sixth Symposium on Operating System Design and Implementation*.
> 
> Paper: https://pdos.csail.mit.edu/6.824/papers/mapreduce.pdf

The paper introduced MapReduce as a revolutionary approach to distributed computing, enabling programmers without extensive parallel systems experience to leverage vast distributed resources efficiently.
