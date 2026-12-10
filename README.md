#Continuous Relational Computing (CRC)

Proposed Architecture and Initial Proof of Concept

Research concept: An alternative computing paradigm based on variables, mathematical equations, and continuous interactions rather than instruction-based execution.

⸻

1. Core Concept

Traditional computers operate by executing instructions. A program describes a sequence of operations, and the processor executes those operations while modifying the state stored in memory.

Continuous Relational Computing (CRC) proposes a different paradigm:

Instead of telling a computer which operations to execute, we define a system of variables, equations, and relationships. The computing mechanism instantiates this system and allows it to evolve according to its defined mathematical rules.

Computation is not expressed as a sequence of instructions, but as the evolution of a dynamic system.

The equations define the system.
The variables represent its state.
The relationships define its interactions.

The underlying computational substrate provides the mechanism through which the system evolves.

2. Proposed Architecture

The proposed system consists of five layers.

A. Variable Layer

Each variable represents an element of the system and maintains its state.

A variable may contain:

* A continuous numerical value.
* A rate of change.
* Physical or mathematical properties.
* A position within the computational space.

B. Equation Layer

Equations define relationships between variables.

For example:

[
\frac{dx}{dt}=-k(x-y)
]

[
\frac{dy}{dt}=k(x-y)
]

Equations are not instructions. They define how the states of variables relate to one another and how those states evolve.

C. Interaction Network

Variables and equations form a connected network.

Each variable interacts only with the variables that influence it, unless explicitly defined otherwise.

The network is dynamic: variables, equations, and connections can be added while the system is running.

D. Evolution Engine

The evolution engine provides the mechanism through which the system evolves according to its equations.

In a future physical implementation, the goal would be to make this evolution occur through continuous physical interactions rather than discrete instruction execution.

For the initial PoC, the evolution engine will be a software-based simulator.

E. Observation Layer

Provides the ability to observe:

* Variable states.
* Relationships and connections.
* Evolution rates.
* Propagation of changes.
* Overall system behavior.

The observation layer should remain separate from the system itself.

3. Architectural Principles

1. No Instruction-Based Execution: The system is defined through equations and relationships rather than imperative instruction sequences.
2. Dynamic Structure: Variables, equations, and connections can be added during runtime.
3. Locality: Interactions should be local whenever possible.
4. Finite Propagation: Information does not propagate instantaneously between distant components. Propagation depends on distance and the properties of the interaction medium.
5. No Global Clock Assumption: The architecture does not require a central clock synchronizing all variables.
6. Substrate Independence: The same mathematical system should be implementable on different computational substrates, although precision and behavior may differ.

4. Separating the Model from Its Implementation

An important architectural distinction is the separation between:

Model: The variables, equations, and relationships.

Substrate: The physical or computational mechanism that implements the model.

The initial PoC will use conventional software running on a digital computer as its substrate.

Future implementations could explore analog or hybrid hardware.

It is important to acknowledge that a software simulation still relies on discrete numerical computation and numerical integration. It simulates the continuous-computing paradigm but is not itself a physically continuous computer.

⸻

5. Proof of Concept

Objective

Build a small system in which variables are connected through mathematical equations and the system evolves according to local interactions.

The PoC should investigate:

* Can a system be defined without explicitly programming its behavior as a sequence of instructions?
* Can variables and relationships be added dynamically during runtime?
* Does a local change propagate through the network in a localized manner?
* Can complex behavior emerge from a relatively small set of equations?
* What advantages and disadvantages does this approach have compared with conventional simulation?

First Experiment: A Chain of Coupled Oscillators

Build a network of 21 variables arranged in a linear chain.

Each variable represents an oscillator with a state and velocity.

Each oscillator interacts only with its immediate neighbors.

The equations:

[
\frac{dx_i}{dt}=v_i
]

[
\frac{dv_i}{dt}=
-\omega^2x_i+
k(x_{i-1}-2x_i+x_{i+1})
]

Where:

* (x_i) is the state of variable (i).
* (v_i) is its rate of change.
* (\omega) is the natural frequency.
* (k) is the coupling strength between neighboring oscillators.

Appropriate boundary conditions should be defined at both ends of the chain.

Experiment Scenario

