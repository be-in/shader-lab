So, this collection presents shaders for WebGL...
Use `index.bat` to launch a local server and open `index.html` with a switcher for all demos on your local machine.

# Sun "Awesome star"

A WebGL rework of my shader from Shadertoy: https://www.shadertoy.com/view/4lfSzS.
Controls in the demos: drag to orbit, scroll to zoom, and adjust `speed`, `rays`, `exp`, and `high detail` in the panel.

- `sun_original` – procedural 4D noise (`sin-hash`) baseline without pre-baked atlas textures, close to the original shader behavior.

Atlas-based versions pre-bake animation layers into a texture atlas instead of evaluating full procedural noise every frame, aiming to keep the visual look close to the original:

- `sun_atlas` – uses `SunAtlas.webp` (plus `SunRand.png` when `high detail` is enabled for fine surface/corona detail).
- `sun_atlas_rotate` – uses `SunAtlas.webp` (and `SunRand.png` in `high detail` mode) while smoothly blending between random atlas orientations over time to reduce noticeable repetition.

Half-sphere texturing splits the spherical mapping across hemispheres to cut the atlas footprint in half:

- `sun_atlas_half` – uses `SunAtlasHalf.webp` (plus `SunRand.png` in `high detail` mode) with hemisphere mirroring.
- `sun_atlas_rotate_half` – same half-sphere atlas approach combined with smooth orientation blending.

![alt text](https://raw.githubusercontent.com/be-in/shader-lab/refs/heads/main/sun/sun_atlas_example.jpg)
