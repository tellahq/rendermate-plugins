CG composited into phone footage gives itself away when it is cleaner than the plate. The phone left three marks on every frame: halos from its sharpening, the blocks of its H.264 encoder (softened by the encoder's deblocking filter), and the sensor noise its denoiser left behind. Give the CG layer the same marks in that order: sharpening, compression, deblocking, then grain. Grade and soften the CG to the plate first, with `curves`, `colorMatrix` and a `blur` of under a pixel.

Grain is the built-in `fx.addGrain` shader. Sharpening, compression and deblocking are the three shaders below. Each reads the plate as a second input, `plate`, so its halos and blocks also reach the plate pixels next to the CG, as the phone's do. They expect the plate and the CG as full-canvas layers at the plate's resolution, untransformed, with the plate drawn first, so the blocks fall on the plate's own 8-pixel grid. Blocks the CG doesn't touch draw nothing, so the rest of the plate stays exactly as it was. Check frames with `get_frame`: `inspect_rmate_file` cannot see what a shader draws.

For stationary paper grain, animated backgrounds or texture wraps, see [Shader recipes](https://rendermate.com/docs/files/shader-recipes).

## Measure the plate, then the composite

Measure a flat area near the CG, such as a wall or the sky, in the plate and in a `get_frame` PNG of the composite, the same way. `noise` is the standard deviation of each channel's fine detail, 0 to 1. `blockiness` compares the steps across 8-pixel block edges with the steps elsewhere: 1.0 means no blocks, and phone plates measure about 1.02 to 1.10. Pass the file, a time in seconds (0 for a PNG) and the area's `x y width height` in canvas pixels:

```python
# python3 measure.py plate.mp4 2.0 420 840 200 160   (needs ffmpeg, numpy and opencv-python)
import subprocess, sys, numpy as np, cv2
path, t, x, y, w, h = sys.argv[1], sys.argv[2], *map(int, sys.argv[3:7])
png = subprocess.run(["ffmpeg", "-v", "error", "-ss", t, "-i", path, "-frames:v", "1",
                      "-f", "image2pipe", "-vcodec", "png", "-"], capture_output=True).stdout
img = cv2.imdecode(np.frombuffer(png, np.uint8), cv2.IMREAD_COLOR)[y:y + h, x:x + w, ::-1] / 255
noise = (img - cv2.GaussianBlur(img, (0, 0), 1.5)).std(axis=(0, 1))
g = img.mean(axis=2)
d = np.abs(np.diff(g, axis=1))
edge = (np.arange(d.shape[1]) + x) % 8 == 7
print("noise", noise.round(4), "blockiness", round(d[:, edge].mean() / d[:, ~edge].mean(), 3))
```

Then set grain `intensity` to 3.75 × the plate's `noise`, and change `qp` until the CG's blockiness is close to the plate's. Measure grain on a flat part of the CG: a textured surface reads as noise too.

## The whole match

Replace the two imports with your plate and your CG pass, a video with alpha such as a `.webm` exported from Blender, and set the canvas to the plate's size, frame rate and length. The values here matched a 1080 × 1920 iPhone plate of a building against the sky.

```tsx
import plate from "shots/plate.mp4";
import cg from "shots/cg.webm";

export const assets = {shaders: [{id: "addGrain", source: {type: "builtin", name: "fx.addGrain", version: 1}}]};

const unsharp = Doc.sksl`uniform shader image;
uniform shader plate;
uniform float amount;
uniform float radius;
uniform float threshold;
uniform float halo;
half4 main(float2 p) {
  float s2 = 2.0 * max(radius, 0.3) * max(radius, 0.3);
  float3 blur = float3(0.0);
  float3 lo = float3(1.0);
  float3 hi = float3(0.0);
  float3 mid = float3(0.0);
  float total = 0.0;
  float cover = 0.0;
  for (int j = 0; j < 7; j++) {
    for (int i = 0; i < 7; i++) {
      float2 d = float2(float(i - 3), float(j - 3));
      half4 c = image.eval(p + d);
      float3 rgb = float3(c.rgb) + float3(plate.eval(p + d).rgb) * (1.0 - float(c.a));
      float w = exp(-dot(d, d) / s2);
      blur += w * rgb;
      cover += w * float(c.a);
      total += w;
      if (abs(d.x) < 1.5 && abs(d.y) < 1.5) {
        lo = min(lo, rgb);
        hi = max(hi, rgb);
      }
      if (i == 3 && j == 3) {
        mid = rgb;
      }
    }
  }
  float3 detail = mid - blur / total;
  detail *= step(threshold, abs(detail));
  float3 sharp = clamp(mid + amount * detail, lo - halo, hi + halo);
  float m = clamp(50.0 * (cover / total - 0.01), 0.0, 1.0);
  return half4(half3(clamp(sharp, 0.0, 1.0) * m), half(m));
}`;

const compress = Doc.sksl`uniform shader image;
uniform shader plate;
uniform float qp;
uniform float chroma;
half4 main(float2 p) {
  float3x3 toYcc = float3x3(0.2126, -0.1146, 0.5, 0.7152, -0.3854, -0.4542, 0.0722, 0.5, -0.0458);
  float3x3 toRgb = float3x3(1.0, 1.0, 1.0, 0.0, -0.1873, 1.8556, 1.5748, -0.4681, 0.0);
  float2 o = floor(p / 8.0) * 8.0;
  float3 f[64];
  float cover = 0.0;
  for (int j = 0; j < 8; j++) {
    for (int i = 0; i < 8; i++) {
      float2 s = o + float2(float(i), float(j)) + 0.5;
      half4 c = image.eval(s);
      float3 rgb = float3(c.rgb) + float3(plate.eval(s).rgb) * (1.0 - float(c.a));
      cover = max(cover, float(c.a));
      f[j * 8 + i] = toYcc * rgb * 255.0;
    }
  }
  if (cover < 0.02) {
    return half4(0.0);
  }
  float b[64];
  for (int u = 0; u < 8; u++) {
    for (int i = 0; i < 8; i++) {
      b[u * 8 + i] = (u == 0 ? 0.35355339 : 0.5) * cos(float((2 * i + 1) * u) * 0.19634954);
    }
  }
  float3 r[64];
  for (int j = 0; j < 8; j++) {
    for (int u = 0; u < 8; u++) {
      float3 sum = float3(0.0);
      for (int i = 0; i < 8; i++) {
        sum += f[j * 8 + i] * b[u * 8 + i];
      }
      r[j * 8 + u] = sum;
    }
  }
  float q = 0.625 * exp2(qp / 6.0);
  float2 at = p - o - 0.5;
  float3 acc = float3(0.0);
  for (int v = 0; v < 8; v++) {
    float by = (v == 0 ? 0.35355339 : 0.5) * cos((2.0 * at.y + 1.0) * float(v) * 0.19634954);
    for (int u = 0; u < 8; u++) {
      float3 c = float3(0.0);
      for (int j = 0; j < 8; j++) {
        c += r[j * 8 + u] * b[v * 8 + j];
      }
      float3 size = q * (1.0 + 0.1 * float(u + v)) * float3(1.0, chroma, chroma);
      c = sign(c) * floor(abs(c) / size + 0.4) * size;
      float bx = (u == 0 ? 0.35355339 : 0.5) * cos((2.0 * at.x + 1.0) * float(u) * 0.19634954);
      acc += c * bx * by;
    }
  }
  return half4(half3(clamp(toRgb * acc / 255.0, 0.0, 1.0)), 1.0);
}`;

const deblock = Doc.sksl`uniform shader image;
uniform shader plate;
uniform float qp;
uniform float vertical;
float3 at(float2 s) {
  half4 c = image.eval(s);
  return (float3(c.rgb) + float3(plate.eval(s).rgb) * (1.0 - float(c.a))) * 255.0;
}
half4 main(float2 p) {
  half4 self = image.eval(p);
  float2 d = vertical > 0.5 ? float2(0.0, 1.0) : float2(1.0, 0.0);
  float k = mod(dot(floor(p), d), 8.0);
  if (k > 0.5 && k < 6.5) {
    return self;
  }
  float2 q0p = k < 0.5 ? p : p + d;
  float2 p0p = q0p - d;
  if (float(image.eval(p0p).a) + float(image.eval(q0p).a) < 0.002) {
    return self;
  }
  float3 p0 = at(p0p);
  float3 p1 = at(p0p - d);
  float3 q0 = at(q0p);
  float3 q1 = at(q0p + d);
  float alpha = 0.8 * (exp2(qp / 6.0) - 1.0);
  float beta = max(0.5 * qp - 7.0, 0.0);
  float tc = 0.04 * exp2(qp / 6.0) + 1.0;
  float3 on = step(abs(p0 - q0), float3(alpha)) * step(abs(p1 - p0), float3(beta)) * step(abs(q1 - q0), float3(beta));
  float3 delta = clamp(floor(((q0 - p0) * 4.0 + (p1 - q1) + 4.0) / 8.0), -tc, tc) * on;
  float3 v = (k < 0.5 ? q0 - delta : p0 + delta) / 255.0;
  return half4(half3(clamp(v, 0.0, 1.0)), 1.0);
}`;

const frame = {x: 0, y: 0, width: 1080, height: 1920};
export default (
  <timeline canvas={{width: 1080, height: 1920, frameRate: 30, duration: 5, colorSpace: "srgb", alphaMode: "premultiplied"}}>
    <media id="plate" assetId="plate" common={{start: 0, duration: 5}} destination={frame} fit="fill" sampling={{filter: "linear", mipmap: "none"}} />
    <media id="cg" assetId="cg" destination={frame} fit="fill" sampling={{filter: "linear", mipmap: "none"}} common={{start: 0, duration: 5, effects: [
      {id: "soft", effect: {type: "blur", kind: "image", radiusX: 0.4, radiusY: 0.4, tileMode: "clamp"}},
      {id: "sharpen", effect: {type: "runtimeShader", shaderId: unsharp, enabledWhen: true, inputs: {plate: "plate"}, uniforms: {
        amount: {type: "values", values: [1.2]},
        radius: {type: "values", values: [1]},
        threshold: {type: "values", values: [0]},
        halo: {type: "values", values: [0.06]}
      }}},
      {id: "codec", effect: {type: "runtimeShader", shaderId: compress, enabledWhen: true, inputs: {plate: "plate"}, uniforms: {
        qp: {type: "values", values: [24]},
        chroma: {type: "values", values: [1.5]}
      }}},
      {id: "deblockX", effect: {type: "runtimeShader", shaderId: deblock, enabledWhen: true, inputs: {plate: "plate"}, uniforms: {
        qp: {type: "values", values: [24]},
        vertical: {type: "values", values: [0]}
      }}},
      {id: "deblockY", effect: {type: "runtimeShader", shaderId: deblock, enabledWhen: true, inputs: {plate: "plate"}, uniforms: {
        qp: {type: "values", values: [24]},
        vertical: {type: "values", values: [1]}
      }}},
      {id: "grain", effect: {type: "runtimeShader", shaderId: "addGrain", enabledWhen: true, uniforms: {
        intensity: {type: "values", values: [0.004]},
        size: {type: "values", values: [1]},
        seed: {type: "values", values: [Doc.exp.time() * 30]},
        monochrome: {type: "values", values: [0]}
      }}}
    ]}} />
  </timeline>
);
```

## Sharpening

`unsharp` is After Effects' Unsharp Mask with a halo limit. It reads a 7 × 7 neighbourhood of the CG over the plate.

- `amount`: how much of the detail is added back. 1 is After Effects' 100%. Phones are usually 0.5 to 1.5.
- `radius`: the blur the detail is measured against, as a Gaussian sigma in pixels, 0.3 to 1.5.
- `threshold`: detail smaller than this is left alone, 0 to 1. After Effects' Threshold of 8 levels is 8/255.
- `halo`: how far the result may overshoot the brightest and darkest of the 3 × 3 pixels around it, 0 to 1. 0 sharpens without halos; 0.03 to 0.08 gives a phone's bright and dark rims.

The built-in `fx.sharpen` is a one-pixel sharpen with only `amount`. It reads only the CG, so it leaves no halo on the plate side of the edge.

## Compression and deblocking

`compress` imitates H.264's quantization. For each 8 × 8 block the CG touches, it composites the CG over the plate, converts to YCbCr, and rounds the block's DCT to H.264's step for the quantizer `qp`, coarser for higher frequencies. Its loss is within about 1 dB PSNR of x264's P-frames at the same `qp`. A block whose CG alpha stays under 0.02 is left alone, so a video's faint alpha noise doesn't count as CG.

- `qp`: like H.264's quantizer, 0 to 51. Phone video usually needs 10 to 30; a clean, high-bitrate plate needs less.
- `chroma`: the colour channels' step relative to brightness's. 1.5 smears colour a little more, as 4:2:0 video does.

`deblock` is H.264's normal deblocking filter, one pass across vertical block edges (`vertical` 0) and one across horizontal edges (`vertical` 1), at the same `qp`. Without it the block edges show more than a phone's ever do.

`compress` reads 128 pixels for each one it draws. An export of 150 frames at 1080 × 1920 takes about four times as long as the composite without it, so add it once the rest of the match is right.

A CG pass with a shadow catcher has partial alpha over the floor under it, and that floor gets the compression too. At the `qp` a phone plate needs, the floor's blocks stay within about 10% of the plate's.

## Grain

`fx.addGrain` is After Effects' Add Grain. Put it last: the plate's noise is what its codec left, and grain before `compress` is rounded away.

- `intensity`: the noise's width, 0 to 1. A rendered `intensity` of 0.02 measures 0.0053, so set it to 3.75 × the plate's measured `noise`. Below 0.004 the 8-bit output rounds most of it away.
- `size`: the grain's cells in pixels. Keep 1 for phone footage.
- `seed`: bind it to the frame number, `Doc.exp.time() * 30` at 30 fps, so the grain changes on every frame and renders the same each time.
- `monochrome`: 1 for grey grain, 0 for separate noise in each channel.

For a film look, `fx.filmGrain` models measured film stocks with these uniforms: `stock` (0 fine daylight, 1 daylight, 2 tungsten 500, 3 night 800, 4 soft 100, 5 16 mm, 6 super 8), `amount` (1 is 0.04 RMS of luma), `size`, `softness`, `color` (0 grey to 2), `blend` (0 add, 1 soft light, 2 density, 3 exposure), `shadows`, `midtones`, `highlights`, `midpoint`, `protectBlacks`, `rate` (new grain per second, 0 holds it) and `time` (`Doc.exp.time()`).

## Lens fringes

`fx.chromaticAberration` reads red `amount` pixels outward from the frame's centre and blue as far inward, scaled by the distance from the centre. Set `resolution` to the canvas size, such as `[1080, 1920]`. Put it before sharpening, and only when the plate shows colour fringes at its edges.

## Compare the texture by eye

This view turns everything but fine detail to grey, so grain, halos and blocks show plainly. Wrap the whole composite in it, look at a frame next to the CG with `get_frame`, and compare both sides of the edge. Remove it before exporting.

```tsx
import plate from "shots/plate.mp4";
import cg from "shots/cg.webm";

const detail = Doc.sksl`uniform shader image;
uniform float gain;
half4 main(float2 p) {
  float3 around = float3(0.0);
  for (int j = 0; j < 3; j++) {
    for (int i = 0; i < 3; i++) {
      around += float3(image.eval(p + float2(float(i - 1), float(j - 1))).rgb);
    }
  }
  float3 c = float3(image.eval(p).rgb);
  return half4(half3(clamp(0.5 + gain * (c - around / 9.0), 0.0, 1.0)), 1.0);
}`;

const frame = {x: 0, y: 0, width: 1080, height: 1920};
export default (
  <timeline canvas={{width: 1080, height: 1920, frameRate: 30, duration: 5, colorSpace: "srgb", alphaMode: "premultiplied"}}>
    <effect id="detail" effect={{type: "runtimeShader", shaderId: detail, enabledWhen: true, uniforms: {
      gain: {type: "values", values: [8]}
    }}}>
      <media id="plate" assetId="plate" common={{start: 0, duration: 5}} destination={frame} fit="fill" sampling={{filter: "linear", mipmap: "none"}} />
      <media id="cg" assetId="cg" common={{start: 0, duration: 5}} destination={frame} fit="fill" sampling={{filter: "linear", mipmap: "none"}} />
    </effect>
  </timeline>
);
```
