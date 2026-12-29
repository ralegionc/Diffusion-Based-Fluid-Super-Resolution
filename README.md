# Sharpening a blurry picture of flowing water

Water seeping through soil or rock pushes harder in some places than in others. Engineers calculate that pressure with simulations. A detailed one takes a lot of computing time, and a rough one is quick.

So can an AI turn the rough result into the detailed one? I trained a model that goes from a **32×32** grid to **128×128**. In a small test on four pictures, its error was **48% lower** than with the usual way of enlarging images.

![Rough input, usual enlargement, my model and the true answer](assets/sr_results.png)

## Why is that hard?

If you enlarge a small photo, your computer fills in the new pixels by blending the ones next to them. It looks smooth but blurry, because nothing new is added. The standard method for this is called **bicubic interpolation**.

My model has seen thousands of examples of what real pressure looks like. So it can fill in details that *make sense*.

## How it works

It's a **diffusion model**, the same family that creates images from text.

**Training:** take a real, detailed picture and add noise, like the snow on an old TV. Let the network guess the clean picture. Repeat with different amounts of noise.

**Using it:** start with pure noise. Remove a little, look again, remove a little more, 40 times. At each step the network also sees the rough 32×32 version, so it knows which picture it should arrive at.

**The network inside** is a Fourier Neural Operator. It describes the picture as a sum of waves, long ones and short ones. Pressure in one corner affects the opposite corner, and with waves the network can see such long-distance connections at once.

The training data is unlimited, because a physics program from NVIDIA calculates new examples as it goes. I used NVIDIA's PhysicsNeMo library and built the network as a custom part of it.

## Results

| Method | Error (lower is better) |
|---|---|
| Usual enlargement | 2.15% |
| My model | **1.11%** |
| Average of 8 tries (one example only) | 0.83% |

Because the model starts from random noise, every try comes out a bit different. That's useful. Where all eight tries agree, you can trust the picture more. Where they differ, you should be careful.

## Try it yourself

You need a graphics card from NVIDIA. The free version of Google Colab works:

1. Open the file `physicsnemo_diffusion_sr_v2_(1).ipynb` from this project in [Google Colab](https://colab.research.google.com).
2. Choose a GPU under "Runtime".
3. Run the cells from top to bottom.

You can get the project like this:

```bash
git clone https://github.com/ralegionc/Diffusion-Based-Fluid-Super-Resolution
```

## What it can't tell you

- **The test is very small:** four pictures, and only one for the average of eight tries. It shows that the idea works, not exactly how well.
- **The training was short,** with 3,000 steps.
- **I only compared it with simple enlargement,** not with other AI methods.
- **Eight tries that agree can still all be wrong.** I haven't checked how reliable that signal is.

## Want the details?

The [technical write-up](docs/TECHNICAL.md) has the code of the network, the settings and the training curve.
