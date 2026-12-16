---
name: rendermate-blender
description: Covers building, editing, checking and rendering Blender `.blend` scenes in Rendermate's cloud Blender, with edit_blender_file (inspecting, Python scripts, findings and render_estimate), background jobs that bake simulations or run long scripts with get_blender_job and cancel_blender_job, get_frame and get_filmstrip with `quality`, create_export and get_export, import_file for Poly Haven and Sketchfab assets, and, where your tools have them, the models that fit CG into real footage, create_generation__rendermate__camera_solve, create_generation__google__tapnext_plus_plus, create_generation__bytedance__vda_metric_small, create_generation__meta__sam_2_1_small and create_generation__bytedance__rvm, with get_generation and `rendermate.load_track`. Use when the user wants to make, change, light, animate, simulate (fluids, smoke, cloth, rigid bodies, particles), bake, check or render a 3D scene in Blender, put a 3D model or CG into real or phone footage so it looks filmed (camera tracking, match moving, shadow catchers, holdouts, VFX), or make a VFX breakdown. Not for 3D text or motion graphics a `.rmate` file draws (rendermate-rmate), or for previewing or sharing a Blender project the user already has without changing it (rendermate-sharing).
---

# Blender scenes in Rendermate

Rendermate runs Blender 5.2.5 for you. A `.blend` is a versioned workspace file: you build and change it with Python through `edit_blender_file`, look at it with `get_frame`, and render it with `create_export`. Don't run Blender on the user's machine, and don't re-upload a scene to change it. Where your tools have no `edit_blender_file`, the organization doesn't have Blender editing: you can still upload a `.blend` and preview, share or export it (`rendermate-sharing`).

For CG composited into real footage, read [compositing into footage](references/compositing-into-footage.md) before you start: it has the whole recipe, from the camera solve to the grade.

## The loop

1. **Give the scene a folder of its own**, such as `shot/scene.blend`. The folder, with every folder below it, is the scene's project: the session and every export read all of it, so keep in it only what the scene reads (footage, textures, HDRIs, track files), and save exports and stills outside it, such as `renders/shot.webm`.
2. **Change it with scripts.** Each `edit_blender_file` call with `code` runs Python on the newest version and saves the next one if the scene changed. Make several changes per script, and pass `inspect: true` to get the scene and its `findings` back in the same call.
3. **Look at it** with `get_frame` and `quality`: `draft` for layout, `preview` for materials and light, `final` before you export. Use `get_filmstrip` with `quality` to see motion.
4. **Fix the findings** (below) before a `final` frame.
5. **Check the cost**: one `final` `get_frame` at the scene's size, then inspect again and read `render_estimate`.
6. **Export** a short range first, then the whole shot, and follow it with `get_export`.

## Scripts and sessions

- A script has `bpy`, `D` (`bpy.data`), `C` (`bpy.context`) and `rendermate` already defined. Set `result` to return a value; `output` holds what it printed.
- A call with `code` may take 2 minutes, counted from when Rendermate receives it, opening the scene included. A script still running then stops and changes nothing. Split long work, such as tracking and solving, into several calls, or run it as a background job (below).
- A script that fails changes nothing and returns its line and traceback: fix that line and send it again.
- Calls within 2 minutes of each other reuse the open scene, so iterate in quick succession. An organization has at most 8 sessions open; past that a call fails with `blender.session_limit`, so call again after its `retry_after`.
- When someone else may edit the scene, pass `base_version`: a stale one fails with `file.version_conflict`, so inspect again and redo the change on the newest version.
- The session holds the folder's files that were recorded when the call began. A binary file whose `upload_file` hasn't answered `recorded` yet isn't there, and a script that opens it fails with `FileNotFoundError`.

## Simulations and long work: background jobs

An export refuses a scene whose simulations aren't baked (inspect lists them in `unbaked`), since its frames render on many GPUs at once. Bake them, and run any script longer than 2 minutes, as a background job:

