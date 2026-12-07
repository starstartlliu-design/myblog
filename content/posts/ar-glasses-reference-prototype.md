---
title: "AR Glasses — Reference Prototype Development and Validation"
date: 2026-12-07
draft: false
tags: [AR, Optics, Blender, Gaussian Splatting]
slug: "ar-glasses-reference-prototype"
categories: ["M2 Transversal Project"]
toc: true
description: "A locally validated reference prototype for virtual try-on, and the next steps toward near-eye optical design."
---

## Project Overview

My master’s project explores near-eye display optics and how an optical design can inform a virtual glasses prototype. I am responsible for optical system design, mechanical geometry, optomechanical integration, and first-person optical simulation. My partner is responsible for avatar reconstruction with 3D Gaussian Splatting, third-person try-on, and interactive visualization.

I prepared **V0.1**, a replaceable Reference Prototype, so that try-on work can proceed in parallel with optical research. **V1.0**, the Optically Driven Prototype, will use the optical design to determine which mechanical regions need updating.

## Reference Design and Engineering Decisions

I selected Giraut's existing eyewear assembly because its front frame, bridge and open temple pose provide a coherent mechanical starting point. Preserving that geometry reduces redesign while the optical architecture is still open. I considered alternative exteriors, then chose to keep the reference silhouette and defer local reconstruction until it serves an optical requirement. The adapted eyewear geometry is credited to Giraut under the upstream MIT notice. [Giraut's 3D-printed eyeglasses](https://github.com/Giraut/3D-printed_eyeglasses)

![Giraut's original geometry and the adapted reference prototype](/myblog/images/ar-glasses-reference-prototype/01-original-and-reused.png)

*Figure 1. Actual result. The source eyewear geometry and the adapted prototype shown from the same camera.*

## Geometry Processing and Component Reconstruction

The original front frame and integrated bridge retain 13,236 polygons. Mesh simplification reduced each temple from 614,290 to 15,356 polygons, approximately 97.50%. The complete editable model contains 44,272 source polygons. The largest sampled source-to-simplified temple deviation was 0.01174 mm. That sample is not a full-surface error bound, and polygon count alone cannot predict rendering speed. The saved CAD boundary representation (B-rep) retains trimmed surfaces and topology for geometric reference. The mesh preserves the observed open pose for rendering and exchange.

Each lens opening was sampled in 160 radial directions at each of five depths. I used the smallest valid radius in each direction, inset the reconstructed contour by 0.15 mm, and extruded it to make a separate 1.30 mm display lens. The lenses have no optical prescription.

![Exploded front frame, arms, and lens placeholders](/myblog/images/ar-glasses-reference-prototype/02-components.png)

*Figure 2. Actual result. Exploded view of five independent meshes, including the two reconstructed lens placeholders.*

## Registration and Replaceable Asset Interface

The bridge datum defines `Glasses_Root`. Project axes are X wearer right, Y forward, and Z up. Nine fitting landmarks accompany the five meshes. Engineering coordinates are in millimeters, while exchange geometry uses meters. GLB maps (X, Y, Z) to (X, Z, −Y). OBJ preserves the project axes and uses a separate landmark file.

The proposed integration uses a fixed glasses-to-head transform combined with the tracked head pose at each frame. Keeping glasses separate from the reconstructed head supports replacement without rebuilding the avatar. Changes to scale, contact points, or the occlusion silhouette can still require local refitting.

![Bridge, hinge, ear, eye, and lens-center landmarks](/myblog/images/ar-glasses-reference-prototype/03-registration.png)

*Figure 3. Actual result. Fitting landmarks on the reference assembly. Eye points are provisional.*

## Technical Validation

| Check | Local result |
| --- | --- |
| Geometry consistency | Frozen geometry and pose matched the reference. Frame width was 116.448 mm. |
| Mesh validity | Five closed meshes had consistent winding and no nonmanifold edges under the test. |
| Independent lenses | Each opening was about 40.906 × 38.970 mm. Neither 1.30 mm placeholder showed detected surface intersections with the frame. |
| Opening centers and eyes | Opening center spacing was 65.333 mm. The independent 64 mm reference IPD remains provisional. |
| GLB and OBJ exchange | Both reopened locally. The maximum measured point difference was 0.000846 mm. |
| A/B replacement and NoLens | Shared parts and references showed 0 mm GLB drift at measurement precision under the same rigid transform. |

![Local A/B replacement test with an added test block](/myblog/images/ar-glasses-reference-prototype/04-replacement.png)

*Figure 4. Actual result. Model B adds a temporary interface-test block. The release excludes this block.*

## Final V0.1 Prototype

The approved finish pairs a Gunmetal Gray frame with Clear Neutral placeholder lenses. The 16-file, 5,088,535-byte handoff archive contains GLB, OBJ + MTL, editable BLEND, a NoLens GLB, interface JSON, English import instructions, and source and license information. Local validation and packaging are complete. Partner import, transparency, and fit are pending. The archive is named `AR_Glasses_V001_Delivery.zip`.

![Finished reference prototype in gunmetal gray](/myblog/images/ar-glasses-reference-prototype/05-final-prototype.png)

*Figure 5. Actual result. Final V0.1 render with the approved frame and lens materials. Appearance does not quantify optical transmission.*

## Next Steps and Research Plan

During **December 7–13, 2026**, I will review near-eye displays, combiners, field of view, eye relief, exit pupil, eyebox, and clear aperture. The literature topics are confocal dual-ellipsoidal combiners, diffractive waveguides, and angular-resolution limits in AR waveguides. I will compare optical principles, ray paths, performance potential, OpticStudio feasibility, mechanical complexity, and available time and resources before selecting an architecture.

I will define initial evaluation criteria for those geometric quantities, image quality, and optical efficiency. I will verify the OpticStudio license and usable modeling modes. If the prerequisites are met, I will attempt a first ray trace. My partner can separately check GLB import, scale, registration, and lens transparency.

![Research roadmap from optical foundations to final integration](/myblog/images/ar-glasses-reference-prototype/06-research-roadmap.png)

*Figure 6. Planned work. Optical modeling and optimization precede V1.0 integration, first-person simulation, and final integration.*
