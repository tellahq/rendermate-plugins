Copy one block into a new `.rmate` file. Each example works without imports. The first three paint a background. The others filter the children of an `<effect>`: replace the example shapes with your artwork and keep the background outside the effect. In those five examples `image` is the shader input Rendermate supplies from the children. Return premultiplied color so transparent edges stay transparent.

Coordinates are canvas pixels, with Y increasing downward. These examples use untransformed nodes on a 1920 × 1080 canvas. When resizing, update the pixel coordinates in the uniforms and the shapes together. Check the first, middle and last frames with `get_frame`: `inspect_rmate_file` cannot infer custom shader bounds.

## Rotating starburst

`center` locates the hub in pixels. `pairs` counts light and dark pairs, so 14 gives 28 alternating rays. Use a positive whole number to join the first and last sectors. `turns` is clockwise rotation in revolutions, here 0.015 per second. Edit the two RGB triples for other colors.

```tsx
const burst = Doc.sksl`
uniform float2 center;
uniform float pairs;
uniform float turns;
half4 main(float2 p) {
  float2 q = p - center;
  float angle = dot(q,q) < 0.0001 ? 0.0 : atan(-q.y, q.x);
  float phase = fract((angle / 6.28318530718 + 0.5 + turns) * pairs);
  float3 rgb = phase < 0.5 ? float3(124,198,255) : float3(223,244,255);
  return half4(rgb / 255.0, 1.0);
}`;
export default (
  <timeline canvas={{width: 1920, height: 1080, frameRate: 30, duration: 8, colorSpace: "srgb", alphaMode: "premultiplied"}}>
    <fill id="rays" paint={{style: "fill", source: {type: "shader", shaderId: burst, uniforms: {
      center: {type: "values", values: [960, 540]},
      pairs: {type: "values", values: [14]},
      turns: {type: "values", values: [Doc.exp.time() * 0.015]}
    }}}} />
  </timeline>
);
```

## Moving stripes and zigzags

`center` anchors the pattern. `wave` holds wavelength, amplitude and stripe thickness in pixels. Set amplitude to zero for straight stripes. Keep wavelength and thickness positive. `offset` moves the pattern down in pixels. The loop travels six full color pairs in eight seconds.

```tsx
const bands = Doc.sksl`
uniform float2 center;
uniform float3 wave;
uniform float offset;
half4 main(float2 p) {
  float x = abs(mod(p.x - center.x, wave.x) - 0.5 * wave.x);
  float zig = wave.y - x * (4.0 * wave.y / wave.x);
  float period = 2.0 * wave.z;
  // Break ties at pixel centers so rounding can't flip an edge between frames.
  float phase = mod(center.y - p.y + zig + mod(offset, period) + 0.01, period);
  float3 rgb = phase < wave.z ? float3(223,244,255) : float3(124,198,255);
  return half4(rgb / 255.0, 1.0);
}`;
export default (
  <timeline canvas={{width: 1920, height: 1080, frameRate: 30, duration: 8, colorSpace: "srgb", alphaMode: "premultiplied"}}>
    <fill id="zigzag" paint={{style: "fill", source: {type: "shader", shaderId: bands, uniforms: {
      center: {type: "values", values: [960, 540]},
      wave: {type: "values", values: [160, 40, 40]},
      offset: {type: "values", values: [Doc.exp.time() * 60]}
    }}}} />
  </timeline>
);
```

## Notebook paper and gridlines

`center` sets the grid origin. `cell` is the positive spacing in pixels. `ink` is line opacity and `grain` sets the paper's brightness variation, both from 0 to 1. Use zero grain for a clean grid. The fixed pixel hash gives a fine stationary texture without a noise image.

