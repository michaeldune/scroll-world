# SimpliGen backend - local, $0 per clip

SimpliGen renders the whole build on the user's own GPU: the stills (Qwen Image 2.1) and
the video chain (MiniMax H3 or LTX 2.5), through its MCP tools (`mcp__simpligen__*`).
No credits, no per-clip USD; the cost is GPU time. It is the DEFAULT backend whenever
those tools are present (SKILL Step 0); Monid and Higgsfield stay as the cloud route.

Everything after a clip lands on disk is unchanged: frame extraction (pipeline.md §3),
encoding (§5), the 9:16 chain (§6b), assembly and seam QA. Only the "generate" calls
differ, and they are MCP tool calls made by the agent, not shell commands, so the
`gen_*` functions in pipeline.md §1/§2/§4 are replaced by the loop below.

## Qualified 2026-12-06 (one connector, one seed, 12 GB card)

Two 16:9 clay-diorama stills from Qwen Image 2.1 (1344x768), a 5 s connector from still
A to still B on each model, last frame compared with still B (mean absolute pixel
difference; 28-30 is "the wrong picture"):

| Preset | Output | Time for 5 s | first vs A | last vs B | Path between |
|---|---|---|---|---|---|
| pi-H3 I2V, 768p | 1344x768, 124 frames | 1:28 | 5.9 | 5.0 | pulls back until both islands share the frame, then glides over - reads as one connected world |
| LTX 2.5 FML, 720p | 1280x704, 121 frames | 2:33 | 5.5 | 5.1 | dives toward A, crosses empty background, B slides in |

Both start and end on their pictures, with no cut (largest frame step is part of a
steady glide) and a settled final 5 frames. Seedance on Monid lands "close but not
pixel-perfect"; these landed at least as close.

NOT yet tested: an 8 s dive, a chained architecture-A run, PRISM as a connector, 9:16,
LTX at 1080p (the preset label says 16 GB; SimpliGen's own fit estimate said
"1080p@10" on a 12 GB card). Run the Monid qualification protocol (SKILL Step 4: one
cheap clip, frame 0 vs input, last frame vs end image) before betting a build on any of
those.

## Roster - pick ONE preset for every chained clip

Preset ids drift as packs update: confirm each with `list_capabilities` (it must be
`localReady`, and its `inputs.acceptsReferenceImages.slotLabels` must read
`First frame` / `Last frame`) before a build.

| Tier | Preset id | Res (16:9) | Frames it takes | Notes |
|---|---|---|---|---|
| Draft / previz | `community--minimax-h3-pi-pack:minimax-h3-pi-i2v` at `480p` | 864x480 | first, optional last | same preset as Standard, so previz -> final stays one model |
| Standard (default) | `community--minimax-h3-pi-pack:minimax-h3-pi-i2v` at `768p (native)` | 1344x768 | first, optional last | does dives, connectors and arch-A legs; qualified above |
| Quality | `community--minimax-h3-prism-dmad-pdmd-pack:minimax-h3-prism-dmad-pdmd-i2v` at `768p (native)` | 1344x768 | first, optional last | slower (about 2x pi-H3 on the card); connector landing untested - probe first |
| Connectors only | `ltx-2.5-video-pack:ltx-2.5-fml-int8` at `720p` | 1280x704 | first AND last required | cannot make a dive or a leg (needs two frames); pairing it with LTX 2.5 I2V dives (`ltx-2.5-video-pack:ltx-2.5-i2v-int8`, `image` input) is an untested mix |

Above 768p H3 needs 16 GB (928p) or 24 GB (1088p). On a 12 GB card the chain is
768p, not 1080p: encode what ffprobe reports, never upscale (SKILL Step 6).

Durations: H3 takes 5-15 s, LTX 2.5 takes 3-20 s, so the skill's 8 s dives and 5 s
connectors fit as-is. H3 returns a few frames over the request (124 for 5 s).

## Calls

1. `get_status`: `engineRunning` must be true. If `localOnly` is true that is fine -
   every call here is `backend: "local"`.
2. Stills: `generate` with `presetId: "community--qwen-image-21-pack:qwen-image-21"`,
   `mediaType: "image"`, `backend: "local"`, `options: {aspectRatio: "16:9", seed: <one
   seed for every still>}`. Use `16:9`, not the skill's 3:2: the video presets offer no
   3:2, and a 16:9 still is exactly the 768p frame (1344x768), so the start frame is
   neither cropped nor stretched. About 1-1.5 min per still. The mobile chain keeps