1. Set up the simulation with a normal call: a fluid domain and its flows, smoke, cloth, rigid bodies or particles, with `scene.frame_start` and `scene.frame_end` covering the shot.
2. Call `edit_blender_file` with `code: "result = rendermate.bake()"` and `background: true`. It returns a `job` (`bjob_…`) at once. `rendermate.bake()` bakes every simulation of the active scene over its frame range; fluids write cache folders beside the `.blend`.
3. Follow it with `get_blender_job` until it's `succeeded`, `failed` or `cancelled`; each check waits up to 45 seconds, so call again at once. While it runs, `progress` has a fluid's `frames` done of `total`, and `cost_usd` what it has cost so far. Another long script reports its own with `rendermate.progress(fraction, message)`.
4. Once it `succeeded`, the scene is the `.blend`'s new `version`, and the files the script wrote in its folder (`saved_files`), such as the caches, are saved there, where frames and exports read them. Look at a `preview` frame mid-simulation, then export.

A job may run 60 minutes; past that it fails with the file unchanged, so lower the domain's `resolution_max` or the frame range. Stop one with `cancel_blender_job`: the file stays as it was, and the time it ran is paid for. While a job runs, other edits of the file fail with `blender.job_running`: wait for it or cancel it. Bake again after changing a simulation, since its caches are of the scene as baked. A fluid's caches can be hundreds of megabytes, which the workspace stores.

## Paths and data that survive

- **Load files by their path relative to the `.blend`**, such as `//plate.mp4` or `//textures/rock/rock_diff_2k.jpg`. After each script the session saves paths into the folder as relative. A file outside the folder, or an absolute path, shows in inspect's `missing`: an export can't read it and fails minutes in, though the session's frames still render it. Check `missing` is empty before you export.
- **Blender saves only data something uses.** A movie clip, image or material a script loads but nothing uses is gone on the next call, with a `blend.unsaved_data` warning. Set `use_fake_user = True` on anything a later call needs, such as a clip you track in the next script.

## Findings to fix before rendering

Inspect (`edit_blender_file` without `code`, or `inspect: true` with it) after each change that moves, adds or retextures objects. `findings` has errors that keep the scene from rendering (`scene.no_camera`, `scene.missing_file`) and warnings for what makes CG look fake, measured on the evaluated meshes at the current frame and up to 11 frames across the animation:

