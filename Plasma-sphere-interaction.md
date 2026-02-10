## Introduction

This tutorial case is intended to show the user how to setup a plasma simulation using hybrid approach, i.e. simulating electrons . 

This example is inspired by the paper of [C. Capon _et al_., 2019](https://www.researchgate.net/publication/335006152_Early_experimental_ionosphere_drag_measurements_compared_with_numerical_predictions_using_pdFOAM) that did a numerical reconstruction of original experiment on charged drag by [E. D. Knechtel and W. C. Pitts, 1964](https://arc.aiaa.org/doi/abs/10.2514/3.2515). Charged drag comes from the interaction of charged particles and charged objects, sphere in this case, through electrostatic fields. The aim of this example is to reproduce the same result as in the paper by building the Pantera simulation step-by-step. This setup consists of hybrid Particle-in-Cell method, i.e. simulating electrons as fluid and other species (mainly ions) as particles while solving for the Poisson equation. This also includes the computation of the drag forces on any solid body using boundary analysis, either from direct collisions or from the electrostatic interaction.


