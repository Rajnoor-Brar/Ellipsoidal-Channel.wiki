Welcome to the Ellipsoidal-Channel wiki!

### Introduction
A channel is a surface formed as the envelope of a family of spheres, each with its center on a space curve called the directrix. We’ll generalize this definition to ellipsoids for our specific case. Channel surfaces in topology are formed by sweeping a sphere along a directrix. The directrix determines whether the channel surface is open or closed.

![Channel as sweep of Sphere](https://en.wikipedia.org/wiki/Channel_surface#/media/File:Canal-helix-s.svg)

We aim to plot a channel in MATLAB using two directrices as focal points of rotational ellipsoids. We assume that the two axes other than the focal axis are equal (b = c), which we will refer to as the minor axis or axes. We are provided with a list of discrete position coordinates for the two directrices and the corresponding lengths of either the semi-major or the semi-minor axis.

### Project
Whole process takes discrete steps reliant on output of previous. Each step may be executed in varying methods without altering other steps so long output remain in a specific format. This allows for a modular approach where code for each step and its variants is stored in separated files, and executed in order through master file with `run()` command.