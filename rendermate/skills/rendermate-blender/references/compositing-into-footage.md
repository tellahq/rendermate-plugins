CG composited into phone footage looks fake for a few repeatable reasons: a camera that slides against the plate, CG floating or lit from the wrong side, CG in front of things it should be behind, and CG cleaner and sharper than the phone's picture. This recipe fixes each in order. It assumes the footage is `shot/plate.mp4` and the scene `shot/scene.blend`.

Contents: 1 the plate, 2 the camera solve, 3 Blender's own tracker (without the model), 4 holdouts, 5 light, 6 materials and contact, 7 motion blur and lens, 8 the CG pass, 9 the grade in `.rmate`, 10 breakdown passes.

## 1. The plate

Import or upload the footage into the scene's folder, such as `shot/plate.mp4`, so the session and exports read it as `//plate.mp4`. A solve needs a camera that moves through space: on a clip that only turns or barely moves, the lens, floor and scale are guesses. Measure the plate's noise and blockiness now with the plate-matching reference's script, since the grade in step 9 matches them.

## 2. The camera solve

Where your tools have `create_generation__rendermate__camera_solve`, use it: it finds the camera on every frame, its focal length, the floor and the scale in metres, which Blender's own tracker can't all do headless.

1. Call it with `source: "shot/plate.mp4"`, `outputs: ["track", "depth"]` and `output: "shot/track/"`, then `get_generation` until it ends. It takes minutes, longer the more frames the plate has, so trim the plate to the shot first. While it runs, `progress` says how many of the plate's frames it has been through and about how many seconds are left; then it works out the camera, which takes up to a few minutes more. Don't cancel it while `frames` keeps rising. It saves `shot/track/track.json` and `shot/track/depth.mp4`. Leave `scene` out of `outputs`: that `.rmate` file is for compositing in `.rmate` alone, and in the project folder it's a file the scene doesn't read. Pick `points` (and `planes`) on things you'll place CG on or behind, so the track file has their 3D positions.
2. Check the solve with `get_file` and `json_path`: a `.camera.reprojection_error_px` under a pixel is good, and `.camera.floor` says whether y = 0 is a floor it found. Scale comes from depth, good to about a tenth outdoors and less in bright, plain rooms: check one size against something real in the shot. A handheld phone's first camera sits 0.7 to 2 m above the floor; far outside that, the scale is off.
3. Load it in a script: `made = rendermate.load_track("//track/track.json", depth="//track/depth.mp4")`. `rendermate` is predefined; don't import it. It sets the scene's size, frame rate and frames to the footage's, and adds a camera keyed on every frame with the footage behind it, a shadow catcher on the floor, a sun to aim, a world lit by the footage, an empty at each point, the surfaces as planes, the solve's cloud as a mesh that doesn't render, and a compositor that lays the render over the footage. Its other arguments are `plate` (default: the footage the track file names, in the `.blend`'s folder), `matte` (a matte video kept over the 3D where white), `grain` (default 0) and `floor`. It sets Cycles with a transparent film, denoising, motion blur at a shutter of 0.5 and the Standard view transform. Keep Standard: a phone plate is display-referred, and AgX tones it down.
4. Check the track before building on it: put a small cube at a tracked point and look at a `draft` `get_filmstrip`. It should stay glued to its spot in the footage.

