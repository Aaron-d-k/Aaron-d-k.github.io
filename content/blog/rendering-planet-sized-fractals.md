+++
title = 'Rendering a planet-sized Mandelbulb fractal'
date = 2027-01-01T15:03:02+05:30
draft = false
tags = [ "All", "Fractals", "Technical"]
layout = 'blog-post'
subtitle = 'First published on <a href="https://pclub.in">pclub.in</a>'
+++


<style>
.markdown-body {
  background-color: #000000;
}
</style>

![jeep_in_desert_basin](/images/S1gPSV5el7e.webp)

A fractal is just any shape that has an infinite amount of detail. However much you zoom in, you keep seeing detail without the shape ever devolving into a smooth blob or a plane, which makes them pretty good for auto-generating structures in graphics like landscapes. Then, the natural thing to ask is, can we take a giant fractal, think of it as a huge planet, and set a game there?

In a sense, modern computer games already do this. You might have heard of the concept of computer-generated landscapes, and techniques like [fBm](https://thebookofshaders.com/13/). These too are technically fractals, but one very important distinguishing feature of these is the use of randomness. Perlin noise and the like basically work by generating huge arrays of random vectors, and the noise thus produced is summed and tuned to look like a proper mountainous landscape. Any sort of cave system or the like has to usually be separately drilled into it. But what if we want to have the whole landscape be a single fractal generated with a minimal amount of randomness? Such terrain would look quite different from the usual because its features would be a lot more alien. And it will naturally have deep caverns and cave systems that one could go exploring, as part of gameplay.

![canyon_walls](/images/BygPHE5glXx.webp)


So if we do go this route, we have to first choose a 3D fractal. One surprising thing was that suitable 3D fractals are not that easy to find! You might have heard of fractals like the Menger sponge, or other recursively created fractals. The main issue with these is that they tend to look boxy and repeat themselves, and don't have enough variety to be an interesting landscape to explore. There are also some reasons (Outlined in [Appendix A](#appendix-a-on-the-mandelbulb), a bit more mathematical but quite interesting!) why we cannot have a perfect 3D fractal. So, in the end I decided to go with the classic Mandelbulb fractal. (It's quite popular as a trippy shape in films; it's used in Big Hero 6 as the wormhole, for example)

![mandelbulb_overview](/images/BJg8HN9ee7x.webp) <div style="text-align: center; color: #BBBBBB; font-style: italic;">The mandelbulb in its full glory</div></br>


A bit of background is that the Mandelbulb is a contender for the 3D Mandelbrot, so understanding the latter will be helpful to understand this one. But the basic idea is to take a certain formula 
$$f(p) = pow(p)+c$$ 

and to classify a point  \(c\) as within or outside the set depending on whether repeatedly applying  \(f\) to the origin leads to the iterates escaping to infinity. Here,  \(pow\) stands for converting the point to spherical coordinates, multiplying the angles  \(\theta\) and  \(\phi\) by  \(n\), and setting  \(r'=r^n\)

So then the question arises: how would one ever render such a thing? Let alone in real time?

The usual way to render graphics on a computer is to use a mesh made of triangles that approximate the object. Now, if we try to store an Earth-sized fractal this way, the amount of storage needed would probably be in the zettabyte range (storing this in VRAM would be impractical, to say the least). 

This forces us to try another approach. The usual approach used for fractals is [raymarching](https://en.wikipedia.org/wiki/Ray_marching). Here, you try to ‘march’ a ray forward from your screen, taking the largest step you possibly can. This requires us to calculate its SDF (signed distance field), which is basically a function which returns the distance to the desired surface and whether it's inside or outside. We get a lot of flexibility using SDF’s, and you can do cool stuff like calculating shadows and [blending shapes](https://iquilezles.org/articles/smin/) too.
![raymarching_diagram](/images/B1UH49xg7e.webp)
<div style="text-align: center; color: #BBBBBB; font-style: italic;">A ray emitted from the player that has been marched 4 steps</div></br>

How exactly do we calculate the distance to our fractal? The formula for the Mandelbulb is a bit ad hoc and weird, but the idea is to not only keep track of our point on iteration, but also \(dr\). Then you can use this to approximate the distance. This is actually quite a bad approximation in many places, and relies on simply assuming the iteration behaves like the complex numbers (it doesn’t), but we shall ignore these issues for now. Some comments on the math behind it are in [Appendix A](#appendix-a-on-the-mandelbulb).

So to create our awesome planet, just take the Mandelbulb SDF, blend a sphere SDF so that there is a flat surface and voila! You get a nice planet!

So then are we done? Just use this SDF and zoom in to whatever small place the player will be and use raymarching? Well, as you probably guessed, no.
![float_precision_blocky_terrain](/images/HJfXO5el7e.webp)

## Wait, is it supposed to look like Minecraft?

If you look at the current state, it seems to look like a glitchy voxelated mess. But this doesn’t even make sense! We aren’t even using voxels? So what gives?

The answer is floating-point precision. Usually we can ignore the fact that numbers in the computer have a finite number of decimal places, but here it bites us pretty badly. On the surface, because of how big the planet is, single-precision floats (f32) just don't have enough precision to represent the coordinates. So it has to round. 
 
>**What is FP32?**
>![bits](https://upload.wikimedia.org/wikipedia/commons/d/d2/Float_example.svg)
> <div style="text-align: center; color: #666666; font-size: 0.8em">Bit representation of FP32, By <a href="https://en.wikipedia.org/wiki/User:Fresheneesz" title="en:User:Fresheneesz">Fresheneesz</a>, CC BY-SA 3.0</div>
> FP32 (or f32) is the binary representation of scientific notation (but in base 2), where the mantissa is the actual digits of data, and the exponent is the power of two. This is a gross oversimplification, though: there is a lot of weird stuff like the elided mantissa bit, NaNs, signed zeroes, sub-normals etc etc. Any person who tries to fully understand floating-point numbers eventually goes insane.

Doing some back-of-the-envelope maths, at the 4000 km surface, the distance between two adjacent float representations is around  \(2^{-23} \times 4000 \text{km} \approx 48 \text{cm}\). This is definitely not enough precision.

Can’t we simply use higher precision? Nope. To understand why, one important thing to note is that all of our performance-critical rendering code runs on the GPU. For this, we write small shader programs that run in parallel across every pixel in the image. One important detail is that the GPU is optimised to run computations in fp32 (Actually, now in the age of AI, a lot of it is actually optimised to run in fp16, and now other ‘barely even a real’ formats like fp8 🤢 and bf16 are what is used). This means fp32 is usually a bit slower than fp16, and almost **10-100x** faster than doubles (fp64). So using 64-bit floats in the shader is simply out of the question unless you have a P100 or something. So we are stuck.

## Perturbation theory

In order to actually solve this issue, there are two ideas we need. Both of them depend on a very crucial insight: The *smaller* your number is, the *smaller* fp32’s smallest increment near it is! So the smallest possible float is MUCH, much smaller than the distance between 1.0 and the float after 1.0.

![float_spacing_vs_magnitude-2](/images/H1vKMlWgXe.webp)
<div style="text-align: center; color: #BBBBBB; font-size: 0.8em">Density of numbers representable as floats, By Joeleoj123 - Own work, CC BY-SA 4.0</div>

The first thing we will need is an idea that has been adopted by most video games that are set in a big world. The idea is to consider the player as the origin of the coordinate system when rendering the world, rather than some fixed point. This means that, when the shader processes nearby points, all its computations will involve these relatively smaller numbers dependent on the distance from the point to our player, *without* ever having to transform anything to world coordinates where the numbers lose precision. This means nearby points will have high enough precision to look good, and for faraway points, the small errors due to fp32 precision won’t be visible anyway. This is quite easy to do and works very well, but unfortunately, it is not enough in our case. The formula we use to calculate the SDF explicitly needs the global coordinate, so our shader is forced to compute it and lose precision.

To solve this, we will have to use a certain well-known technique called *perturbation theory*. This is heavily used in creating 2D deep fractal zooms and allows one to zoom arbitrarily deep, like even a \(10^{1000}\) zoom. The big-picture idea is quite simple and elegant: instead of iterating every point, we first compute a single high-precision ‘reference orbit’ from some point in our view. Then, for every pixel, instead of computing the full orbit in high precision, we store the delta of each stage in f32. Because this delta is usually small, our absolute error is much lower.
  
To actually understand this, let us take an illustrative example. Assume the function we want to iterate is \(f(x)=x^2-1\).
$$ f(x+\delta x)=(x+\delta x)^2-1 = f(x) +2x\delta x + (\delta x)^2$$
Hence, 
$$ \delta f(x)=2x\delta x + (\delta x)^2$$

So, as long as we have the value of the iterates of \(x\), we are able to calculate further iterates of \(\delta x\) without ever having to worry about losing precision by storing \((x+\delta x)\).
You might worry that since we cannot store \(x\) exactly using f32, the entire calculation will face catastrophic errors. But, if you actually look carefully into the above formula, the absolute error in x does not actually grow, but instead shrinks due to the multiplication by \(\delta x\). 

A more detailed mathematical treatment is in [Appendix C](#appendix-c-on-error-analysis).

With this example, you would've got the basic idea of perturbation. In order to adapt this to the Mandelbulb, one big issue is that its SDF has heavy use of trigonometric functions. This means that this sort of expansion will not trivially work. The trick here is to remember these nice formulae you might've learnt in school

$$\sin(x + \delta x) = \sin x \cos \delta x + \cos x \sin \delta x = \sin x \left ( 1- 2\sin^2 \frac{\delta x}{2} \right )+ \cos x \sin \delta x$$

$$\implies \delta(\sin x) =\sin(x + \delta x)-\sin(x) = \cos x \sin \delta x - \sin x \cdot 2\sin^2 \frac{\delta x}{2}$$
A similar derivation using trig identities can also be done for \(\arctan(x+\delta x)\) and all the other trigonometric functions. 
  
Now, to derive the full perturbed Mandelbulb equations, we simply use these derived formulae to push the delta inward. This gives us a proper way to iterate deltas without losing precision and turning into a blocky mess, as long as we have the reference orbit values. We simply pass the reference orbit position and a few other intermediate values computed on the CPU using double precision and converted to f32 as a uniform buffer (a uniform buffer is a relatively small area of memory on the GPU that every thread will have fast access to) and pass the screen location into the compute shader, which computes the perturbed orbit.

There are still some important points to note. Many of these formulae tend to misbehave at the poles, or break down at locations with ill-conditioned behaviour. Because of this, it is necessary to switch from perturbation to proper iteration when the orbit gets close to degeneracy (like getting too close to the z-axis)

For rendering a 3D planet, the obvious choice of reference orbit start location is the player position. One issue that arises is that for points far away from the player, the SDF will still be inaccurate. But thankfully, since they are far away, those artefacts simply won't be visible to you.

> **Now we have a working raymarcher, surely?** (No.)
> There are still a few annoying things to iron out. One particularly memorable one was the rude fact that WGSL docs only force most trig functions on the GPU to have some absolute error. This means something like $\sin\left (10^{-10} \right )$ could be off by several orders of magnitude. The fix for this is to simply use a low order Taylor approximation rather than hardware $\sin$ if the arguments are small enough.

And voila! Now we DO have a lovely fractal landscape!
![perturbation_smooth_terrain](/images/r1wB4qel7l.webp)

## Adding Raster entities

Yay! We got a planet working. But it looks quite plain and boring. Once you get the intersection point with raymarching, a lot of opportunities to improve visual aesthetics show up. These include stuff like fog and soft shadows. 

One very important thing for any game is to actually have designed assets like buildings or vehicles. There are two ways to do it here. One is to incorporate them into the raymarch, doing something like ray tracing. This is not a bad idea, but it is complicated to create due to requiring complicated data structures like bounding volume hierarchies in order to attain decent performance. This seems like a lot of work.

The simpler way which I chose is to simply rasterise them the usual way and render them onto the scene as a separate graphics pipeline. This requires you to properly keep track of depth in order to ensure things are correctly occluded. So every frame, the program sends in every asset piece by piece, with one piece corresponding to a single material. It renders to two textures, one being the actual output texture, and the other being a depth texture. The latter is done by basically hooking our texture into a default render pipeline, so the hardware writes the depth values it calculates into our texture rather than discarding them after computing occlusions.

After some finagling to load textures from files, this works. But then, as of now, unlike the landscape, the objects don't seem to cast any shadows at all. This should make sense given that our shadow algorithm is simply marching towards the sun till you hit something or escape and noting how much clearance you had. Now, how do we incorporate asset shadows into this? 

The solution is to use the traditional method called *shadow mapping*. In this technique, one has to do two separate render passes. The first is a render pass from the perspective of the light source, to figure out what all is visible to it. The results of it are stored in a texture. The main render pass then samples this texture to figure out which areas are shadowed and which aren't. This can be adapted to our world by giving each asset its own shadow map, which the main lighting algorithm samples in addition to doing the shadow march to see if it is in shadow.

![raster_assets_with_shadows](/images/H1lvH4clxmx.webp)
<div style="text-align: center; color: #BBBBBB; font-style: italic;">Raster entities here cast a shadow onto the terrain</div></br>

## Other quality improvements

There are a whole lotta them, so I am just going to briefly mention the most interesting ones here.

First is adding a physical approximation for scattering, with separate Rayleigh and Mie terms. This is what makes the sky blue and the atmosphere actually look like a planet.

![atmosphere_scattering_from_orbit](/images/HyeLrEcxlQg.webp)
<div style="text-align: center; color: #BBBBBB; font-style: italic;">A pretty view from orbit</div></br>


Another nice (and IMO underrated) technique I used to add detail is parallax mapping. This allows us to make the surface of the planet seem rocky and rough without having to have an unholy number of iterations or triangles. The idea is to calculate a height map for every surface of the object (Here, we use some Perlin noise fBm to do this; okay, this is kinda cheating after the intro, but for reasons I'll go through in [Appendix A](#appendix-a-on-the-mandelbulb), having detail via a lot of iterations is hard). Then, for every ray, we use a tiny numeric solver to find the approximate point of intersection between the ray and the height-map-displaced surface. This improves the look a lot. This can also be used to set the normals. A few extra tricks have to be done to ensure this looks nice on a planetary scale and that the average brightness does not shift on enabling or disabling it at high distances.

Any good game needs assets and a theme. In celebration of Dune 3 coming soon, I decided to go for a desert planet vibe. For the assets, I mostly did kitbashing in Blender with the free assets from KitBash3D. This was actually my first time using Blender to create a big object, so it was definitely a great learning experience. The theme of the game was supposed to be an 'abandoned mining outpost on a faraway planet'-core. 

One thing I didn't mention here for the sake of brevity was the insane number of approximations and performance optimisations that are necessary in order to make it run smoothly. You can read about some of these in [Appendix B](#appendix-b-on-performance).

The plain sphere surface was very plain, so one needs some varied colouring. I decided to use a fractal-based colouring here, inspired by some complex analysis. I spent an inordinate amount of time perfecting this, so you can read about the math in [Nerd Snipe B](#nerd-snipe-b-on-surface-colouring).

So that's it! We have made a planet-sized fractal renderer!
![mining_outpost](/images/r1wSV5xl7g.webp)
<div style="text-align: center; color: #BBBBBB; font-style: italic;">A mining rig embedded into the fractal</div></br>

## Concluding Remarks

So, well, technically I lied; this game is not set on a fractal. It is instead set on an isosurface calculated after 10 iterations of the Mandelbulb power-10 formula. This does not have an infinite amount of detail, and properly showing the detail in real time is not easy due to the problems mentioned in [Appendix A](#appendix-a-on-the-mandelbulb).

The idea of games set on fractal surfaces isn't new; a popular one is CodeParade's Marble Marcher. That is more worthy of being called a game set on a fractal, because the detailing on the surface is all due to the fractal. They use a different fractal called the KIFS, which is actually much better behaved and easier to compute in most respects. But these are closer to Julia than Mandelbrot sets, so they tend to look much more repetitive at all scales. And turning it into a Mandelbrot-like fractal gets you very close to the Mandelbox. And bending it into a spherical shape without local distortion is hard.

If you want to try out a game using these rendering techniques for yourself, you can try installing it here!

<iframe frameborder="0" src="https://itch.io/embed/5634801?bg_color=ede6d3&amp;fg_color=222222&amp;link_color=fa5c5c&amp;border_color=c07a03" width="552" height="167"><a href="https://quasiconformist.itch.io/mandelearth">Mandelearth by quasiconformist</a></iframe>

</br></br></br></br>

## Appendix A: On the Mandelbulb

The prettiest fractal in 2D, and the sort of thing I would hope to get in a project, is arguably the Mandelbrot set. It has a lot of variety in its interesting structures, and it looks like a delicate lace. A lot of other fractals you get via iterating functions do not look nearly as good. As standard examples, the standard map looks too chaotic, and the Hénon attractor looks like boring taffy.

![mandelbrot_standard_map_henon_collage-2](/images/rJh-9eZgQx.webp)
<div style="text-align: center; color: #BBBBBB; font-style: italic;">Left to right: the Mandelbrot set, the standard map, the Hénon attractor</div></br>

So, why does the Mandelbrot set look so good? The answer lies in a very interesting property shared by all complex analytic functions: they are conformal. As a refresher, this means that all the angles are preserved under the transformation. The usual example is something like the Mercator projection, which preserves shapes but not relative sizes.

This may not be immediately intuitive, so another way to think about it is in terms of the 2D derivative. If you take some small neighbourhood of a point and transform it by some differentiable mapping, in general the nearby points behave like they have undergone some linear transformation. And we represent linear transformations by matrices, here called the [Jacobian matrix](https://en.wikipedia.org/wiki/Jacobian_matrix_and_determinant). In this view, a conformal map is one where the Jacobian at every point is simply the composition of a uniform stretching and rotation. Intuitively, the amount of stretching in any direction around a point in a conformal map is equal.

When this fails, what happens is the accumulation of this unequal stretch on repeated iterations, and whatever features are of interest get extremely stretched in one direction, giving a 'taffy'-like look. This should explain why both the previous fractals look terrible.

So, all we have to do to create the 3D Mandelbrot is to just find a conformal map in 3D! Unfortunately, here we hit an insurmountable roadblock -
> **Liouville's theorem**&emsp; All conformal maps in \(d\ge 3\) are Möbius transforms, i.e. simply combinations of sphere inversions, rotations, scalings, and reflections.

And the sad thing is that the composition of two Möbius transformations is also another boring Möbius transformation, and every Möbius transformation can be uniquely determined by 4 points, so it is impossible to create an interesting 3D fractal. To actually get something interesting, we will have to sacrifice this elegance and conformality in some way.

There are two famous attempts I am going to describe here. The first is the Mandelbox. Here, we sacrifice differentiability itself on a surface. The iteration mapping here is constructed by basically tearing and glueing together different Möbius transforms. This looks pretty good and has the features we wanted in 3d. Unfortunately, this comes with its own issues. It looks much less organic and more 'boxy' in nature, with the seams due to the tear easily visible, especially at a low number of iterations. And also it is a large box, and mapping it to an almost spherical shape so that we can use it as a planet without distortion is not easy.

The other attempt is the star of this appendix, the Mandelbulb. Here we look at what made the power operator in the complex numbers conformal. The angular stretch due to the angle multiplication exactly matches the radial stretch due to the power, leading to a conformal map. What if we try this in 3D? Why not simply convert to spherical coordinates and multiply both angles by the same factor as the power?

This actually works out pretty well near the x-y plane. But issues arise as you get closer to the z-axis, where stretching due to \(\phi\) begins to interact with stretching due to \(\theta\), leading to a very badly behaved z-axis. So the map is mostly conformal as long as you avoid the centre!

This is extremely theoretically ugly compared to the Mandelbrot set. There is no principled reason it should work, yet it somewhat does. The distance estimate here is derived similarly to that of the usual Mandelbrot set, but unlike the Mandelbrot set, where we have the help of elegant complex analysis theorems like the Koebe quarter theorem, here we just have to go on vibes. So really there is no reason the SDF function has to work at all, and practically it doesn't work either. There are a lot of areas in the set which still appear glitchy because of this. The SDF does not give a valid estimate, and the ray punches through walls.

![bad_distance_estimate_glitches](/images/BJeDrNqxgXg.webp)
<div style="text-align: center; color: #BBBBBB; font-style: italic;">Examples of artefacts caused by the distance estimator giving the wrong values</div></br>

Other issues include the breakdown of behaviour at the pole. This is reminiscent of what people in robotics call 'gimbal locking'. Near the poles, a small change in the vector can create a large change in \(\theta\). This is visible on the fractal as sharp points with glitchy artefacts, as here the conformality breaks down very badly too. This also creates large taffy-like structures where the stretching due to the failure of conformality has accumulated over several iterations.

Another issue is strange attractors. These are a different type of fractal, and are formed by a certain mixture of stretching and squeezing that leads to points wandering around a fractal region. These can only appear when conformality breaks down. The issue with these is that it is very, very hard to distinguish a slowly draining chaotic region from a truly chaotic region. This leads to large chunks of the fractal needing thousands of iterations to properly resolve, and the boundary between inside and outside becoming much blurrier and affected by things like accumulating errors. The Mandelbulb has a lot of chaotic regions, and these are usually in the deep crevices of the fractal. These are especially troublesome when we zoom deep into the fractal as in our game. I've put some of the more interesting results in [Nerd Snipe A](#nerd-snipe-a-on-mandelbulb-behaviour)

## Appendix B: On performance

The most important thing for a real-time game is to make it playable in real time. My main aim is to achieve a smooth 30+ fps on an RTX 5050. This is also going to be a non-exhaustive skim over some interesting techniques I used, as the details would be too long and most of these are pretty standard.

One huge performance roadblock in raymarching is grazing rays. These rays move almost parallel to a close surface, so they take an inordinate amount of time to either hit something or escape to space. The solution I used is to use a special-case accelerated jump or analytic intersection when the ray is over the huge flat plains. This means that we can look over 900 km basins without having to crawl over each.

Another useful optimisation is to just use standard f32 iterations once your ray has moved far enough that it doesn't matter.

The shadow march, if done accurately, would double the cost per thread. To reduce its impact, we simply use overstepping, where the jump is 2x the SDF value. This will often phase through rock, but as the shadows are soft anyway, visually the impact is pretty minimal.

Even so, often the renderer gets too slow for real time. To be able to still remain playable, I instead dynamically set the current render resolution, which is then interpolated using splines to render to screen.

To improve the resolution and smooth out artefacts even further, we use temporal anti-aliasing. This works by using a jittered ray for faraway terrain and then blending it with past samples to get a smoother look.

## Appendix C: On error analysis
There is a curious theorem called the [shadowing lemma](https://en.wikipedia.org/wiki/Shadowing_lemma). To understand what it says, note that the orbit of some point, if iterated with some error, will obviously not be exact. Floating-point numbers introduce around \(\approx 2^{-24}\) error per step, and if each step stretches by 4x, the errors will completely overtake the real signal in 12 iterations. This is clearly pretty bad for drawing any image of a fractal if it requires any nontrivial number of iterations. (For example, the earlier mandelbrot image used floats and thousands of iterations!)

But, in many cases, it can be proven that even though you have errors introduced every iteration, there always exists some nearby point that 'shadows' the fake computed orbit, i.e. some real orbit is always close to the fake orbit!

![shadowing-lemma](/images/ryd0hP-ZXl.webp)

Hence, even if the computed orbit is not really correct, it actually is correct for some nearby point. Hence the picture we plot will be a 'faithful' image even if not a correct image. This technically only holds for certain classes of maps, including conformal expanding maps and hyperbolic maps, but we shall ignore this for now. For this reason, we can mostly ignore accumulating errors per iteration and focus on added error per iteration in the analysis, so the only parameter of interest is an upper bound on \(\left |f_{\text{computed}}-f\right |\) . This directly sets the 'shadow distance' at which the shadow orbit sits, and this is what sets the maximum resolution. Because if the pixel width drops below the shadow radius, then any results you get will be nonsensical.


Formally, let's look at the most general form of a function to iterate. For getting an intuition, the error introduced due to floating-point approximation can be modelled as a relative error introduced to the output of a fraction \(\epsilon=2^{-\text{mantissa}}\) .

We will assume there is a bounded region of interest \(D\) we will be iterating in. Then assume that for all \(x\in D\), \(|f'(x)|,|f(x)| \lt M\) .

For a computation of \(f(x)\), assuming an exact value is calculated and then rounded, the error can be bounded as:

$$\left |f_{\text{computed}}(x)-f(x)\right | \le \epsilon \left |f(x)\right | < \epsilon M$$

Assume the function \(f(x)\) is such that it can be computed as perturbed around a point \(x_0\) (so \(f_{x_0}(\delta x)=f(x_0+\delta x)-f(x_0)\)), i.e. we can compute with error bounded as:

$$\left |f_{x_0,\text{computed}}(\delta x)-f_{x_0}(\delta x)\right |\le \epsilon \left |f_{x_0}(\delta x)\right | \approx \epsilon \left |f'(x_0)\right |\left |\delta x\right | < \epsilon M\left |\delta x\right |$$

We see that in the latter case the error bounds are better and hence the shadow distance is much smaller. For example, in the Mandelbulb, very roughly it turns out to be \(10^7\) times smaller at nearby distances.

This mathematical treatment is admittedly quite hand-wavy (why are we using the same bound for \(f\) and \(f'\)? And what if it's in a higher dimension?), but getting proper quantitative bounds is quite hard and possibly impossible unless you add in a lot of mathematical assumptions that are false for a messy function like the Mandelbulb iteration. A rigorous analysis would have to keep track of 4 orbits at once: The computed reference orbit, the shadow reference orbit, the computed perturbed orbit and the shadow perturbed orbit, which is a lot of work. 


## Nerd Snipe A: On Mandelbulb behaviour

From a purely mathematical POV, the properties I mentioned that made the Mandelbulb unelegant also mean that the type of behaviours we can find for orbits is much richer too. In 2D conformal maps (assuming certain standard conjectures), at any point in the interior of the Mandelbrot set, almost every trajectory either escapes to infinity or gets attracted to a periodic cycle.

This fails in the Mandelbulb, allowing stuff like the strange attractor I mentioned before, and even other fun stuff. Here are some interesting categories of points within the set:
#### Strange Attractors
These are fractal structures where any point within is both stretched and squeezed in different directions at the same time. They have interesting dusty fractal structures.
![strange_attractor](/images/HkwH45el7l.webp)

#### Attracting Invariant Loops
These are attracting loops on which dynamics behave like an irrational rotation on a circle.
These also have a cool variant where the loop can fold in on itself to create a knot!
![trefoil_knot_orbit](/images/ry-5P5xeQx.webp)

#### Attracting Invariant doughnuts
These are tori which attract all points. On the torus, I am not completely sure, but my guess is that the dynamics have to be like a translation with an irrational slope and displacements on a 2D torus space.
![attracting_torus](/images/H1DrEqgxml.webp)


An idea I had was to use these as ores you had to prospect and find on the Mandelbulb planet. Especially since the more interesting behaviours tend to be rarer.  This unfortunately faces issues as the most valuable ore is kilometres deep within the crust.
## Nerd Snipe B: On surface colouring

To colour the surface, I mapped the sphere onto a Riemann sphere (i.e. \(\mathbb{C} \cup \{\infty\}\)). Now we can use the power of complex dynamics to get interesting behaviour. 
A quick rundown: complex dynamics says that every map divides the Riemann sphere into two parts: The Julia set (where everything is chaotic) and the Fatou set (where everything is well behaved).

Using a normal polynomial map gives you a nice Julia set outline, but there are huge flat plains corresponding to the Fatou set of the map. This is because, by definition, the Julia set is the set of points where the dynamics are chaotic.
So, how do we fix this? The answer is to use certain maps which have the entire complex plane as their Julia set! These maps are quite interesting and mathematically poorly understood outside of certain well-known cases. They are known to have a positive measure in parameter space. (In layman's terms: if you randomly pick a function, there is a chance it is of this type) 
The example I use in the game is the map $$f(z)=\frac{z^4-i}{z^4+i}$$
To actually get a surface colouring out of this, we get a certain scale of noise after each iteration, and we sum some function of them up to get a Weierstrass-like function over the sphere. This specific map creates pretty fractal spirals and all if you notice closely.
![planet_surface_colouring](/images/BkxLBVqxl7x.webp)
<div style="text-align: center; color: #BBBBBB; font-style: italic;">A planet whose surface has been coloured this way</div></br>


## AI usage disclosure
All the words in this blog post have been written by me, without any LLM usage. They have been used for proofreading and fact-checking. 


The coding part was heavily AI-assisted, mainly Claude Code. Parts of the codebase actually vary a lot in terms of AI usage, as a lot of this was partly experimentation to try and find a good workflow to use agentic coding to increase my productivity. I can say that a lot of this project would have been impractical without AI assistance due to its huge scope, number of features, and finicky math derivations that have been necessary while iterating the features. None of the assets or artwork used in the game was made by generative AI. 