1. Initialize all variables in a resting state.
2. Apply a disturbance to the first variable only.
3. Observe how the disturbance affects its neighbors.
4. Track how the disturbance propagates through the chain.
5. Measure the response time of each variable.
6. Add a new variable to the network during runtime and observe its impact.

To test finite propagation rigorously, introduce an explicit propagation delay for each connection:

[
\tau=\frac{d}{c}
]

Where:

* (d) is the distance between components.
* (c) is the propagation speed.

Important: Ordinary coupled differential equations may exhibit arbitrarily small instantaneous mathematical influences across the network. Explicit delays or a hyperbolic field model are needed to impose a strict propagation boundary.

6. Metrics and Observations

Metric	What we want to investigate
Propagation Time	How long it takes for a disturbance to reach different regions
Locality	Whether changes affect only nearby components
Structural Modification	Whether variables can be added during runtime
Stability	Whether the system remains stable over time
Energy Conservation	Whether energy is conserved in a closed model
Computational Cost	How cost scales with the number of variables and connections

7. Comparison with Conventional Computing

Implement the same system using a conventional ODE simulator.

Compare:

* Numerical accuracy.
* Execution time.
* Memory consumption.
* Complexity of adding variables.
* Cost of modifying the network structure.
* Ability to exploit parallel computation.

We should not assume that the new simulator will be faster.

At this stage, the objective is to investigate the architecture and its properties, not to demonstrate hardware performance advantages.

8. Suggested Technology Stack

* Python
* NumPy
* SciPy
* NetworkX
* Matplotlib

A standalone engine could eventually be implemented in Rust or C++.

Initial Software Structure

crc/
  model/
    variable.py
    equation.py
    interaction.py
    network.py
  engine/
    evolution.py
    solver.py
    propagation.py
  experiments/
    coupled_oscillators.py
    dynamic_network.py
  visualization/
    network_view.py
    state_plot.py
  benchmarks/
    conventional_solver.py
    crc_solver.py

9. Research Hypotheses

H1 — Dynamic Composition

A system defined through equations and relationships can support the addition of variables and connections at runtime without modifying its fundamental execution mechanism.

H2 — Locality

An architecture based on local interactions can reduce unnecessary computation in regions unaffected by a change.

H3 — Distributed Evolution

Complex dynamic systems can be implemented through networks of local components without requiring global synchronization.

H4 — Local Time and Propagation

A system can be designed with local evolution rates and finite propagation delays.

H5 — Substrate Independence

The mathematical model can be separated from the physical substrate responsible for implementing it.

⸻

10. Long-Term Vision

The PoC is the first step toward investigating a computing architecture in which:

* The program is a mathematical structure.
* Variables are the components of the system.
* Equations define the interaction mechanisms.
* Computation is the evolution of the system.
* The physical substrate enables that evolution.

The long-term objective is to investigate whether a new computing architecture can be developed in which a processor does not execute instructions, but instead provides a physical mechanism for instantiating and evolving dynamic mathematical systems.

⸻

11. Recommended Development Roadmap

Phase 1 — A 21-Variable Network

Build the oscillator network, perturb one variable, and observe how the disturbance propagates.

Goal: Demonstrate that a system can be defined and investigated through local mathematical relationships.

Phase 2 — Runtime Structural Modification

Add variables and connections while the system is already evolving, without stopping and rebuilding the entire simulation.

Goal: Investigate the concept of a dynamically evolving computational network.

Phase 3 — Local Time and Computational Load

Introduce propagation delays, interaction costs, and an experimental model in which the evolution rate depends on available computational resources.

Goal: Investigate hypotheses concerning computational substrate limitations.

12. Potential Advantages to Investigate

Three potential advantages are particularly interesting:

1. Natural Parallelism

Independent variables or variables connected through local relationships may evolve concurrently.

2. Dynamic Composition

New components can be added to an existing system without rewriting the entire program.

3. Emergent Computation

Complex behavior may emerge from simple interactions without explicitly programming every individual step.

These are potential advantages, not established results. Conventional digital systems can also support parallelism, graph-based computation, and runtime structural modification.

The research must identify concrete cases in which this architecture provides an additional benefit.

⸻

13. Initial Research Question

The central question behind CRC is:

Can computation be implemented as the continuous evolution of a dynamically constructed mathematical system, rather than as the execution of discrete instructions?

The initial PoC will investigate this question in software before attempting any physical hardware implementation.



