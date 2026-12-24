# AI Motion Graphics & 3D Scene Workflow

A workflow for making motion graphics and 3D scenes that an AI model builds in code or in 3D software such as Blender.

## Purpose

This template helps creators go from idea to finished clip without losing hours on slow, full-quality renders. Use it for titles, outros, lyric animations, and reusable 3D backgrounds.

**Use this workflow when** you need exact text, brand colors, precise timing, or a scene you can reuse across a series.

**Use a video generator instead when** you need realistic people or a single atmospheric shot. See the [Google Flow Video Prompt Template](google-flow-video-prompt-template.md).

## Workflow

### 1. Write the brief

**Type:**  
[Title, outro, lyric animation, 3D background, product scene]

**Goal:**  
[What should the viewer understand, feel, or do?]

**Platform and format:**  
[Example: YouTube Shorts, 9:16, 1080x1920, 30 fps]

**Length:**  
[Seconds]

**Exact on-screen text:**  
[Copy the text exactly as it should appear]

**Brand:**  
[Color codes, fonts, logo files]

**Audio:**  
[File name, tempo, and the timestamps the animation must hit]

**Avoid:**  
[Example: extra text, lens flares, fast flashing]

### 2. Collect references

- Gather 2-5 images or clips that you made yourself or have permission to use.
- Say what each reference is for: color, layout, movement, or lighting.
- For a real space, include several angles and at least one known measurement.

### 3. Choose the approach

| You need | Ask the model for |
| --- | --- |
| Text, logos, lyric timing | 2D animation in code, such as HTML or SVG |
| Depth, camera moves, a reusable location | A 3D scene in Blender |
| Water, rain, leaves, cloth | A 3D scene with simulation, tested first at low quality |

Check that your AI tool can run code, open the software you need, and export a video file.

### 4. Make a fast draft

- Ask for 3 still frames first: start, middle, and end.
- Approve the layout, then ask for a low-resolution draft with movement.
- Use a fast model or a low effort setting for this step.

### 5. Revise one thing at a time

Give feedback with a timestamp, the problem, and the change you want:

> At 0:03 the title appears too late. Start it at 0:02.5 and keep everything else the same.

Fix problems in this order: text, timing, layout, movement, lighting and detail.

### 6. Make the final version

- Switch to a stronger model or a higher effort setting only if the draft still falls short.
- Render at full resolution once the draft is approved.
- Save the project file, the final prompt, and the video together so you can reuse the scene.

## Copy-Paste Prompt

```text
Create a [type] for [platform].

Goal: [goal]
Format: [aspect ratio, resolution, frame rate]
Length: [seconds]
Exact on-screen text: "[text]"
Brand: [color codes, fonts, logo files]
Audio: [file and key timestamps]
References: [file name: what to use it for]
Approach: [2D animation in code / 3D scene in Blender]
Avoid: [list]

First show me 3 still frames: start, middle, and end. Wait for my approval.
Then make a low-resolution draft with movement.
Make the full-resolution version only after I approve the draft.

Deliver the video file and the editable project files.
```

## Quality Checklist

- [ ] All text is spelled correctly and readable on a phone
- [ ] Text and logos stay clear of the platform's buttons and captions
- [ ] Key moments match the audio
- [ ] Objects do not flicker, jump, or pass through each other
- [ ] Water, fabric, and plants move at a believable speed
- [ ] There is no rapid flashing
- [ ] Resolution, frame rate, and length match the brief
- [ ] You have the rights to all fonts, music, logos, and references

## Model Comparison Log

Give each model the same prompt and files. Judge the results before checking which model made which one.

| Model and setting | Time | Cost or usage | Revisions | What worked | What failed |
| --- | --- | --- | --- | --- | --- |
| [Model A] | | | | | |
| [Model B] | | | | | |

## Example

**Type:** Lyric animation  
**Goal:** Make one line of the chorus easy to remember  
**Platform and format:** YouTube Shorts, 9:16, 1080x1920, 30 fps  
**Length:** 8 seconds  
**Exact on-screen text:** "Still standing in the rain"  
**Brand:** Dark blue #0B1B33, warm white #FFF4E0, bold sans-serif font  
**Audio:** chorus.mp3, with "standing" at 0:02 and "rain" at 0:04  
**Approach:** 3D street scene in Blender with light rain and a slow push-in  
**Avoid:** People, neon signs, extra text

First draft feedback:

> At 0:04 the rain hides the last word. Reduce the rain behind the text and keep the camera movement the same.

## Notes and Limitations

- Slower and more expensive models do not always give a better result. Compare them on your own work.
- Simulated scenes can look realistic without being physically accurate. Do not use them for measurements, safety, or construction decisions.
- Render times and usage limits vary by tool and plan. Check them before promising a deadline.
- Follow each platform's rules for labeling AI-generated content.