these stills and builds its portrait canvases as pipeline.md §6b says (1080x1920 is
exact 9:16, so it maps onto H3's 768x1344 portrait frame); its clips use
`aspectRatio: "9:16"`.
3. Every frame the chain needs (stills, extracted first/last frames) goes through
   `upload_file` (absolute path) -> a handle. Handles go in `referenceImages`, in slot
   order: `[first]` for a dive or leg, `[first, last]` for a connector.
4. Video: `generate` with the roster preset, `mediaType: "video"`, `backend: "local"`,
   `referenceImages`, `options: {aspectRatio: "16:9", resolution: "768p (native)",
   durationSeconds: 8 | 5, seed}` (`"720p"` on LTX).
5. `wait_for_result` (jobId, `timeoutSeconds` 1200) -> `resultPath`. Copy that file at
   once to the pipeline's name in `$WORK` (`still_<name>.png`, `dive_<name>.mp4`,
   `conn_<i>.mp4`, or the leg names) so pipeline.md §3/§5/§6b run unchanged. Pass
   `project` on `generate` to keep the build in its own SimpliGen gallery.

SimpliGen hands its engine ONE job at a time. Queue all N dives in one turn (they run in
order), then wait on each jobId; never read an empty engine queue between two jobs as
"the batch is done". Architecture A legs are sequential anyway (each needs the last
leg's frame).

## Prompts

Read `get_prompt_guide` for the chosen preset once per build. The prompts.md templates
supply the content; each family wants it in its own shape.

**H3 (pi-H3, PRISM)** - the brief format, with a fixed first line naming the frame
anchors, then a blank line, then three fields:

Dive or architecture-A leg (one frame):

```
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.

integrated_multimodal_description: [Shot 1] <style tail>, one continuous take with no cuts. <the prompts.md dive or leg text, camera move with amplitude and speed>.
overall_soundscape: <one or two quiet sounds the scene holds>.
non_diegetic_music: None.
```

Connector (two frames; `5.00` = the requested duration, two decimals):

```
How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot 1) aligns with the 5.00-second mark of the target video.

integrated_multimodal_description: [Shot 1] <style tail>, one continuous take with no cuts. It opens on <scene i> as in <Picture 1>. The camera pulls back and rises with medium amplitude at slow speed until the whole <scene i> island is small below: <its exterior as still i shows it - the building, the props around it, and only the people who work there>. It then glides forward across the empty background, the <scene i> island drifting out of frame, as a second, separate floating island, <scene i+1>, slides into view, and descends gently until it sits exactly as in <Picture 2>, where the camera settles and holds. <palette>, smooth graceful slow motion with subtle parallax.
overall_soundscape: <one or two quiet sounds>.
non_diegetic_music: None.
```

Both first lines are fixed wording from H3's training format (keep the em dash); only
the duration changes. Name only what the frame holds: H3 draws anything the brief
mentions, sounds included.

**LTX 2.5** - one present-tense paragraph, no labels or `[Shot]` markers, and no `|`
character (SimpliGen splits LTX 2.5 prompts on it): the shot, the two scenes in order,
the one continuous camera move, then the sound. The prompts.md connector text reads
almost as-is.

## Gotchas

- **Audio is always generated** (both families). `-an` in the encode (pipeline.md §5)
  already drops it.
- **LTX output is a centre crop** of a 1344x768 still at 1280x704. When you compare its
  frames with a still, crop the still the same way; squashing it doubles the error.
- **LTX FML refuses one frame** - it needs a first AND a last picture, so it cannot
  render dives or legs.
- **Frame 0 does not match the start picture** on H3: check the alignment line is the
  first line of the prompt, followed by one blank line (untested without it; it is
  the format's frame-anchor marker).
- **A connector still pops**: same law as every backend - its two pictures must be the
  ACTUAL extracted frames of the neighbouring dives (SKILL Step 5), not the stills.
- **The outgoing scene turns into the next one mid-connector.** A connector starts on
  the dive's last frame, a close-up, so H3 has never seen scene i from outside and
  builds its exterior from Picture 2. Measured 2026-12-06 (Terra Roast test, pi-H3
  768p): roastery -> cafe pulled back to a roastery with the cafe's striped awning and
  tables on seed 4242 and again on seed 7319, so a re-roll does not fix it. Describing
  the roastery's exterior from its still (brick building, chimney, bean sacks, cart,
  only the roaster working there) on the same seed 7319 gave the right building and a
  clean cafe arrival, with the seams unchanged (28.0 / 32.5 dB). Always fill the
  exterior slot in the connector template from still i.
