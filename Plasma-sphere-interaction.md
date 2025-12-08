---
title: Plasma sphere interaction
---


## Introduction

This tutorial case is intended to show the user how to the setup a plasma simulation with fluid electrons and particle ions. This also includes the computation of the drag forces on any solid body using boundary analysis which is caused from the direct collision of plasma particles and electrostatic interaction between the plasma and the solid body. 

This case is inspired by the original experiment on charged drag from [E. D. Knechtel and W. C. Pitts, 1964](https://arc.aiaa.org/doi/abs/10.2514/3.2515) and from a simulation comparison by [C. Capon _et al_., 2019](https://www.researchgate.net/publication/335006152_Early_experimental_ionosphere_drag_measurements_compared_with_numerical_predictions_using_pdFOAM). The aim is to reproduce such results by building the Pantera simulation step by step.


