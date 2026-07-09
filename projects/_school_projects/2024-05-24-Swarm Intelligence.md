---
layout: post
title: "Swarm Intelligence: A swarm robotics project in ARGoS"
subtitle: A simulated Predator–Prey Scenario
tags: [ARGoS, Swarm Intelligence, Swarm Robotics, Artificial Intelligence, Lua, R]
thumbnail-img: /assets/img/swarm_intelligence_arena_layout.png
comments: true
---

For the course *Swarm Intelligence* at Vrije Universiteit Brussel, the project focused on designing a decentralized predator–prey strategy using swarm robotics. The goal was for a swarm of predator robots to collaborate and trap a prey robot for as many time steps as possible inside an arena.  

This post is a distilled version of my project report for the course.

## Motivation

Swarm robotics leverages simple local rules to produce complex and robust collective behavior. Inspired by natural systems such as ant colonies and bird flocking [[2]](#2), swarms benefit from:

- Flexibility  
- Scalability  
- Robustness through decentralized control  

This project explores a predator–prey scenario as a testbed for these principles. The idea:  
> Can a swarm of simple agents, with only local communication and sensing, coordinate effectively to trap a prey?

![project arena layout](/assets/img/swarm_intelligence_arena_layout.png){: width=50% :}

*arena layout*

## Problem Description

- **Arena:** Dodecagonal arena, prey placed randomly among predators.  
- **Prey behavior:** Random walk — straight line until obstacle, then random turn.  
- **Predators:**  
  - Proximity sensors  
  - Omnidirectional cameras to detect the prey’s red LED  
  - Range-and-bearing (RAB) sensors for local communication  
  - Independent wheel control for movement

Each run lasts **6000 time steps**. The **score** is the number of steps the prey remains trapped (only starts counting after 100 trapped steps).

The simulation was implemented in **ARGoS** [[1]](#1), a modular simulator for swarm robotics, using the scripting language **Lua**.

## Implementation

Each predator runs the same control loop every time step. Its behavior depends on local perception and neighbor signals:

1. **Prey detected directly:**  
   - Broadcast pursuit signal to neighbors.  
   - Move towards prey using flocking via **Lennard-Jones (LJ) Potential** to maintain optimal spacing.

   $$
   F_{LJ}(r) = -4\epsilon \left[ \left(\frac{\sigma}{r}\right)^4 - \left(\frac{\sigma}{r}\right)^2 \right]
   $$

2. **Prey not visible but neighbor signals received:**  
   - Follow the closest predator in the pursuit chain.  
   - Maintain formation with other nearby predators.

3. **No signals or prey detected:**  
   - Random walk until new information is available.

Once close to the prey, predators stop moving to form a dynamic trap, while others maneuver around it.

![state diagram of robot behavior](/assets/img/swarm_intelligence_state_diagram.png)

*State diagram of predator behavior*

## Experimental Setup

Baseline configuration:
- **Swarm size:** 20 predators  
- **RAB range:** 1.5 units  
- **Camera aperture:** 82.4°  

Typical runs trapped the prey for **≈5500 out of 6000 time steps**.

Two key properties were investigated:
- **Scalability:** Varying swarm size  
- **Locality:** Varying sensor/communication range

Each configuration was run **10 times** to account for stochasticity.

## Results

### Scalability

![Scalability boxplots](/assets/img/swarm_intelligence_Scalability_boxplot1.svg)
![Scalability boxplots](/assets/img/swarm_intelligence_Scalability_boxplot2.svg)

*Scalability boxplots (Swarm size 3–60)*

- Small swarms (3–6 bots) showed **high variance**, with some runs failing entirely.
- Larger swarms (≥8 bots) produced more **consistent high scores**, around 5000+ time steps.
- Beyond ~45 bots, adding more predators offered diminishing returns (arena coverage reached saturation).

### Locality

![Locality boxplots](/assets/img/swarm_intelligence_Locality_boxplot1.svg)

*Locality boxplots (RAB range 0.1–3)*

- Extremely short communication ranges (e.g. 0.1) led to **complete failure** (random walk, no coordination).
- Increasing RAB range improved performance steadily up to ~1.3–1.5, after which the benefit plateaued.
- Better communication enabled faster convergence and longer trapping.

## Visualization


![Experiment example gif](/assets/gifs/Swarm_intelligence_project.gif)

*Visual of example scenario* 

This clearly illustrates how a single detection triggers a chain reaction through local signaling, allowing the swarm to converge on the prey rapidly. Notice how the predators stop moving upon nearing the prey and naturally space out to avoid getting in each other’s way.

## Discussion

- **Local rules scale up:** A simple pursuit and flocking behavior led to coordinated trapping without centralized control.  
- **Communication is crucial:** Even modest RAB ranges greatly improved success rates.  
- **Diminishing returns:** Beyond certain swarm sizes and ranges, gains in performance are reduced due to arena constraints.

## Conclusion

This project demonstrates how core swarm intelligence principles (local communication, flocking, and decentralized control) can solve a coordinated predator–prey task with relatively simple rules.  

Main conclusions:
- Increasing swarm size and communication range improves trapping performance.
- Swarm-level behavior emerges from minimal agent-level logic.
- The system remains robust despite stochastic prey movement.

## References

<a id="1">[1]</a>  
[ARGoS: A Modular, Multi-Engine Simulator for Heterogeneous Swarm Robotics](https://www.argos-sim.info/)  
Pinciroli, C. et al. (2011).  
*IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*.

<a id="2">[2]</a>  
[Swarm Intelligence: From Natural to Artificial Systems](https://academic.oup.com/book/40811)  
Bonabeau, E., Dorigo, M., & Theraulaz, G. (1999).  
*Oxford University Press*.

---

*Project by Ward Van den Bossche*  
*Swarm Intelligence Course Project — 2024*
