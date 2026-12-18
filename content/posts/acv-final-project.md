---
title: "ACV Final Project — Photogrammetric 3D Reconstruction"
date: 2026-12-19T00:43:28+01:00
publishDate: 2026-12-19T00:43:28+01:00
lastmod: 2026-12-19T00:47:32+01:00
draft: false
tags: [ACV, Photogrammetry, Metashape]
slug: "acv-final-project"
categories: ["Advanced Computer Vision"]
toc: true
description: "Reconstructing a spotted plastic figurine from handheld photographs and testing whether its two sides could be joined reliably."
---

**Project date** — 2026-12-18

**Course submission date** — 2026-12-18

Could the spots on a small plastic figurine provide enough landmarks to reconstruct it from handheld photographs? For my Advanced Computer Vision final project, I recovered two textured views of the toy and tested how well they agreed where the surfaces overlapped.

**[Download the complete project — Lu_LIU.zip (51.07 MB)](https://github.com/starstartlliu-design/myblog/releases/download/acv-final-2026/Lu_LIU.zip)**

The archive includes the five-page report, masked input photographs, both textured OBJ models and additional views. Extract it before opening each OBJ so the viewer can find its material and texture.

## From photographs to surfaces

![Left and right profiles of the yellow spotted figurine](/myblog/images/acv-final/Profile.png)

*The left flank (A) and right flank (B), shown in separate local coordinate systems.*

Of 93 photographs, 79 showed the figurine standing. I masked the background to keep the wood grain and fabric patterns from dominating the matches. I used OpenCV and SIFT to check which views shared features, then ran camera alignment and multi-view stereo in Agisoft Metashape.

The two groups retained 65 cameras in total. Relaxing the depth-map overlap threshold for four more views improved the back and tail on the left. On the right, extra views introduced fragments between the legs, so I kept the original reconstruction there.

## What the two models reveal

![Elevated views showing the back, ears and incomplete limb surfaces](/myblog/images/acv-final/Elevated.png)

*Elevated views show the spotted back and gaps near the head and limbs.*

Together the two meshes contain **94,838 triangles**, each model with a 4096 × 4096 texture. The spots helped recover the torso, but the seven candidate landmarks shared across the two sides clustered near the shoulder. Leaving out one landmark at a time changed the alignment substantially at the far end of the body. I kept the meshes separate because the apparent fit at the shoulder gave little confidence in the tail position.

A separate photograph of euro coins gave a local scale of 0.08237 mm per pixel on the coin plane. The figurine sat above that plane, so the estimate could not establish reliable physical dimensions for either mesh. Both OBJ files use arbitrary local units.
