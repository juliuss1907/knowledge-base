---
type: post
title: "How to build a motion studio that makes millions of views with GPT-6.3 Astra (Full Course)"
url: https://x.com/Y0urDumble/status/2132163749146476565
author: "Dumble (@Y0urDumble)"
date_published: 2026-12-13
date_ingested: 2026-12-18
status: processed
compiled_at: 2026-12-19
compiled_to: "[[src_motion-studio-millions-views-gpt63-astra]]"
source: x.com
---

# How to build a motion studio that makes millions of views with GPT-6.3 Astra (Full Course)

- Post type: X Article
- Author: Dumble (@Y0urDumble)
- Published: 2026-12-13
- Engagement at ingest: 77 likes, 5 reposts, 4 replies, 157 bookmarks, 135,981 views
- Content: 93 blocks, 4 figures, 5 embedded tweets, 10 code blocks

## Post text

https://t.co/mckFhYGyTZ

## Article

The video OpenAI used to launch GPT-6.3 Astra was made by GPT-6.3 Astra. Almost all of it came out of one Codex thread: Python animating the interface, Blender for the 3D shots, the music picked by the model listening to tracks.

One night the director sent it five messages in eight minutes, gave it 6.5 hours and went to bed. Five and a half hours later both cuts were ready, with every change done. On time.

