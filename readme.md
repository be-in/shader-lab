So, this collection presents shaders for WebGL...
Use a .bat file to quickly run the example on your local machine.

# Sun "Awesome star".
This is a rework of my shader, created using Shadertoy https://www.shadertoy.com/view/4lfSzS.
Both versions utilize a pre-made animation atlas instead of performing computationally expensive procedural noise calculations. I’ve aimed to keep the visual quality as close to the original as possible.

- sun_atlas – a classic shader that uses two textures: "SunRand" and "SunAtlas"

- sun_atlas_rotate – also uses two textures.
it rotates continuously, tricking the viewer’s eye and creating the illusion of an infinite, non-repeating animation.

Another approach allows for the use of half a sphere for texturing. This reduces the original texture by half without any noticeable repetition and losses.

- sun_atlas_half – a shader that uses textures: "SunRand" and "SunAtlasHalf"

- sun_atlas_rotate_half – similarly, but with rotates.

![alt text](https://raw.githubusercontent.com/be-in/shader-lab/refs/heads/main/sun/sun_atlas_example.jpg)
