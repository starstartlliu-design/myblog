---
title: "How a 0.35 mm Silicon Carbide Waveguide Distributes Light"
date: 2026-12-14
draft: false
math: true
toc: true
tags: [AR, Optics]
categories: ["M2 Transversal Project"]
slug: silicon-carbide-diffractive-waveguide
---

*AR Glasses · Preliminary Literature Review 02*

## Introduction and Research Motivation

Making an AR waveguide thinner changes how often light meets the structures that extract it. If each encounter removes the same fraction of the remaining power, the first part of the display can appear bright while the far end receives very little light. The problem becomes more difficult in a full-colour system because a grating responds differently to red, green and blue light.

In a 2026 preprint, Li and colleagues investigate a single silicon carbide (SiC) plate just 0.35 mm thick. Their approach combines a high-index substrate with gratings whose geometry changes continuously across the plate. The central question is how to distribute light evenly while keeping the patterned regions transparent to the wearer.

## Optical Principles and System Architecture

[Figure 1, page 4](https://arxiv.org/pdf/2609.07648#page=4) shows three optical functions. An asymmetric slanted grating coated with silver couples light from the projector into the plate. Total internal reflection guides the light through the substrate. An exit pupil expansion region spreads the beam across multiple positions, and an out-coupling region directs light toward the eye.

SiC has a visible refractive index of approximately 2.65. This gives the designers a relatively large range of internal propagation directions. The authors use a wavevector diagram to check whether all three colour bands can remain guided over the intended 30° diagonal field of view.

A simple geometric relation explains why thickness matters. For a ray travelling at an internal angle α measured from the surface normal, the distance between successive encounters with the same face of a parallel plate is

$$
p = 2t \tan\alpha,
$$

where *t* is the plate thickness. Halving *t* at a fixed angle doubles the number of encounters over a given lateral distance, apart from edge effects.

The authors vary both groove depth and duty cycle, the fraction of each grating period occupied by a ridge. This **dual-parameter apodization** lets them adjust local diffraction efficiency as guided power decreases. They also fill the relief structures with magnesium fluoride to reduce the visibility of the gratings under ambient illumination.

## Key Results

**Grating design.** In the expansion region, depth varies from 18 to 38 nm and duty cycle from 0.30 to 0.80. In the output region, the corresponding ranges are 32–56 nm and 0.40–0.80.

**Simulation.** Figure 1 shows calculated angular luminance distributions at 635, 528 and 463 nm. With a 70 nm magnesium fluoride layer, the reported see-through transmittances reach 88.9% in the expansion region and 92.3% in the output region. The authors average the highest and lowest values within each region. These figures describe ambient transmission and cannot be used as estimates of projector-to-eye efficiency.

**Physical measurements.** [Figure 2, page 5](https://arxiv.org/pdf/2609.07648#page=5) documents the fabricated lens. A caliper measurement gives a thickness of 0.35 mm, and an analytical balance gives a single-lens mass of 1.9808 g. Electron micrographs show changes in groove geometry at sampled locations.

## Advantages and Limitations

A single plate could reduce weight and simplify the optical stack. The fabrication process combines nanoimprint lithography with parallel gradient transfer, allowing eight lens positions on an eight-inch wafer. The remaining challenge is to establish how consistently the fabricated gradients deliver the simulated brightness and colour distribution across the eyebox. A few cross-sections cannot establish that uniformity.

## Relevance to Our AR Glasses Project

A first Zemax model could vary plate thickness and count grating encounters for several field angles. To predict colour and brightness, we would also need spatial maps of the grating parameters and diffraction efficiencies as functions of angle, wavelength and polarisation. A local electromagnetic calculation such as rigorous coupled-wave analysis could supply those efficiencies once the geometry is known. The published ranges alone leave many possible grating layouts.

## References

- X. Li et al. [A 0.35 mm Silicon Carbide Diffractive Waveguide with Dual Parameter Apodization for Full Color Augmented Reality](https://arxiv.org/abs/2609.07648). arXiv:2609.07648, preprint, 7 September 2026. [Full text PDF](https://arxiv.org/pdf/2609.07648).


## Related Literature Reviews

- [Two Projectors, One Pupil: How a Dual-Ellipsoidal AR Combiner Works](/myblog/posts/confocal-dual-ellipsoidal-retinal-projection/)
- [Can an AR Waveguide Resolve Every Angle the Projector Sends?](/myblog/posts/angular-resolution-limit-of-ar-waveguides/)