To match the grain or sharpening of phone footage, see [Matching a phone plate](https://rendermate.com/docs/files/plate-matching) for the built-in `fx.addGrain` and the `unsharp` shader that sharpens against the plate.

```tsx
const paper = Doc.sksl`
uniform float2 center;
uniform float cell;
uniform float ink;
uniform float grain;
half4 main(float2 p) {
  float2 d = abs(fract((p-center) / cell + 0.5) - 0.5) * cell;
  float line = 1.0 - smoothstep(0.7, 2.7, min(d.x, d.y));
  float noise = fract(52.982 * fract(dot(floor(p), float2(0.06711, 0.00584))));
  float3 base = float3(1.0 - grain * noise);
  return half4(mix(base, float3(76,101,128)/255.0, line * ink), 1.0);
}`;
export default (
  <timeline canvas={{width: 1920, height: 1080, frameRate: 30, duration: 4, colorSpace: "srgb", alphaMode: "premultiplied"}}>
    <fill id="grid" paint={{style: "fill", source: {type: "shader", shaderId: paper, uniforms: {
      center: {type: "values", values: [960, 540]},
      cell: {type: "values", values: [54]},
      ink: {type: "values", values: [0.16]},
      grain: {type: "values", values: [0.035]}
    }}}} />
  </timeline>
);
```

## Shine

`image` is the artwork. `center` sets the sweep's midpoint in pixels. `travel` is the signed distance in pixels along a 30° diagonal. Start and finish well outside the artwork so the halo fades away. The two Gaussian widths in the shader control the broad glow and narrow highlight.

```tsx
const shine = Doc.sksl`
uniform shader image;
uniform float2 center;
uniform float travel;
half4 main(float2 p) {
  half4 c = image.eval(p);
  float d = dot(p - center, float2(0.8660254,-0.5)) - travel;
  float light = 0.3*exp(-d*d/40000.0) + 0.4*exp(-d*d/4225.0);
  return half4(mix(c.rgb, half3(c.a), half(light)), c.a);
}`;
export default (
  <timeline canvas={{width: 1920, height: 1080, frameRate: 30, duration: 1.5, colorSpace: "srgb", alphaMode: "premultiplied"}}>
    <fill id="bg" paint={{style: "fill", source: {type: "solid", color: "#edf1f5"}}} />
    <effect id="sweep" effect={{type: "runtimeShader", shaderId: shine, enabledWhen: true, uniforms: {
      center: {type: "values", values: [960, 540]},
      travel: {type: "values", values: [Doc.keys([0, -1334], [44/30, 1334])]}
    }}}>
      <shape id="badge" geometry={{type: "circle", center: {x: 960, y: 540}, radius: 360}}
        paint={{style: "fill", source: {type: "solid", color: "#2635bf"}}} />
    </effect>
  </timeline>
);
```

## Page curl

`image` holds the page. `box` gives its left, top, width and height in pixels. Width and height must both be positive. `fold` moves a point on the crease, in canvas pixels, from right to left. `radius` is the positive roll radius in pixels. The shader samples both faces of the roll, tints the back white and leaves the revealed area transparent. Keep the transparent fill to give the curl room.

```tsx
const curl = Doc.sksl`
uniform shader image;
uniform float4 box;
uniform float2 fold;
uniform float radius;
half4 page(float2 p) {
  float2 end = box.xy + box.zw;
  if (p.x < box.x || p.y < box.y || p.x >= end.x || p.y >= end.y) return half4(0);
  return image.eval(clamp(p, box.xy + 0.5, end - 0.5));
}
half4 main(float2 p) {
  float2 n = float2(0.9659258,0.2588190);
  float d = dot(p-fold,n);
  if (d >= radius) return half4(0);
  float a = asin(clamp(d/radius,0.0,1.0));
  float arc = d <= 0.0 ? d : radius*a;
  half4 front = page(p+n*(arc-d));
  front.rgb *= half(1.0 - 0.12*a);
  half4 back = page(p+n*(3.14159265*radius-arc-d));
  back.rgb = mix(back.rgb,half3(back.a),0.9) * half(0.6+0.4*cos(a));
  return (back+front*(1.0-back.a))*half(1.0-smoothstep(radius-1.0,radius,d));
}`;
export default (
  <timeline canvas={{width: 1920, height: 1080, frameRate: 30, duration: 2, colorSpace: "srgb", alphaMode: "premultiplied"}}>
    <fill id="bg" paint={{style: "fill", source: {type: "solid", color: "#edf1f5"}}} />
    <effect id="peel" effect={{type: "runtimeShader", shaderId: curl, enabledWhen: true, uniforms: {
      box: {type: "values", values: [480, 270, 960, 540]},
      fold: {type: "values", values: [Doc.keys([0.2, 1920, "easeInQuad"], [0.95, 832, "easeOutQuad"], [1.7, -256]), 540]},
      radius: {type: "values", values: [70]}
    }}}>
      <fill id="bounds" paint={{style: "fill", source: {type: "solid", color: "#00000000"}}} />
      <shape id="page" geometry={{type: "rect", rect: {x: 480, y: 270, width: 960, height: 540}}}
        paint={{style: "fill", source: {type: "solid", color: "#3259db"}}} />
      <shape id="disc" geometry={{type: "circle", center: {x: 960, y: 540}, radius: 180}}
        paint={{style: "fill", source: {type: "solid", color: "#ffcd52"}}} />
    </effect>
  </timeline>
);
```

## Sphere wrap

`image` is the flat map. Draw it in `box` (left, top, width, height) in pixels. Use equal, positive width and height. For a world map, stretch the entire equirectangular image to fill that square. `turns` rotates it in revolutions. `shading` controls how dark the rim gets, from 0 (flat) to 1 (black at the edge). Keep the left and right edges of your map alike so they join when the sphere turns.

```tsx
const globe = Doc.sksl`
uniform shader image;
uniform float4 box;
uniform float turns;
uniform float shading;
half4 main(float2 p) {
  float radius = box.z * 0.5;
  float2 d = (p - box.xy - box.zw * 0.5) / radius;
  float coverage = clamp((1.0-length(d))*radius+0.5, 0.0, 1.0);
  if (coverage <= 0.0) return half4(0);
  float z = sqrt(max(1.0-dot(d,d),0.0));
  float longitude = abs(d.x)+z < 0.00001 ? 0.0 : atan(d.x,z);
  float u = fract(longitude / 6.28318530718 + 0.5 - turns);
  float v = asin(clamp(d.y,-1.0,1.0)) / 3.14159265 + 0.5;
  float2 xy = clamp(float2(u,v)*box.zw, float2(0.5), box.zw-0.5);
  half4 color = image.eval(box.xy + xy);
  color.rgb *= half(mix(1.0,z,shading));
  return color * half(coverage);
}`;
export default (
  <timeline canvas={{width: 1920, height: 1080, frameRate: 30, duration: 8, colorSpace: "srgb", alphaMode: "premultiplied"}}>
    <fill id="bg" paint={{style: "fill", source: {type: "solid", color: "#edf1f5"}}} />
    <effect id="sphere" effect={{type: "runtimeShader", shaderId: globe, enabledWhen: true, uniforms: {
      box: {type: "values", values: [540, 120, 840, 840]},
      turns: {type: "values", values: [Doc.exp.time() / 8]},
      shading: {type: "values", values: [0.35]}
    }}}>
      <shape id="base" geometry={{type: "rect", rect: {x: 540, y: 120, width: 840, height: 840}}}
        paint={{style: "fill", source: {type: "solid", color: "#3259db"}}} />
      {[645, 855, 1065, 1275].map(x => (
        <shape id={`spot-${x}`} geometry={{type: "circle", center: {x, y: 540}, radius: 85}}
          paint={{style: "fill", source: {type: "solid", color: "#ffcd52"}}} />
      ))}
    </effect>
  </timeline>
);
```

## Cylinder wrap

`image` wraps around the cylinder. `size` gives the canvas width and height in pixels. Both dimensions and `radius` must be positive. Keep the transparent fill so the shader can sample the whole canvas. `angles` holds tilt and clockwise roll in radians. Keep tilt between −1.5 and 1.5 so the cylinder never points straight at the viewer. `turns` controls rotation in revolutions. Both faces show through gaps.

To replace the dots with `<text>`, import a font such as `host://font/inter`. The canvas from `x = 0` to `x = size.x` wraps through 360°, so spread the lettering across the full width and match the spacing across the seam to the gaps between words. Center a thin strip of text at `y = size.y / 2` to make a ring.

```tsx
const cylinder = Doc.sksl`
uniform shader image;
uniform float2 size;
uniform float radius;
uniform float2 angles;
uniform float turns;
half4 face(float2 p, float z) {
  float u = fract(atan(p.x,z)/6.28318530718 + turns + 0.5);
  float y = (p.y + z*sin(angles.x))/cos(angles.x) + size.y*0.5;
  if (y < 0.0 || y >= size.y) return half4(0);
  half4 color = image.eval(clamp(float2(u*size.x,y), float2(0.5), size-0.5));
  color.rgb *= half(0.65 + 0.35*abs(z*cos(angles.x))/radius);
  return color;
}
half4 main(float2 p) {
  float2 d = p - size*0.5;
  float c = cos(angles.y), s = sin(angles.y);
  float2 q = float2(c*d.x+s*d.y, -s*d.x+c*d.y);
  if (abs(q.x) >= radius) return half4(0);
  float z = sqrt(max(radius*radius - q.x*q.x,0.0));
  half4 front = face(q,z);
  half4 back = face(q,-z);
  return front + back*(1.0-front.a);
}`;
export default (
  <timeline canvas={{width: 1920, height: 1080, frameRate: 30, duration: 6, colorSpace: "srgb", alphaMode: "premultiplied"}}>
    <fill id="bg" paint={{style: "fill", source: {type: "solid", color: "#edf1f5"}}} />
    <effect id="band" effect={{type: "runtimeShader", shaderId: cylinder, enabledWhen: true, uniforms: {
      size: {type: "values", values: [1920, 1080]},
      radius: {type: "values", values: [453.6]},
      angles: {type: "values", values: [52*Math.PI/180, -18*Math.PI/180]},
      turns: {type: "values", values: [Doc.exp.time() / 6]}
    }}}>
      <fill id="bounds" paint={{style: "fill", source: {type: "solid", color: "#00000000"}}} />
      {[80,240,400,560,720,880,1040,1200,1360,1520,1680,1840].map(x => (
        <shape id={`dot-${x}`} geometry={{type: "circle", center: {x, y: 540}, radius: 70}}
          paint={{style: "fill", source: {type: "solid", color: "#3259db"}}} />
      ))}
    </effect>
  </timeline>
);
```

## Tear apart

`image` supplies both halves of the sheet. `box` sets the tearing area (left, top, width, height) in pixels. Use a positive width and height and leave padding above and below your artwork so the tear clears both edges. `progress` moves the tip from the top (0) to the bottom (1).

Keep the transparent `<fill id="bounds" />` so the corners don't clip as they swing out. In this example the sheet grows from 960 × 540 to about 1068 × 564 pixels.

`rotation` sets the final outward angle on each side. Keep it between 0° and 15°. Negative angles fold the halves over each other and can push premultiplied alpha to 2. At larger angles the eight-step loop loses accuracy when it traces each output pixel back to the sheet. At 30° it can miss by 9 pixels.

```tsx
const tear = Doc.sksl`
uniform shader image;
uniform float4 box;
uniform float progress;
uniform float rotation;
half4 main(float2 p) {
  float2 u = p - box.xy;
  float2 pivot = float2(box.z*0.5, progress*box.w);
  float2 d = u - pivot;
  float angle = radians(rotation)*progress*progress;
  float bend = max(box.w*0.15, angle*box.z*1.5);
  half4 color = half4(0);
  for (int k = 0; k < 2; k++) {
    float side = k == 0 ? -1.0 : 1.0;
    float2 q = u;
    for (int i = 0; i < 8; i++) {
      float a = side*angle*smoothstep(0.0,bend,pivot.y-q.y);
      float c = cos(a), s = sin(a);
      q = pivot + float2(c*d.x+s*d.y,-s*d.x+c*d.y);
    }
    float zig = 1.0 - 4.0*abs(fract(q.y/box.w*6.0 + 0.25) - 0.5);
    float coverage = clamp(side*(q.x-pivot.x-zig*24.0)+0.5,0.0,1.0);
    color += image.eval(box.xy + q) * half(coverage);
  }
  return color;
}`;
export default (
  <timeline canvas={{width: 1920, height: 1080, frameRate: 30, duration: 2, colorSpace: "srgb", alphaMode: "premultiplied"}}>
    <fill id="bg" paint={{style: "fill", source: {type: "solid", color: "#edf1f5"}}} />
    <effect id="split" effect={{type: "runtimeShader", shaderId: tear, enabledWhen: true, uniforms: {
      box: {type: "values", values: [320, 180, 1280, 720]},
      progress: {type: "values", values: [Doc.keys([0.5, 0, "easeOutQuad"], [1.4, 1])]},
      rotation: {type: "values", values: [5]}
    }}}>
      <fill id="bounds" paint={{style: "fill", source: {type: "solid", color: "#00000000"}}} />
      <shape id="sheet" geometry={{type: "rect", rect: {x: 480, y: 270, width: 960, height: 540}}}
        paint={{style: "fill", source: {type: "solid", color: "#3259db"}}} />
      <shape id="disc" geometry={{type: "circle", center: {x: 960, y: 540}, radius: 180}}
        paint={{style: "fill", source: {type: "solid", color: "#ffcd52"}}} />
    </effect>
  </timeline>
);
```
