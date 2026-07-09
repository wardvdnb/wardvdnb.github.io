---
layout: post
title: Reinforcement Learning - Lunar Lander
subtitle: Two RL Agent implementations for lunar lander task
tags: [Reinforcement Learning, Gradient-free, Python, Pytorch, Neural Networks]
thumbnail-img: /assets/gifs/RL_project.gif
comments: true
---

For the course *Reinforcement learning* at Vrije Universiteit Brussel, the project focused on the [LunarLanderContinuous](https://gymnasium.farama.org/environments/box2d/lunar_lander/) task of the OpenAI Gym. In particular, we had to implement two different "gradient-free" RL approaches in pytorch: one was on "zeroth-order" optimization while the other was a population based one. A small neural network took as input the continuously valued parameters of the lunar lander, which includes angles, x and y coordinates and velocities. Then it outputs the best possible action to take in the next step: fire left, right or main engine, or simply do nothing. The idea is that the lunar lander lands in between the goal posts while exerting as little energy as possible. 

![Lunar lander example episode gif](/assets/gifs/RL_project.gif)

*Example episode of the final policy*

The project showed that gradient-free methods have its advantages, and in this particular case can compete with those such as "policy gradient" that use gradient descent as its primary mechanism for updating parameters. Still the basic concepts of RL applied: a balance must be struck between exploration and exploitation.

Thanks for reading!