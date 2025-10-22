Sequence Detector for pattern "01" Mealy and Moore
Problem
Design a finite-state machine (FSM) that detects the sequence "01" on an input bitstream. The machine should output 1 when the sequence "01" is recognized (overlapping occurrences allowed). Provide both Mealy and Moore implementations, state diagrams (described), state tables, and example input/output traces.
Mealy Machine
States:
S0: Start / no previous 0 seen (output depends on transition).
S1: Previous input was 0.
Transition and output function (Mealy):
From S0:
input 0 -> next S1, output 0
input 1 -> next S0, output 0
From S1:
input 0 -> next S1, output 0
input 1 -> next S0, output 1  (pattern "01" detected on this transition)
State table (Mealy):

Current State | Input | Next State | Output
     S0        |   0   |     S1     |   0
     S0        |   1   |     S0     |   0
     S1        |   0   |     S1     |   0
     S1        |   1   |     S0     |   1

Example trace (Mealy): Input: 0 1 0 1 1 0 1
Start in S0
Read 0: S0 --0/0--> S1   (output 0)
Read 1: S1 --1/1--> S0   (output 1)  <-- "01" detected
Read 0: S0 --0/0--> S1   (output 0)
Read 1: S1 --1/1--> S0   (output 1)  <-- "01" detected
Read 1: S0 --1/0--> S0   (output 0)
Read 0: S0 --0/0--> S1   (output 0)
Read 1: S1 --1/1--> S0   (output 1)  <-- "01" detected
Outputs: 0 1 0 1 0 0 1
Moore Machine
States:
A: Start / output 0 (no previous 0 seen)
B: Saw a 0 (output 0)
C: Output-1 state (represents that the previous transition completed "01", output 1)
State outputs: A -> 0, B -> 0, C -> 1
(Using Moore requires a state whose output is 1; the output appears while in that state.)
Transitions (Moore):
From A (output 0):
input 0 -> go to B
input 1 -> stay in A
From B (output 0):
input 0 -> stay in B
input 1 -> go to C   (we enter C when "01" observed)
From C (output 1):
input 0 -> go to B
input 1 -> go to A
Note: C produces output 1 for one clock cycle; after the next input we move out of C according to the input value.
State table (Moore):

Current State | Output | Input=0 Next | Input=1 Next
      A        |   0    |      B      |      A
      B        |   0    |      B      |      C
      C        |   1    |      B      |      A

Example trace (Moore): Input: 0 1 0 1 1 0 1
Start in A (output 0 before any input)
After each input we move to the next state and produce that state's output:
Read 0: A --0--> B (output 0)
Read 1: B --1--> C (output 1)  <-- "01" detected
Read 0: C --0--> B (output 0)
Read 1: B --1--> C (output 1)  <-- "01" detected
Read 1: C --1--> A (output 0)
Read 0: A --0--> B (output 0)
Read 1: B --1--> C (output 1)  <-- "01" detected
Outputs: 0 1 0 1 0 0 1
Remarks / Comparison
Mealy outputs depend on the current state and input (output on transition). It typically uses fewer states (here 2 states).
Moore outputs depend only on the state, so it may need an extra state (here 3 states) to produce the same immediate output behavior; Moore outputs are associated with states and therefore are conceptually registered one clock later in some implementations.
Both designs allow overlapping occurrences: e.g., input 0 1 0 1 detects both "01" occurrences.
State diagram (text)
Mealy diagram (text):

S0 --0/0--> S1
 S0 --1/0--> S0
 S1 --0/0--> S1
 S1 --1/1--> S0

A(0) --0--> B(0)
 A(0) --1--> A(0)
 B(0) --0--> B(0)
 B(0) --1--> C(1)
 C(1) --0--> B(0)
 C(1) --1--> A(0)
