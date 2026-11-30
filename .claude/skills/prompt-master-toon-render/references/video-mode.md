# Video mode: playblast or animation video → stylized 3D video prompt

Read this when the layout is a video instead of a still: a playblast, viewport capture, animatic, grey clay animation or an earlier render (.mov, .mp4). The output is one YAML video prompt for a video model that takes a reference video plus reference images (video-to-video or reference-to-video). Every hard rule in SKILL.md still applies, except rule 11: the YAML follows the 動態提示詞 cap of 3,000 characters instead of 4,500.

## 1. The format comes from 動態提示詞

The YAML is written the way the sibling skill prompt-master-video-continuity (動態提示詞) writes it. Before writing, read its `SKILL.md`, its `references/single-take-schema.md` and the Audio Trigger Mechanism section of its `references/output-schema.md` (in this library: `../prompt-master-video-continuity/`).

- Use its Single-Take (一鏡到底) mode, because one playblast is one shot. Switch to Multi-Shot only when the video itself contains cuts, with one `shots` entry per cut.
- Keep its rules: the whole YAML in English except user-supplied dialogue, telegraphic fragments, `subject_profile.visual_lock` echoed at the start of `action_prompt`, non-verbal audio by default, dialogue only when the user supplies it (copied verbatim), `bgm: "(none)"` unless the user names music, and a total of 3,000 characters or fewer, counted before delivery.

## 2. Read the video

Looking at the video is analysis, not generation. Extract frames with whatever is available: ffprobe and ffmpeg, the ffmpeg binary bundled with the imageio-ffmpeg Python package, or OpenCV.

1. Probe the duration, fps and resolution, and check for an audio track. Read the HUD for the camera name and frame range.
2. Extract a frame about every 0.4 s and lay them out as a contact sheet. Then extract every 2–4 frames around fast action (a flinch, something whipping through the frame) so no beat is missed.
3. Write a beat list with timecodes in seconds. For each beat, note the camera (framing, height, angle, drift, shake, pan or orbit), each character's gesture and exact expression, and anything that enters, leaves or moves. Put the beat boundaries on visible changes, not on even splits: 3 beats for a take of 8 s or less, otherwise 4–5. When the legs are cropped out, read the locomotion (standing, walking, running) from the body bob, the background parallax and the storyboard or colorscript, and write it into every beat. A gesture played while running stays mid-stride: write "still running" in each beat and "never slows or stops" in `action_prompt`, so the model doesn't plant the character when the gestures change.
4. Read the viewport placeholders against the shot's storyboard panel or colorscript, if the user has one, before you decide what they are. A black untextured mass, a flat green lump or a grey void can be unloaded set dressing (the forest's trees) as easily as terrain or sky, so don't guess from the silhouette alone; if no panel settles it, say how you read it and ask. Viewport tree proxies often show bare branches because the leaves aren't loaded: give them foliage unless the panel shows dead trees. Flat proxy colors and proxy textures carry no design. Drop the HUD text, frame counters and safe-frame lines.
5. You can't hear the audio track. If you can compute a loudness envelope, report what it seems to hold (silence, an ambient bed, a loud burst at 2.6 s), and ask the user for any spoken lines instead of guessing them.

## 3. What the video locks

- **Video 1 decides motion, camera and timing**: the camera path, framing and crop; every pose, gesture and expression with its timing; every prop and how it moves; and the terrain silhouettes. Write "match Video 1's camera move, timing, poses and expressions exactly; same duration, no cut, no speed change".
- **The references decide design** (rule 1): "design only, never pose". A playblast's proxy texture loses to the reference. If the playblast shows a clean texture but the reference is the dirty (髒) version, follow the reference.
- **The style reference decides the look** (rule 3), and its look is also written out in words. A reference that the user labels for one purpose only (for example 僅參考植物, plants only) is cited for that purpose only.
- Write "Video 1 is a motion and camera reference only; do not copy its viewport shading, grey background, black untextured surfaces or overlay text".

## 4. YAML template

The single-take schema, with these field contents:

```yaml
project_meta:
  summary: "V2V render: one unbroken {{N}}s take, zero cuts—re-render Video 1's animation as finished stylized 3D, {{setting}}."
  art_style: "{{look: default soft stylized 3D, or the style reference in words}}; {{lighting, compressed}}; {{grade}}; no outlines."
  bgm: "(none)"
subject_profile:
  visual_lock: >
    {{Keyword-stacked design from the references: only the parts in frame, accessories stated and ruled out (rule 6)}}.
single_take:
  type: "Video-to-Video Render | {{rig read from Video 1}} | {{N}}s | Zero Cuts"
  action_prompt: >
    {{visual_lock}} features. Video 1 = motion, camera, timing and framing only; Images 1–{{k}} = design only, never pose; Image {{s}} = style only. {{Environment dressed on Video 1's silhouettes}}. Match Video 1 exactly; continuous time, no cut, no dissolve.
  camera_flow:
    - beat: "0-{{t1}}s | {{mark}} · {{cam}}"
      camera: "{{as in Video 1}}"
      action: "{{gesture and exact expression, as in Video 1}}"
      sfx: "[{{Type}}] {{non-verbal sound}}"
    # contiguous timecodes ending at the video's real duration; the last action ends with "Final frame: …" taken from Video 1's last frame
  audio_prompt: "[Ambience] {{continuous bed}}."
  render_lock: "{{framing lock; anti-realism (rule 4); clean skin (rule 8); text rule (rule 7); no flicker or morphing}}"
```

- **Numbering**: Video 1 is the layout, so the reference images start at Image 1 and the style reference stays last.
- **Duration** comes from the video, never the single-take schema's 15 s default.
- **`render_lock`** is the one field this mode adds. It carries the 三渲二 rules the schema has no slot for.

## 5. Output

Use the same headings as the image mode:

- **構思解析**: what the video is (duration, fps, camera), the beat list with timecodes, what each placeholder was read as, what was locked and what was dropped, and which look and lighting you used.
- **最終提示詞**: one ```yaml block.
- **負面提示詞**: one ```text block: SKILL.md's base list edited for this shot, plus motion faults (`flicker, temporal inconsistency, morphing, identity drift, extra limbs, camera cut, speed change, frozen frames, viewport shading, grey background, HUD text`).
- **使用時注意**: the YAML's character count (3,000 or fewer); the upload order (Video 1, then the references, style reference last), plus a note that tools with tag syntax want them renamed (@Video1, @Image1 …); what the audio track seemed to hold and that you couldn't hear it; and one or two fixes to try if a known risk shows up (identity drift: put the clearest front-view reference first; a model that caps the duration: trim Video 1 rather than speeding it up).