- `scene.interpenetration`: two objects pass through each other, with both names, where, how deep and on which frames. A holdout counts, since it stands for something in the footage. The parts of one model aren't checked against each other, as a drawer sits in its cabinet on purpose: objects under one parent, or in one collection appended or linked from another `.blend`.
- `scene.sinking` and `scene.floating`: an object sinks into, or holds still just above, the ground or shadow catcher under it (not a part of its own model). A floating object casts no contact shadow, which gives CG away at once.
- Both count surfaces within 2 mm × √(the smaller object's size in metres) as touching: 0.6 mm for a 10 cm object, 2 mm for 1 m, 6 mm for 10 m, about a pixel where such an object is usually framed.
- `scene.uv_stretch` and `scene.missing_uvs`: an image texture stretched over its UVs, or a mesh with no UVs for it. On the surfaces the camera sees at the current frame, it also flags a texture drawn at least twice as coarse as on the rest, where its pixels show larger than the render's, and a repeating one drawn twice as coarse or fine. A part a model hides, such as its underside, often has fewer pixels on purpose and isn't counted. A scanned or baked texture is made for its UVs, so for one of those use its larger textures (such as 4k) rather than unwrapping again.

Each `message` says how to fix it. A finding you intend, such as a rock meant to be half buried, can stay. `scene.check_skipped` says what a large scene left unchecked: set `scene.frame_current` to a frame you care about and inspect again to check it first.

## Frames

`get_frame` and `get_filmstrip` with `quality` render the newest version in the editing session, as a PNG:

- `draft`: Workbench at half the scene's size in a fraction of a second, base colours and textures with no shadows, glass or emission. Use it for layout and framing.
- `preview`: the scene's engine at half size with few samples, about a second. Use it for materials and light.
- `final`: exactly what an export renders, seconds to minutes. Render it once before exporting. A slow one returns `frame.rendering`: call again with the same arguments.

Pass `width` or `height`, such as the scene's own, to judge small detail at full size. Pass `save_as` (outside the project folder) to keep a still or to measure it later. A frame of the same content, quality and size renders once, so ask again rather than re-render.

## Cost, then export

- **Read `render_estimate` before every export.** After a `final` `get_frame` at the scene's own size, inspect gives `seconds_per_frame`, `gpu_hours` and `cost_usd` for an export, and for Cycles what a `fast` export would take and cost. They're upper bounds: the session renders on a share of a GPU, and an export also opens the scene for each segment.
- **Fix `render_estimate.warnings` first.** Each names a setup that makes every frame slow, costly or noisy, with its `fix`: high samples, many bounces, a large scattering volume, heavy geometry, many lights, and `noisy_alpha`, a volume over a transparent background whose alpha the denoiser leaves speckled. Denoise the alpha in the compositor as its `fix` says.
- **Export a test range first**, such as `frames: "36-72"` across the hardest moment, before the whole shot.
- **Pick the format by where the video goes.** `mp4` to watch or download. `webm` keeps alpha (with `film_transparent` on) and sound, for a CG pass to grade over footage in a `.rmate` file: save it with `save_as`, such as `renders/shot-cg.webm`.
- **`fast`** renders Cycles on faster GPUs, about 2.5 times as fast, at a higher price per minute. Use it when the user waits on the result.
- **Exports split into segments**, each rendered on its own machine: a Cycles shot under 36 seconds splits into about six, others into 6-second ones. Segments already rendered are reused at no cost, so exporting an unchanged version again is free.
- **Follow it with `get_export`.** While it renders, `progress` counts frames `done` of `total`. `progress.queue` means it waits for a GPU machine to start, with `since` and about how many renders wait with it; `done` stays 0 meanwhile. Waiting a few minutes is normal: keep checking, and don't start the export again.

## Assets: scanned beats procedural

Procedural materials are the clearest giveaway of CG next to real footage: too clean, too even, too sharp. Use scanned assets: Poly Haven HDRIs, textures and models (CC0), or Sketchfab models once the user has connected their account. Import them straight into the scene's folder with `import_file` and the asset's page as `url`, such as `path: "shot/textures/rock_wall_08"` (`rendermate-files` lists the formats and resolutions), then load them by their relative path. Tell the user the asset's `credit` line, which `get_file` shows, and any licence `warning` before you use it.

Bring a model of several parts in whole, so its parts move together and inspect doesn't flag them against each other. Append its collection: `with bpy.data.libraries.load("//models/drawer_cabinet/drawer_cabinet_1k.blend") as (src, dst): dst.collections = ["drawer_cabinet"]`, then `C.scene.collection.children.link(dst.collections[0])`. For a glTF or FBX, parent its imported objects to one empty.

## CG in real footage, in short

The reference has the recipe; these are the decisions:

- **Solve the camera** with `create_generation__rendermate__camera_solve` and load it with `rendermate.load_track`, which sets up the camera, the footage behind it, a shadow catcher and lighting from the footage. Without that model, use Blender's own tracker in the session (the reference shows how), which can't always find the focal length.
- **Pin to a flat surface** (a sign, a screen) with `create_generation__google__tapnext_plus_plus` and a corner pin in `.rmate`. That needs no Blender.
- **Hide CG behind real things**: a `create_generation__meta__sam_2_1_small` matte for a picked object, `create_generation__bytedance__rvm` for people, the camera solve's depth video, or `is_holdout` geometry for simple shapes.
- **Render the CG with alpha and grade it in `.rmate`**, over the untouched footage, per the plate-matching reference. A grade change there re-renders in seconds for a fraction of a cent; a Cycles export takes minutes and tens of cents.

Each model's tool runs in the background: follow it with `get_generation`.
