---
title: "Can an AR Waveguide Resolve Every Angle the Projector Sends?"
date: 2026-12-14
draft: false
math: true
toc: true
tags: [AR, Optics]
categories: ["M2 Transversal Project"]
slug: angular-resolution-limit-of-ar-waveguides
---

*AR Glasses · Preliminary Literature Review 03*

## Introduction and Research Motivation

A ray diagram can show that two neighbouring pixels send light into a waveguide at slightly different angles. Can the plate carry both directions independently? For a sufficiently narrowband source, the answer depends on the optical phase accumulated as light travels between the two surfaces.

In a 2026 preprint, Guohua Wei investigates this question using guided mode theory. The analysis gives waveguide thickness a role in angular resolution and identifies conditions under which the effect may become negligible. That second point matters for AR glasses because laser and LED projectors can have very different spectral widths.

## Optical Principles and System Architecture

Wei starts with an ideal, lossless slab surrounded by identical lower-index media. [Figure 1, page 2](https://arxiv.org/pdf/2610.09527#page=2) connects the ray picture of total internal reflection to the wave picture. After a round trip across the slab, the field must reproduce its phase, including the phase shifts at both reflections. Only a discrete set of angles meets this condition at a given wavelength.

To relate those internal angles to the image, the paper uses the first-order grating equation (Equation 9).

$$
n_1 \sin\theta + \frac{\lambda_0}{\Lambda} = n_2 \sin\alpha.
$$

Here, θ is the external incident angle, α is the internal angle measured from the normal, and the two refractive indices refer to the surrounding medium and the slab, respectively. The ratio of vacuum wavelength to grating period determines the shift introduced by the grating.

For a slab supporting many transverse electric (TE) modes, Wei approximates the external angular separation between adjacent modes. At normal incidence from air, Equation 15 reduces to

$$
\delta\theta \approx \frac{\lambda_0}{2t\tan\alpha},
$$

where *t* is the slab thickness and the angular interval is in radians. A thinner slab gives coarser angular sampling. Within a given field, the rays closest to the critical angle are especially important because their mode spacing is largest.

## Key Results

All values below are **theoretical predictions**. At a wavelength of 520 nm, a thickness of 500 µm and an internal angle of 40°, the predicted spacing is about 2.13 arcminutes. For a target spacing of one arcminute, Table 1 gives a required thickness of 1,065 µm at 40° and 239 µm at 75°.

[Figure 2, page 4](https://arxiv.org/pdf/2610.09527#page=4) shows how strongly this estimate depends on angle. The examples hold external incidence fixed. Reaching different internal angles under that condition requires different coupling parameters. A designer cannot freely choose the internal angle for every pixel once the grating is fixed.

## Advantages and Limitations

The model offers a quick way to identify where a narrowband display might lose angular detail. Its practical significance depends on how sharply separated the modes remain. As wavelength changes, the allowed directions shift. A source covering enough wavelengths can therefore fill the gaps between them.

For the paper’s 500 µm example near 40°, the estimated spectral width needed for continuous coverage is about 0.077 nm. Wei argues that typical micro-LED spectra readily exceed this scale. Local thickness variations can also blur the mode structure, although a wedge may introduce other imaging errors. The model treats TE modes, and the author notes that the other polarisation introduces a second family of modes.

## Relevance to Our AR Glasses Project

We could use Zemax to map field angles to internal propagation angles, then evaluate the mode spacing separately. The first inputs to request for any candidate waveguide would be the source spectrum, grating period and substrate dispersion. Without them, assigning an angular resolution to a 0.35 mm plate from thickness alone would be misleading. A later comparison with measured image contrast would help us judge whether mode spacing limits the display in practice.

## References

- G. Wei. [Angular resolution limit of augmented reality waveguides from guided mode theory](https://arxiv.org/abs/2610.09527). arXiv:2610.09527, preprint, 7 October 2026. [Full text PDF, including Appendices A–C](https://arxiv.org/pdf/2610.09527).


## Related Literature Reviews

- [Two Projectors, One Pupil: How a Dual-Ellipsoidal AR Combiner Works](/myblog/posts/confocal-dual-ellipsoidal-retinal-projection/)
- [How a 0.35 mm Silicon Carbide Waveguide Distributes Light](/myblog/posts/silicon-carbide-diffractive-waveguide/)