To pin a picture, video or text to a flat surface (a sign, a screen), use `create_generation__google__tapnext_plus_plus` with `planes` and a corner pin in `.rmate` (the format reference's corner-pin recipe). It needs no Blender.

## 3. Blender's own tracker, without the model

The session's clip operators need a Clip Editor, which its one window lacks. Start each tracking script with this setup. The clip keeps `use_fake_user`, since nothing else uses it yet:

```python
clip = D.movieclips.get("plate.mp4") or D.movieclips.load("//plate.mp4")
clip.use_fake_user = True
win = C.window_manager.windows[0]
area = win.screen.areas[0]
area.type = "CLIP_EDITOR"
space = area.spaces.active
space.clip = clip
region = next(r for r in area.regions if r.type == "WINDOW")
context = dict(window=win, screen=win.screen, area=area, region=region, space_data=space, edit_movieclip=clip)
```

- **Track** in one call: every 25 frames, `C.scene.frame_set(f)` and `space.clip_user.frame_current = f`, then inside `with C.temp_override(**context):` deselect with `bpy.ops.clip.select_all(action="DESELECT")`, run `bpy.ops.clip.detect_features(placement="FRAME", margin=24, threshold=0.3, min_distance=90)`, and `bpy.ops.clip.track_markers(backwards=False, sequence=True)` and again with `backwards=True`. A 150-frame clip took about 30 seconds.
- **Solve** in another call: `bpy.ops.clip.solve_camera()`, read `clip.tracking.reconstruction.average_error`, then `bpy.ops.clip.clean_tracks(frames=15, error=max(1, 2 * error), action="DELETE_TRACK")` and solve again, until the error stops falling. Under a pixel is good.
- **The focal length is its limit.** `clip.tracking.settings.refine_intrinsics_focal_length = True` refines the lens only when the first solve is already close, an `average_error` of a few pixels. When `clip.tracking.camera.focal_length_pixels` doesn't move, sweep it: with refinement off, solve at fixed focal lengths (such as 900 to 2100 px in steps of 100, then ±50 and ±25 around the best), keep the one with the lowest error, then clean. That took one shot from 45 px to 0.29 px. A rotation-only solve, or a wrong focal length, makes CG slide against the plate.
- **Use it**: give the scene's camera a Camera Solver constraint (`cam.constraints.new("CAMERA_SOLVER")` with its `clip` set), and set `cam.data.lens` and `cam.data.sensor_width` from `clip.tracking.camera`. The solve has no floor or scale: orient it yourself, such as by fitting a plane to the bundles of tracks on the floor and putting the camera about 1.5 m above it.

## 4. Holdouts: CG behind real things

A holdout cuts the CG where something real is in front of it. Pick by what's in front:

- **A picked object** (a mug, a pillar, a car): a `create_generation__meta__sam_2_1_small` matte, with `picks` of points on it (and `include: false` points on what to leave out) or a `box`, on a frame where it's clear. It follows the object through videos up to 10 minutes, and its `matte` is a grey video at up to 1280 pixels on its long side. It's clean on objects and sky, weaker on large buildings.
- **People**: `create_generation__bytedance__rvm`, which finds only people, in videos up to an hour.
- **Everything nearer than the CG**: the camera solve's depth video, through `load_track`'s `depth`, when you composite in Blender.
- **Simple shapes on a good solve** (a box-shaped pillar, a wall): geometry with `is_holdout = True`, placed from the track's points. A proxy a few pixels off cuts a visible edge, so check it in a `final` frame: a misfit cylinder around a mug cut a white crescent where a SAM matte was clean.

In `.rmate`, a matte works as a holdout this way: the plate at the bottom, the CG over it, and the plate again on top with a `mask` effect whose `mode` is `"luminance"` and whose `matte` is a `visible: false` `<media>` of the matte video, sized to the plate. In Blender, pass it to `load_track` as `matte="//sam/matte.mp4"`, in the scene's folder.

## 5. Light

- `load_track`'s world wraps the footage around the scene, which tints light and reflections like the place filmed. Its sun is a placeholder: aim it where the footage's light comes from, and match the softness of the real shadows (the sun's `angle`, or a large area light for overcast or indoor light).
- An HDRI as the only light gives shadows with several lobes from its lamps. Use it for reflections only, through a Light Path node's Is Glossy Ray mixing it with a plain colour, and light with one big soft key.
- Calibrate against the plate: put a grey stand-in where a real object is (such as a box on a real plinth), render a `final` frame, and compare its lit and shaded faces with the real object's in the plate. Change the key and fill until both match in brightness and colour.
- Volumes (fog, cloud) over a transparent film come out with speckled alpha: `render_estimate.warnings` names it `noisy_alpha`, with the compositor fix. Keep them small and thin: thick haze reads as smoke.

## 6. Materials and contact

Use scanned textures and models. Real surfaces have roughness variation, dirt and wear; a perfectly even glaze or plastic reads as CG. Ground every object: fix `scene.floating` and `scene.sinking`, and keep objects over ground the shadow catcher covers, since their shadows can't fall on anything else. Real motion has small irregularities: a roll with a bounce, a path that wavers.

## 7. Motion blur and lens

- Keep motion blur on. `load_track` sets a shutter of 0.5 frames; a phone in daylight shoots faster, about 0.15 to 0.25. Match the blur on a moving edge in the plate.
- Phones keep nearly everything in focus: leave depth of field off unless the plate shows it.
- Add the lens's softness in the grade (step 9), rather than in the render, so you can change it without rendering again.

## 8. The CG pass

Render the CG alone with alpha and composite it over the untouched plate in `.rmate`, where a grade change costs seconds instead of a Cycles export. `load_track`'s compositor lays the CG over the plate, so point its output at the render instead:

```python
tree = C.scene.compositing_node_group
layers = next(n for n in tree.nodes if n.type == "R_LAYERS")
output = next(n for n in tree.nodes if n.type == "GROUP_OUTPUT")
tree.links.new(layers.outputs["Image"], output.inputs[0])
```

With a volume, route the image through the alpha Denoise and Set Alpha (`Type` `Replace Alpha`) that `noisy_alpha`'s `fix` describes. The shadow catcher's shadows come out in the alpha. Then check `render_estimate`, export a test range, and export the whole pass with `format: "webm"` and `save_as: "renders/shot-cg.webm"`.

Compositing in Blender instead, with `load_track`'s compositor as it is and an `mp4` export, takes one export, but every grade change is another Cycles export.

## 9. The grade in `.rmate`

Make a `.rmate` file at the plate's size, frame rate and length: the plate, the CG pass over it, and any holdout layer on top (step 4). Then follow [matching a phone plate](skill://rendermate-rmate/references/plate-matching.md) on the CG layer, in this order:

1. Grade the CG to the plate with `curves` and `colorMatrix`: lift its blacks and cap its whites at the plate's (a phone plate often peaks well under white), and match the saturation.
2. Soften it with a `blur` of under a pixel, the lens's softness.
3. Sharpen, compress and deblock it with the reference's shaders, which give it the phone's halos and 8-pixel blocks.
4. Add `fx.addGrain` with an `intensity` of 3.75 times the plate's measured noise.

Check frames with `get_frame` at full size next to the plate's, and show the user the preview. Export only when they ask for a file.

## 10. Breakdown passes

A VFX breakdown shows the shot's layers: the tracking points, a wireframe, a clay pass and the rig, then the final. Make each a scene in the same `.blend` that shares the camera, frame range and objects: keep the shot's objects in collections (not the scene's own top collection) and link those into each pass's scene. Export each with `scene` and the same `frames`:

- **Clay**: Workbench (`scene.render.engine = "BLENDER_WORKBENCH"`), with `scene.display.shading` set to one colour (`color_type = "SINGLE"`), studio light, and cavity and shadows on. It renders in seconds.
- **Wireframe**: copies of the meshes, in a collection only this scene has, with a Wireframe modifier and an emissive material, in EEVEE.
- **Rig**: bones don't render, so parent small emissive shapes to each bone.
- **Tracking points**: small emissive spheres at the track's empties, or the markers in the camera solve's `scene` `.rmate` file.

Cut between them in a `.rmate` file with wipes, over the plate where it helps.
