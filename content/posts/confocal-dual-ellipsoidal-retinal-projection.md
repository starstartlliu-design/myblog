---
title: "Two Projectors, One Pupil: How a Dual-Ellipsoidal AR Combiner Works"
date: 2026-12-14
draft: false
math: true
toc: true
tags: [AR, Optics]
categories: ["M2 Transversal Project"]
slug: confocal-dual-ellipsoidal-retinal-projection
---

*AR Glasses · Preliminary Literature Review 01*

## Introduction and Research Motivation

Imagine looking straight ahead through a pair of AR glasses, then glancing sideways to read a label near the edge of the display. The optical system may be able to project the label at the correct angle, yet the label can disappear as the eye turns. This distinction between the angular extent of an image and the range of eye positions from which it remains visible is central to the design proposed by Lin and colleagues.

The authors address a practical constraint on wide-field retinal projection. A single projector must deliver all the image detail across the entire field while fitting into an eyeglass frame. Increasing the display area can require a larger projection lens. Lin and colleagues divide the task between two smaller projectors and use a single optical element to direct both channels into the same pupil.

## Optical Principles and System Architecture

[Figure 1, page 4](https://link.springer.com/content/pdf/10.1186/s43074-026-00282-y.pdf#page=4) is easiest to read by following one channel at a time. Light from a microdisplay passes through a projection lens group containing a doublet and an aspheric plano-convex lens. The group brings the beam to an intermediate focus, F₁. After crossing F₁, the rays diverge toward the reflective surface on the eye side of the combiner.

An ideal ellipsoid redirects rays from one focus toward the other. For any reflection point P on the surface, the distances satisfy the familiar geometric relation

$$
PF_1 + PF_2 = 2a,
$$

where *a* is the semi-major axis. The second channel has its own first focus and a mirror-symmetric ellipsoidal segment. Both segments share F₂ at the intended pupil position. The authors integrate the segments into a single component. Each channel uses one reflection from its corresponding segment.

If the light converges at one point, how does the eye see an extended image? The rays still arrive from different directions. In this Maxwellian-view arrangement, the eye maps those directions to different retinal locations. The focal property explains how light reaches the pupil. Image quality also depends on how accurately each display pixel maps to a viewing direction and how the two channels meet.

The authors calibrate that mapping with a grid. They fit an inverse transformation and resample the colour channels before projection. A straight line crossing the boundary between the two images is a useful way to think about the correction. Even if both projectors deliver light to F₂, a small angular mismatch can leave a visible step in the line.

Ambient light follows a separate path through both surfaces of the 2 mm combiner. Their similar curvatures reduce the net refractive power in the paraxial approximation. The authors also evaluate off-axis distortion because low optical power alone cannot guarantee an undistorted view of the surroundings.

## Key Results

**Design and optimisation.** The proposed configuration accommodates two 1080 × 1440 microdisplays with a 4 µm pixel pitch. Stitching gives a nominal 2160 × 1440 image. Supplementary Tables S4 and S5 report an optimised visual scope of 135.73° and ellipsoid semi-axes of 23.04 and 17.53 mm. The authors separately estimate about 100° under current manufacturing constraints. The larger value describes the geometric optimisation and should not be quoted as a measured field available throughout the eyebox.

**Optical simulation.** Figure 2 reports a modulation transfer function above 0.22 at 125 line pairs/mm for the virtual image path. This frequency corresponds to the Nyquist frequency of a 4 µm pixel grid. Converting it to angular resolution would require the local relationship between image distance on that grid and viewing angle.

**Experimental evidence.** The authors measured 46.3% optical efficiency, defined in Equation 2 as optical power at the eye pupil divided by power at the system entrance pupil, excluding source efficiency. In [Figure 3, page 7](https://link.springer.com/content/pdf/10.1186/s43074-026-00282-y.pdf#page=7), a camera at the pupil position captures the overlay while focusing on real objects at 0.4, 1 and 1.6 m. The virtual content remains legible across these settings. Those distances describe the real targets. The photographs alone cannot establish how a wearer’s accommodation and vergence respond.

## Advantages and Limitations

Dividing the field between projectors reduces the aperture burden on each lens group. It also introduces a registration problem and leaves both channels dependent on a single viewpoint. The supplementary analysis reports an intrinsic eyebox of approximately **3 × 3 mm**. With a 3 mm pupil, the baseline model predicts almost complete image loss as horizontal eye rotation approaches 8°.

The authors explore two separated viewpoints and gaze-dependent source control as possible extensions. Their predicted gains depend on changes to the baseline configuration. A second projector sharing F₂ does not, by itself, create a second viewing position.

## Relevance to Our AR Glasses Project

A useful first Zemax study would trace one channel using the lens prescription in Supplementary Table S1 and the rounded geometry in Table S5. We could then mirror the channel and move a finite pupil across the nominal eye position. At each position, we would record which parts of each image remain visible and whether the boundary stays aligned.

This would give us a concrete test for the first-person view. When the wearer glances toward a peripheral label, does the optical system still deliver it? Answering that question would help us evaluate the architecture before changing the frame geometry.

## References

- Z. Lin et al. [Scalable retinal projection augmented reality displays with confocal dual-ellipsoidal combiner](https://doi.org/10.1186/s43074-026-00282-y). *PhotoniX* 7, 65 (2026). [Full text PDF](https://link.springer.com/content/pdf/10.1186/s43074-026-00282-y.pdf).
- [Official Supplementary Material 1](https://static-content.springer.com/esm/art%3A10.1186%2Fs43074-026-00282-y/MediaObjects/43074_2026_282_MOESM1_ESM.docx). See Tables S1, S4 and S5, Section S11 and Figure S19.


## Related Literature Reviews

- [How a 0.35 mm Silicon Carbide Waveguide Distributes Light](/myblog/posts/silicon-carbide-diffractive-waveguide/)
- [Can an AR Waveguide Resolve Every Angle the Projector Sends?](/myblog/posts/angular-resolution-limit-of-ar-waveguides/)