> **EMBEDDED TWEET** — [@OpenAI](https://x.com/i/status/2131466959531442389) · Fri Dec 11 19:11:38 +0000 2026 · 92906 likes
>
> GPT-6.3 Astra can build things end to end that no model could before.
> 
> Including this video.
> 
> It sets the frontier across coding, visual design, and professional work—and is a better collaborator along the way.
> 
> Rolling out today, with 3x more usage for Plus, Pro, and Business vs GPT-6.2 Astra on the same plan.
> 
> https://t.co/hnpAM1PBeR

That's not a demo trick. It's a workflow, and Dominik Kundel from OpenAI's DevX team, who directed the video, wrote down how it worked. Every model before this one animated blind. Astra watches its own renders, hears its own sound and keeps going for hours.

In this course I turn that run into a studio you can set up tonight:

- the 3 things that changed for motion work, from OpenAI's own docs

- the "motion library" trick that made the launch video possible

- how to write a brief Astra can run for 6 hours without you

- the dailies prompt that caught a 24 fps stutter inside a 60 fps video

- music picked and timed by ear, not by guess

- 9 copy-paste prompts and your first night plan

Bookmark it, you'll need it the first time you hit render.

## 01. What changed for motion designers

Three things, all from OpenAI's launch post and developer guide:

It sees motion. Astra reads video natively, inspects different parts at different frame rates, and can revisit a few seconds of an hour-long video at a higher frame rate. Higgsfield reported it caught a camera moving past a product label faster than viewers can read it. That's a note a senior motion director gives.

It hears. Audio goes in as tokens, no transcript. It picks up tone, background sound, hits and beats. In OpenAI's demo it rebuilt a tennis ball's 3D path from the sound of the racket hits and the ball's motion.

It doesn't stop. Persistent mode (the ∞ in the model picker) gives one request far more time than max effort. In the API it's a beta with up to 24 hours per request. OpenAI's own line: for an animation, Astra can build a custom renderer and fine-tune the lighting until it looks perfect.

And one sentence in the developer guide that is basically this whole course:

> If the model can inspect rendered frames, have it check motion between frames, such as keeping a foot planted until the next step.

What Astra is NOT: a video generator. It doesn't paint pixels. It writes code that drives a renderer (Blender, WebGL, HyperFrames, C++ from scratch) and then judges what came out. That's exactly why it fits motion design: everything stays editable.

Price in the API: $8 per 1M input, $40 per 1M output, same as GPT-6.2 Astra. Persistent mode uses substantially more tokens, so spend it on shots, not title cards.

![image 2132145861517832192](https://pbs.twimg.com/media/HZbnXU0W8AAwL45.jpg)

## 02. Build a motion library first

This is the part of Kundel's breakdown most people will skip, and it's the one that matters.

His "motion library" was a handful of HyperFrames components he'd collected since GPT-6 Astra. Almost all of them were made the same way: give the model an existing motion video and ask it to break it down into scene components.

His words: it's a lot easier to show Codex how you've animated a cursor before than to describe how you want a cursor to move.

So before any project, build yours. HyperFrames is open source: [https://github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

Prompt 1 · Reference → component

```python
Watch this reference: [attach clip]. Don't copy the design, copy the motion.
 
Break it into reusable scene components (cursor move, card reveal, zoom-out,
counter tick, text pop). For each one write a HyperFrames component with
props for duration, easing and delay, and a 3-second test render.
 
Watch each test render next to the matching moment in the reference.
Fix timing and easing until they feel the same. Save everything to
/motion-library with a README: component, when to use it, a GIF.
```

Do this with 5–10 clips you love. That folder is your taste, written down in code.

## 03. The concept pass: let it pitch

Kundel gave Astra a rough concept and pointed it at the Slack channels where people were sharing demos. Astra came back with 14 ideas in 18 minutes, including the hook of the final video: turn a rainy car shot into a racing game, "Keep the rain."

He then used Annotations: selected four ideas in the reply, left comments on them, and only then asked for the video.

Prompt 2 · Concept

```python
I'm making a [length]-second [type] video for [audience].
Rough concept: [3–5 sentences, opening shot to final frame].
 
Go through [folder / links / channel] and find material that fits.
Pitch 10 ideas: for each, the shot, why it fits, and how it connects
to the shot before it. Transitions between ideas matter more than
the ideas themselves. Don't build anything yet.
```

Previous models struggled to tie scenes together. Kundel's note: Astra kept finding connections on its own. In the first cut the little dot that shows Codex is working turned into the decimal point in "6.3".

## 04. The first cut

After the annotations, he gave it the app, its source code and the motion library, and asked for an engaging sizzle-style video built on that library.

The first cut: 52 seconds, already with sound effects, shared with the team 23 minutes later. 30M tokens, 40M including research, all in Persistent mode.

Prompt 3 · First cut

```python
Make the first cut. Use /motion-library as the reference for how
things move. Keep the real UI accurate but only rebuild the parts
the shot needs.
 
Concept: [paste]. Ideas to use: [the ones you annotated].
Length: [N] s at 60 fps. Add sound effects for every visible event:
clicks, whooshes, pops, impacts.
 
Before you show me anything, watch the whole cut with sound and fix
what feels off. Then send the cut plus a list of what you changed.
```

## 05. The night shift: time budgets and deadlines

Persistent mode is time aware. That's the feature motion people should care about most, because rendering is slow and the model can plan around a deadline.

Kundel's habit: fire off all feedback before clocking out, give a total time, allow subagents. His exact wrap-up line:

```python
You can use subagents to divide and conquer. In total for all things you have 6.5h
```

Five and a half hours in, both cuts were ready.

![image 2132143927180357632](https://pbs.twimg.com/media/HZblmu2XcAAvEdj.jpg)

The extreme version is his forest drive. One prompt, Persistent, a 6-hour budget, and a renderer written from scratch:

> **EMBEDDED TWEET** — [@dkundel](https://x.com/i/status/2131537806073684464) · Fri Dec 11 23:53:09 +0000 2026 · 1454 likes
>
> This was a single prompt with GPT-6.3 Astra on Persistent and a 6h budget. The entire renderer is built from scratch.
> 
> 👇 Full prompt 👇
> 
> Can you render a 40 second clip of driving through a sparse forest it was shot from the inside of a car from the POV of the driver. The sun is low at sunset from the left side. The scene should be photorealistic and cinematic with proper reflects and light artifacts created by the anamorphic lens. Make the scenery as awe inspiring as possible. Create your own custom renderer in C++ or Rust to render on GPUs. Work on this for 6h to get the best possible result you can achieve.

Look how little that prompt says: scene, camera, light, lens, "create your own custom renderer in C++ or Rust", and "work on this for 6h". In the replies he says it wrote C++ and output 4K 4:2:2 ProRes plus compressed versions.

When the check is taste, the time budget is the instruction.

Prompt 4 · Overnight brief

```python
Notes for tonight, apply all of them:
1. [shot 02] [note]
2. [shot 05] [note]
3. [music] [note]
 
Keep everything that already works. Re-render only what these notes touch.
You can use subagents to split the work.
Total time: [N] h. Everything ready for review by [07:00].
If something blocks one note, finish the rest and tell me exactly what
you couldn't do and why.
```

The last two lines come straight from OpenAI's guide: finish the parts you can, explain the part you can't.

## 06. Steer, don't restart

The old habit: wait for the render, then correct. With renders that take an hour, that habit costs you the night.

Kundel steered from his phone through Codex remote with voice dictation while running errands, mid-run, no queue. One steer, 45 minutes into a night run: use ImageGen to make a realistic reference for the robot arm scene, and consider a more realistic depth of field. Astra made the reference, went back into Blender to match the window light, and put the focus about a centimeter behind the "1 kg" engraving on the weight.

Prompt 5 · Steer mid-run

```python
Steer, don't restart. Keep the original goal and all finished shots.
New note for [shot]: [note].
If you need a reference, make one with ImageGen first, then match it.
Re-render only what this changes. Deadline unchanged.
```

For precise notes he hooked the thread to an internal video review tool with timestamped comments and circles. You don't need the tool: timecodes in plain text work.

## 07. Dailies: make it watch its own work

![image 2132144571303751681](https://pbs.twimg.com/media/HZbmMOZWcAEwMmI.jpg)

The line from Kundel's breakdown every motion designer should tape to the monitor:

> Every individual frame of an animation can look great, and the whole thing can still feel off.

Astra watched the piano scene and caught a stutter nobody would see in a still: the hands were animated at 24 frames per second inside a 60 fps video. It fixed it before the cut reached him.

Thomas Ricouard from the Codex team showed the same thing on day one, a Blender reconstruction of London's Crystal Palace, with video and audio understanding used for the animation:

> **EMBEDDED TWEET** — [@Dimillian](https://x.com/i/status/2131468152685121921) · Fri Dec 11 19:16:23 +0000 2026 · 7145 likes
>
> Welcome to GPT-6.3 Astra! The first demo I want to show you is a reconstruction of the destroyed Crystal Palace in London. It's one of the most impressive Blender scenes I ever saw a model build and also a good demo for video and audio understanding for animations! https://t.co/gL1E3O3n9H

Prompt 6 · Dailies (Persistent)

```python
Review [shot].mp4 like a motion director. Watch it moving, with sound.
Re-check any suspicious second at a higher frame rate.
 
Find, with timecodes:
1. frame-rate mismatches: anything animated at a lower rate than the video
2. contacts: feet sliding, hands not touching, things floating or passing
through each other
3. timing: pops, dead stops, holds too short to read text
4. camera: jitter, moves faster than a label can be read
5. light: flicker between frames, blown highlights, subject darker than
the background
6. sound: hits early or late against the picture
 
Fix the worst one first, render, watch again.
Stop only when a full watch finds nothing, or a fix needs my decision.
```

## 08. Music by ear

Kundel ran music in a separate thread and @-mentioned the main one so they could talk when edits landed. Astra used Computer Use to browse the music catalog, then audio and video understanding to judge which tracks fit the pacing and the sound effects, BPM-matched them, and tuned the transition into the piano scene.

Prompt 7 · Score the cut

```python
Here's the cut: [video] and 5 candidate tracks: [files].
Listen to each against the picture. Rank them by how well the beats
fit the cuts and the energy fits each section.
 
For the winner: mark every beat and accent as a frame number at 60 fps,
retime cuts and hits to land on them, and smooth the transition into
[scene]. Then watch with sound and list anything more than 2 frames off.
```

## 09. Steal a look, not a video

Two launch-week resources worth opening:

Peter Gostev published 630 animation styles and 15 longer films made with Astra in C++, each one a study you can adapt: [https://github.com/petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles)

> **EMBEDDED TWEET** — [@petergostev](https://x.com/i/status/2131473225012134377) · Fri Dec 11 19:36:32 +0000 2026 · 484 likes
>
> Movie I created with GPT-6.3-Astra by using C++ https://t.co/xFkUshb4QH

Prompt 8 · Pick a style

```python
Clone https://github.com/petergpt/cpp-3d-styles and read the index.
I need a [N]-second animation explaining [topic] for [audience].
Pick the 3 styles that fit best and tell me why. Render a 3-second test
of each, watch them, and recommend one.
```

And research before 3D. Sharif Shameem had Astra rebuild San Francisco's Sutro Baths, which burned in 1966, by first finding the historic building plans and old photos, then building it in Blender:

> **EMBEDDED TWEET** — [@sharifshameem](https://x.com/i/status/2131470229683548483) · Fri Dec 11 19:24:38 +0000 2026 · 15448 likes
>
> 6.3 Astra recreated the original Sutro Baths in Blender.
> 
> The bathhouse was destroyed in a fire in 1966 so there's almost no footage of it. But Astra found historic building plans and hundreds of old photos to create this historically accurate scene: https://t.co/TvcNfLCjtt

Prompt 9 · Research first, then build

```python
Before you model anything, research [place / object / era]:
find plans, photos and measurements, and save them to /refs with sources.
Write a one-page brief: proportions, materials, light at [time of day].
Then build it in Blender, render 3 stills from [angles], compare them
to /refs side by side and fix what doesn't match.
```

## 10. Your first night

1. Evening, 1 hour. Prompt 1 on 5 reference clips. You now have a motion library.

1. Prompts 2 and 3. Annotate the pitch, get a first cut, watch it once yourself.

1. Before bed. Prompt 4 with every note, a time budget and a deadline. Persistent on.

1. Morning. Read the change list first, then watch. Steer with prompt 5, finish with 6 and 7.

Two honest limits. Persistent mode is in Codex and the API, and it eats limits fast when "done" isn't defined, so always give it a deadline and a checklist. And the model can tell you a shot stutters. Whether it moves people is still your call.

## My take

Astra didn't get creative. It got eyes, ears and patience.

For years "AI motion" meant generate and pray. This launch is the first time a model checked its own animation, found a stutter no still would show, and fixed it while the person who asked for it was asleep.

The edge moves from render hours to taste you can write down. Build the library. Write the notes. Give it the night.

Thanks for reading! Make sure to follow me for more useful info!

![image 2132163012744081409](https://pbs.twimg.com/media/HZb29qHWcAETr8Q.jpg)

