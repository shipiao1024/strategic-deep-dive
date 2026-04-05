# Problem Decomposition

## Purpose

Do not use one universal expansion template for every problem.

Choose the correct decomposition structure based on the primary problem type.

## Problem Types

Use one primary type first. Add one secondary type only if necessary.

Supported primary types:

1. strategic choice
2. architecture evolution
3. organizational coordination
4. product or demand definition
5. technical implementation

## Templates

### Strategic Choice

- objective function
- key constraints
- available paths
- path cost
- risk structure
- time window
- resource requirement
- validation signal

### Architecture Evolution

- system boundary
- core modules
- interface relationships
- data and control flow
- timing constraints
- resource constraints
- failure modes
- validation method

### Organizational Coordination

- role boundaries
- responsibility ownership
- incentive conflicts
- decision chain
- collaboration interfaces
- information flow
- failure points
- governance mechanism

### Product or Demand Definition

- user objective
- use scenarios
- core value
- constraints
- key interaction pattern
- alternatives
- failure scenarios
- validation metrics

### Technical Implementation

- implementation boundary
- core mechanism
- dependency relationships
- timing and concurrency
- resource consumption
- failure propagation
- maintainability
- test and validation

## Rules

- Do not mix all templates by default
- Let decomposition serve the root problem
- If the topic spans multiple types, start with the primary type and only borrow a secondary template where the root problem truly requires it
