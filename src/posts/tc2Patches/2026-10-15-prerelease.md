---
date: 2026-10-15
---

## Experimental Visual Changes

* Fixed shadow falloff energy conservation issues
* Fixed some shaders not properly using rough diffuse model
* Fixed some shaders that did not opt into rough diffuse having incorrect diffuse lighting
* Fixed Fresnel self-illum intensity not working (used for UberCharge materials)
* Fixed colored self illum masks not working
* Fixed HDR luminosity scale not working properly for emissive lights
* Fixed HDR tonemapper brightness and contrast pipeline being incorrect
* Improved HDR highlights rendering
* Fixed FXAA not anti-aliasing various edges properly at certain higher contrast parts of the scene
* Fixed FXAA causing unnecessary blurring in some cases
* Improved FXAA on thin alpha materials (like wire fences)
* Fixed visible dither noise in certain lighting conditions
* Fixed dither noise pattern being incorrect
* Fixed lightmaps not being blended correctly
* Fixed sprites not being rendered with correct brightness
* Fixed specular lighting having skewed color towards yellow / white
* Adjusted bloom parameters for broader lighting effects
* Fixed bloom showing intensely bright specs of light in some cases
* Fixed fog blending with HDR lighting
* Adjusted outline glow parameters
* Fixed crit boost glow parameters
