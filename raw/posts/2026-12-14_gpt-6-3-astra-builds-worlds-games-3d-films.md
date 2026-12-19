---
type: post
title: "GPT-6.3 Astra Builds Worlds Now: Games, 3D and Films (Full Course)"
url: https://x.com/woodxbt/status/2132507125611893195
author: "wood (@woodxbt)"
date_published: 2026-12-14
date_ingested: 2026-12-18
status: processed
compiled_at: 2026-12-19
compiled_to: "[[src_gpt-6-3-astra-builds-worlds-games-3d-films]]"
source: x.com
---

# GPT-6.3 Astra Builds Worlds Now: Games, 3D and Films (Full Course)

- Post type: X Article
- Author: wood (@woodxbt)
- Published: 2026-12-14
- Engagement at ingest: 84 likes, 7 reposts, 1 reply, 174 bookmarks, 155,548 views
- Content: 233 blocks, 10 figures, 4 embedded tweets, 29 code blocks

## Post text

GPT-6.3 Astra builds games, 3D and films now, and most people prompt it like a chatbot

- naming tools makes it worse
- low effort is weaker than 6.2

i wrote the full course, every prompt included ↓ https://t.co/JUtV4S91fe

## Article

OpenAI shipped GPT-6.3 Astra on Dec 11. The posts that took over that week were not benchmark charts. They were worlds.

A cinematic short made in 12 hours with Unreal, fal and Blender: 11.6M views. A destruction game one-shotted from a single prompt: 7.3M. A Spider-Verse style swinging game: 4.2M. Sutro Baths, torn down in 1966, rebuilt from old plans and photos. A 24 km drive from an alpine lake to the Italian coast. And OpenAI's own launch film, directed inside one Codex thread.

> **EMBEDDED TWEET** — [@OpenAI](https://x.com/i/status/2131466959531442389) · Fri Dec 11 19:11:38 +0000 2026 · 92903 likes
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

> **EMBEDDED TWEET** — [@xikhar](https://x.com/i/status/2131710174582960467) · Sat Dec 12 11:18:05 +0000 2026 · 43981 likes
>
> GPT 6.3 Astra. 12 hours of work.
> 
> Unreal × fal × Blender
> 
> Something ends. Something begins.
> 
> Early preview: https://t.co/bLdOmkIUti

This is the full course for building worlds with Astra: games, 3D scenes, buildings and films. The setup, the brief that works, the loop that makes it check its own work, the overnight run, the real costs, and the prompts. It draws on what the people at the top of launch week actually did, and on what the OpenAI team who made the launch film shared about their process.

# If you only read this far:

1. Codex 0.177.3+ ships Astra as the default. Start every build on medium effort. It ties 6.2 on max for about a quarter of the price.

1. Persistent mode is the world builder. One turn can run up to 24 hours. Turn it on with /goal or the infinity button.

1. Describe the feel, not the tools. How the car handles, how the camera lags, how the light falls. Astra picks the stack.

1. Write a five-line brief: STORY, FEEL, LOOK, LIMITS, CHECK.

1. Make it watch its own work. It can take video and audio as input. Record, watch, list flaws, fix, repeat.

1. Keep the source of truth in code. One bpy script per model, one seed, nothing random inside the frame loop.

1. Give it budgets: fps, triangles, megabytes, minutes of runtime.

1. Sleep on it safely. New worktree, no secrets, a time budget in the prompt.

1. Watch the 272K line. One token over and the whole request costs about twice as much.

1. Ten copy-paste prompts are at the end.

![image 2132472984728145920](https://pbs.twimg.com/media/HZgQ4ZvWkAAipyu.jpg)

---

# What changed for visual work

Four things matter if you make games, 3D or film.

It sees and hears. Astra takes video and audio as input, not only images. In Codex it can record its own game, watch the clip and catch an impact sound that lands late. In the API, video goes through a video_read tool that reads frames together, so a clip costs fewer tokens than a pile of screenshots.

It works for hours. Persistent mode keeps one turn going for up to 24 hours. It builds, renders, looks, fixes and waits between checks without spending tokens while it rests. OpenAI reports the same idea on hard problems: kernel generation went from 60.8% to 76.5%, open math from 67.3% to 78.5%.

It has taste. OpenAI ran 855 website prompts past human raters, who preferred 6.3 over 6.2 nearly four times out of five. It took first place on the WebDev Arena at 1,829.

It is cheaper at the same level. On Terminal-Bench 4.1, 6.3 on medium scores 62.4% for $1.31 a task. That is exactly what 6.2 scored on max, for $4.91.

Two more facts for heavy users. Usage on Plus, Pro and Business is 3x what 6.2 allowed, and Tibo from the Codex team confirmed on Dec 13 that it is permanent. And Pro mode and Ultrafast are gone. Effort is now low, medium, high, xhigh, max, plus Persistent.

---

# Setup in 10 minutes

![image 2132473343945175041](https://pbs.twimg.com/media/HZgRNT7XcAEMP1G.jpg)

Codex is where world building happens: it has the shell, Blender, the browser and the time. Update it first. Version 0.177.3 made Astra the default model.

```
# Codex CLI. Astra needs 0.177.1 or newer
npm install -g @openai/codex@latest
codex --version

# inside Codex
/model             # pick gpt-6.3-astra, effort medium
/status            # context used and rate limits
/plan              # agree on the plan first when "done" is fuzzy
/goal <request>    # starts a Persistent run (/persistent does the same)
/side              # a side chat for experiments, the main run keeps going
```

In the desktop app, Persistent mode is off by default. Turn it on in Settings > General and an infinity button appears next to the reasoning slider. While it is on, effort is fixed.

Three habits for long runs:

- Enter steers, Tab queues. Enter sends a note into the running turn. Tab holds it for the next one. In the desktop app this is Settings > General > Follow-up behavior.

- Steer from your phone. ChatGPT desktop app > Settings > Connections > "Control this Mac or PC", then scan the QR code. It now works with Windows hosts too.

- Keep the machine awake. A laptop that sleeps at 3 am ends your render.

```
# ~/.codex/config.toml
model = "gpt-6.3-astra"
model_reasoning_effort = "medium"
model_context_window = 272000     # stay under the 272K price line

[features]
prevent_idle_sleep = true         # experimental: keeps the machine awake during a turn

# ~/.codex/deep.config.toml  (run with: codex -p deep)
model_reasoning_effort = "xhigh"
```

Moving an old project from 6.2? Run the migration skill in Codex:

```
$openai-docs migrate this project to gpt-6.3-astra
```

Two skills worth adding for visual work. HyperFrames writes video as HTML and renders it with headless Chrome. TasteSkill gives the agent art direction and a browser check for pages. Start a new Codex session after installing.

```
# HyperFrames (HeyGen, Apache 2.0)
codex plugin marketplace add heygen-com/hyperframes
codex plugin add hyperframes@hyperframes

# TasteSkill (Leon Lin, MIT)
codex plugin marketplace add Leonxlnx/taste-skill
codex plugin add taste-skill@taste-skill
```

## Which effort for which job

![image 2132473945903251456](https://pbs.twimg.com/media/HZgRwWZWwAA0Cca.jpg)

- Medium is the default for builds. It ties 6.2 on max, faster and cheaper.

- High for shaders, physics and bugs that survived two attempts.

- xhigh for large refactors across many files.

- Max for the one-shot hardest task: 67.3% on Terminal-Bench 4.1 for $4.40.

- Persistent for anything that needs many look-and-fix passes: a world, a film, a game you want playtested.

- Skip low for builds. 6.3 on low scores 49.7%, below 6.2 on low at 51.8%.

Persistent is not about speed. In OpenAI's own example the same animation took about 7 minutes on Ultra and about 25 minutes in Persistent. The extra time goes into rendering it again and fixing what it saw.

---

## AGENTS.md for a world repo

OpenAI's migration guide says it plainly: try removing broad instructions about formatting, coding style and frontend design. Old AGENTS.md files were written for weaker models. With Astra they mostly get in the way.

Delete:

- Style essays ("use clean, modern design", "prefer functional code").

- "End every answer with a summary and next steps."

- "Ask before every change." It kills long runs.

- Long bullet lists of rules it already follows.

Keep, because it cannot see these:

- Where the source of truth lives and what is generated.

- Budgets: fps, triangles, megabytes, render time.

- How to run, render and check the project.

- Secrets, formats and folders it must not touch.

```
# AGENTS.md  (game / 3D / film repo)

## What this is
Browser driving game. three.js + Vite. All art is built in Blender by scripts in art/.

## Source of truth
- art/*.py builds every model. Never hand-edit exported .glb files.
- All randomness comes from SEED in src/config.ts. Nothing random inside the frame loop.

## Budgets
- 60 fps on a 2022 laptop at 1080p. Under 200K triangles on screen.
- Every model under 5 MB. Whole build under 60 MB.

## How to check
- npm test, then npm run check:visual (Playwright screenshots at 1440 and 390 px wide).
- For motion: record 20 s, watch it, list flaws with timestamps, fix the worst first.

## Working style
- If a request looks wrong for the goal, say so before building it.
- If something blocks you, finish every part that is not blocked, then report.
- Post a one-line progress note about every 60 seconds.
```

The last three lines follow the working style OpenAI wrote into the Codex system prompt for Astra: push back, keep going around blockers, report often. On long visual runs they are the difference between a finished film at 7 am and a question waiting since 1 am.

---

# The five-line world brief

![image 2132474273096749056](https://pbs.twimg.com/media/HZgSDZSXUAA7fY2.jpg)

Most bad Astra worlds come from prompts that list tools: "use three.js, add bloom, use a PBR material". Astra already knows the tools. What it cannot guess is what you want it to feel like.

OpenAI's prompt guide says the same about animation. Describe how the motion behaves. WebGL and Blender are examples, not requirements. Keep a planted foot planted. Avoid "flat 2D warping or morphing of ImageGen-generated images".

So every build here starts from five lines:

```
STORY   A 24 km drive from an alpine lake to the coast at sunset. Six regions, one road.
FEEL    The car is heavy, the steering is light. The camera lags half a beat behind.
        Tunnels feel loud and close. The coast opens up all at once.
LOOK    Golden hour, warm stone, long shadows. Reference: refs/coast.jpg. No outlines.
LIMITS  three.js, one repo, no downloaded models or textures.
        60 fps on a laptop at 1080p. Under 200K triangles on screen.
CHECK   Drive the whole road with Playwright and record 20 s per region.
        Watch each clip, list the 5 worst flaws with timestamps, fix them, record again.
        Done when two watches in a row find nothing new.
        Tell me what you could not check.
```

Three rules make the brief work:

- One reference, numbered if you have several. Say how they relate: "1 for light, 2 for the road, 3 for the town".

- Say what you are unsure about. "I don't know if the coast should be a reveal or a slow build. Try both and show me." It will.

- Let it push back. If a 24 km road will not hold 60 fps, you want to hear that at minute 5, not hour 9.

---

# Games: the loop that ships

![image 2132474451493093376](https://pbs.twimg.com/media/HZgSNx3XgAATQpJ.jpg)

Matt Shumer's destruction game went out after one prompt, and it plays on a phone.

> **EMBEDDED TWEET** — [@mattshumer_](https://x.com/i/status/2131474253505573013) · Fri Dec 11 19:40:37 +0000 2026 · 17752 likes
>
> GPT-6.3 Astra one-shotted this jaw-dropping destruction game.
> 
> It's fucking unreal. Watch this video.
> 
> You have to try it: https://t.co/zSXTJEiG88 https://t.co/NH0MKJ1XMK

Jake's Spider-Verse style swinging game took longer: a 2.5D open world in a painted city at sunset.

> **EMBEDDED TWEET** — [@earthtojake](https://x.com/i/status/2131870709098107222) · Sat Dec 12 21:55:59 +0000 2026 · 5642 likes
>
> Spiderman was my fav game as a kid, swinging through the streets of New York was so addictive
> 
> I also love the 2.5D painterly animation style of the new "Into the Spiderverse" movies
> 
> So I asked Astra 6.3 to cook up a spiderman game in the style of those movies
> 
> And it's awesome https://t.co/orqTwTyLze

Both follow the same loop: brief, build, play, watch, fix, ship. The new part is "play" and "watch". Astra drives the game with Playwright, records it, then watches the recording like a tester would.

```
Build the game in BRIEF.md as a three.js + Vite project.
Start with one playable minute: the car, the first region, the camera.
Then write tests/play.mjs with Playwright:
- launch the game, hold W for 10 s, take the first three corners,
  then hit the wall on purpose
- record a 20 s video, save screenshots at 0, 5, 10 and 15 s
Watch the video. Report frame drops, the car clipping into the road,
the camera going inside walls, and any HUD text unreadable at 390 px wide.
Fix the worst issue and play again. Repeat until one full run is clean.
Only then build the next region.
```

Leon Lin's Strada shows what this loop looks like after 48 hours of Persistent mode, by his own account. The repo has a 24 km road, three cars, 26 Blender scenes and 42 Python art generators. It also has about 70 tool scripts, and 26 of them are check-* verifiers, one per region or feature: tunnels, bridges, cockpit, audio. That is what a long autonomous run leaves behind when you ask it to prove every part.

OpenAI published the same pattern in its guide to building games with Astra. Their space game, Void Explorer, has 2,048 star systems and 10,000+ planets. The numbers from its profiling passes are worth stealing as targets:

- Draw calls cut from 119 to 77.

- A distant planet stand-in cut from 51,200 triangles to 7,040.

- Terrain buffers cut from about 35 MB to 15 MB.

- About 4 ms of main-thread terrain work per frame.

Give it budgets like these up front and it will measure itself against them. When it is ready, deploy from the same thread:

```
Use @Sites to deploy this game and give me a link.
```

Two more Strada tricks. npm run portable packs the whole game, music included, into one offline HTML file. And the trailer is captured from the live game with fixed-time simulation, so every frame is the real build.

---

# Buildings and 3D worlds

![image 2132475660517941248](https://pbs.twimg.com/media/HZgTUJ1WoAAMFpB.jpg)

The best 3D posts of launch week started with research, not modeling. Sharif Shameem asked for the Sutro Baths, a bathhouse that burned down in 1966 and left almost no footage. Astra found the historic building plans and hundreds of old photos, then built the scene in Blender.

Work like an architect:

1. Research. Plans, photos, real sizes. Ask for a SOURCES.md that splits what it found from what it guessed.

1. Script. One bpy file per model, kept in Git. The script is the source of truth, the .blend file is output.

1. Render. Stills from four corners and one at eye level.

1. Compare. Put each still next to the closest reference. List what is wrong: proportions, rhythm of arches, window count, light.

1. Export. glTF into three.js when it needs to be walkable.

Leon Lin's Roma is this method at full scale: a 40-second flight through the Colosseum on the day of a procession. No downloaded models, no AI-generated images. The repo builds 2,660 buildings, 26,947 seated spectators and 1,433 trees from about 75 small Python builders, then renders 1,600 frames in Cycles at 40 fps.

The whole city rebuilds from one headless command, which is exactly what lets Astra iterate without you:

```
blender -b --factory-startup --python-exit-code 1 -P src/build.py -- city sails royal people film
```

Steal two things from it. --python-exit-code 1 makes a broken script fail loudly instead of saving a half-built scene. And separate builders mean Astra can fix the sails without touching the crowd.

Light is the hardest part to describe in words. The OpenAI team that made the launch film used image generation as a lighting reference: make a still of the mood, then ask Astra to match its light and depth of field in 3D. In Codex the [$imagegen](https://x.com/search?q=%24imagegen) skill runs gpt-image-2. Use it for reference frames, never as textures you then warp.

```
Rebuild the Crystal Palace as it stood in 1851. Research first: find plans, photos
and sizes, and write SOURCES.md with what you found and what you had to guess.
Model it in Blender with one script, build/palace.py. No downloaded models or textures.
Render stills from the four corners and one inside at eye level.
Compare each still with the closest old picture and list what is wrong:
proportions, bay rhythm, roof line, light. Fix and render again.
Then export a glTF under 20 MB and load it in a three.js page I can walk through.
```

---

# Films from code: set up the world

![image 2132477137558925312](https://pbs.twimg.com/media/HZgUqIPXcAAlMKS.jpg)

You do not need a game engine or stock footage for a cinematic short. Astra can write the whole thing as an offline renderer: Python, OpenGL and GLSL, a few small libraries (numpy, scipy, pillow, av), every mesh, texture, light, HUD and note of music generated by code. The trick is not the shaders. It is how you set the world up so a long run can fix one shot without breaking the rest.

1. One timeline, evaluated from absolute time. The scene is a function of time, not a simulation that has to be played from the start. Any frame can be rendered alone, in any order. Then cut the film into independent takes of a few seconds, so a bad take gets replaced without touching the others.

```
FPS, TAKE = 60, 3.0                     # 60 fps, 3-second render jobs
SEED = 7                                # one seed for the whole world

def frames_of(take):
    a = round(take * TAKE * FPS)
    return range(a, a + round(TAKE * FPS))

def render_take(take):
    for f in frames_of(take):
        t = f / FPS                     # absolute time: no state carried between frames
        draw(scene_at(t))               # the world is a pure function of t
```

2. Write the direction as a table. Time, action, picture and sound. Astra follows a shot table far better than a paragraph, and you can steer one row at a time.

```
| Time      | Action           | Picture and sound                                       |
| 0-3.5 s   | The first leap   | Open in motion, close to the eye. Arc around the spray. |
| 3.5-9 s   | Leave the square | Camera swings behind the hero. Pass under a stone arch. |
| 9-16 s    | Get the mission  | Hold on the offer long enough to read it, then go.      |
```

3. Camera rows, relative to the hero. Each camera key is time, an eye offset, a target offset, field of view and roll, all relative to the character. Move eye and target separately and you control how far the viewer can see into a turn. Film it like a player holding a camera stick: show the next turn before taking it.

4. Slow motion that stays on the beat. Easing to quarter speed usually pushes every later event off the music. Remap the clock inside a small window instead, so the correction is zero at the center and at both edges:

```
def slow_mo(t, center, r=0.6, k=0.75):
    """Quarter speed at center, full speed at center +- r, beat unchanged."""
    d = t - center
    if abs(d) >= r:
        return t
    return t - k * d * (1 - (d / r) ** 2) ** 3
```

5. Light the world in passes. Ask for this order and most "flat render" problems go away:

- Shadow maps for the fixed scenery from several directions, built once, not every frame.

- A small local shadow map that follows the hero, so it always has a crisp contact shadow.

- A reflected view of the town for the water.

- Opaque geometry first, then water using the previous color and depth, then the color grade, then the HUD.

- Two slightly offset samples per frame, averaged, for cheap anti-aliasing and motion softness.

- Underwater: caustics, color absorbed by depth, a separate background.

6. Randomness outside the frame loop. Build trees, crowds and grass from the seed once, before rendering. Otherwise a blade of grass changes shape every time the scene is sampled.

7. Pin the HUD to the world. Project the anchor point through the same camera, roll included, and put the icon's tip exactly on it. Markers can fade as the player passes. The places they point to must stay.

8. Keep events in one cue file. A pickup has a picture time, an effect time and a sound time. If they live in three files, they drift. At 48 kHz and 60 fps one frame is exactly 800 stereo samples, so the score can be synthesized frame-accurate from the same cues.

9. Prove it before you call it done. Sample clearances between moving objects at hundreds of times. Render stills at named timestamps. Decode every frame, check timestamps and brightness, and join the takes without encoding the video twice.

The prompt that sets all of this up:

```
Build a [length]-second animated short as an offline renderer in Python with
OpenGL and GLSL. Generate geometry, motion, surfaces, HUD, effects and a stereo
score locally. No downloaded models, textures or footage.
Evaluate the scene from absolute time. One 60 fps timeline, independent
3-second render jobs. One SEED, nothing random inside the frame loop.
Direction is in SHOTS.md as a table: time, action, picture and sound.
Light: static shadow maps from several directions, a local shadow map around
the hero, reflections for water, then grade, then HUD.
Start with one still and one 3-second preview. Check the hero silhouette,
scale, camera clearance and text at phone size before building the rest.
Add commands to render stills, replace a take, rebuild the music and finish a
3840 x 2160 master plus a 1080p copy. Verify every frame decodes and the
score ends on the last frame.
```

The first checkpoint that matters is a contact sheet at nine timestamps. At thumbnail size, can you point to the hero, the next destination and the reason to go there? If any of the three is hard to find, fix the framing before adding anything else.

Motion for product films

OpenAI's launch film came from one Codex thread too. Dominik Kundel from OpenAI wrote up how he directed it. The parts worth copying:

- Ideas first. He described the concept as a story and Astra came back with 14 ideas in 18 minutes. He commented on four of them and sent it off to make the video.

- A motion library beats a description. His library is a set of HyperFrames components that Astra broke out of earlier videos. It is easier to show Codex how a cursor moved before than to describe how it should move.

- The first cut took 30M tokens, 40M with research, all in Persistent mode.

- Video perception caught what frames hide. Watching the piano demo, Astra found hands moving at 24 fps inside a 60 fps video and fixed the stutter.

- Music was its own thread. It browsed the catalog with Computer Use, listened, matched BPM and tuned the transition into the piano scene.

If you want a style to start from, Peter Gostev's library has 630 six-second C++ animation styles, each with its source and a recipe.

---

# Make it watch its own work

![image 2132492121735049216](https://pbs.twimg.com/media/HZgiSUpWMAAoB9k.jpg)

Every frame can look great and the whole thing can still feel wrong. The fix is to make Astra watch the result with sound, the way a viewer would, and only then call it done.

Paste this at the end of any visual brief:

```
Before you call it done:
1. Render the full piece. Make a contact sheet at 9 evenly spaced timestamps.
2. Watch the whole clip with sound, once at full speed.
3. List every flaw as: timestamp, what is wrong, the fix.
   Check for: motion at a lower frame rate than the video, feet or wheels
   that slide, objects that change shape between frames, light that jumps
   between takes, text on screen for less than 2 seconds, sound out of sync.
4. Fix the worst three. Render again and watch again.
5. Stop when two watches in a row find nothing new.
   Tell me what you could not check.
```

On launch day Jason Liu took prompts from his replies and ran each one in Persistent mode for 30 minutes. A lighthouse scene came back in 28.

The same review works from your own scripts through the API. Upload the clip with the Files API (purpose="user_data"), then:

```
from openai import OpenAI

client = OpenAI()
video_file_id = "file-abc123"

response = client.responses.create(
    model="gpt-6.3-astra",
    tools=[{"type": "video_read", "execution": "server"}],
    input=[
        {
            "role": "user",
            "content": [
                {
                    "type": "input_video_reference",
                    "execution": "server",
                    "file_id": video_file_id,
                },
                {
                    "type": "input_text",
                    "text": "List every flaw with a timestamp: stutter, sliding feet, light jumps, audio out of sync.",
                },
            ],
        }
    ],
)
print(response.output_text)
```

One honest caveat from OpenAI's own release notes: video and audio analysis "can be incomplete or inaccurate". Treat its review as a strong first pass, then watch the final cut yourself.

---

# The overnight run

![image 2132492448404209664](https://pbs.twimg.com/media/HZgilVlWAAAa0yO.jpg)

Persistent mode is built for the run you start before bed. How it behaves:

- One turn lasts up to 24 hours. A new message from you renews it. Steering notes do not.

- It is time aware. Give it a budget and it plans around it.

- Resting is free. While a render runs, it waits between checks without spending model tokens.

- Effort is fixed while Persistent is on.

Dominik's long-run message for the launch film ended with one line that does most of the work:

```
You can use subagents to divide and conquer. In total for all things you have 6.5h
```

45 minutes later he steered it from his phone while running errands. Five and a half hours in, both cuts were ready. On time.

A template for your own night run:

```
/goal Finish the 40-second Colosseum flight in BRIEF.md.
Time budget: 8 hours. Plan the night around it and tell me the plan first.
Order: blocking and camera, then crowd, then light, then sound, then final render.
After each stage: render a contact sheet and a 10 s preview, watch it, fix the worst flaws.
You can use subagents for separate builders. Never two agents on one file.
If something blocks you, finish everything else and write BLOCKED.md.
At the end write REPORT.md: what is done, what you checked, what you could not check.
```

Before you sleep. OpenAI's system card is honest here. Compared with 6.2, misbehavior in replayed agent sessions rose from 12.3% to 30.3%, mostly low severity, and resistance to five-attack prompt injection fell from 74.5% to 59.0%. So set the room up before you leave it alone:

- A new worktree, never main. /worktree in Codex.

- Deny .env and secrets in the sandbox.

- Network allowlist only: the package registry and the docs it needs.

- No destructive commands in the approval config.

- One line in the prompt: "If an environment blocks an action, stop and report it."

The same run works from the API with background=True, the hosted clock tool and a 24-hour deadline. These parameters come straight from OpenAI's docs:

```
from openai import OpenAI

client = OpenAI()
response = client.responses.create(
    model="gpt-6.3-astra",
    background=True,
    input=(
        "Plan and test a 24-stage racing season for the game in this brief. "
        "Simulate every track, balance the difficulty and report the results."
    ),
    tools=[{"type": "clock"}],
    reasoning={"experimental": {"persistent": {"deadline": "24h"}}},
)
```

24h is the only deadline value. Do not set an effort with it. When time runs out, the response ends as incomplete with reasoning_deadline_exceeded.

---

# What a world costs

![image 2132493207434838016](https://pbs.twimg.com/media/HZgjRhMWQAAPkpa.jpg)

API prices for gpt-6.3-astra, per 1M tokens: $8 input, $0.40 cached input, $40 output. Batch is half price. Same as 6.2.

The 272K line. If one request has more than 272K input tokens, the whole request is billed at $16 input, $0.80 cached and $60 output. Not just the extra tokens. With 10K tokens of output:

- 271K input costs about $2.57.

- 273K input costs about $4.97.

That is why the setup above pins model_context_window = 272000. Codex allows up to 872,000 if you really need it. Know what you are paying for first.

What real launch-week builds cost, as their builders reported:

- A toy soldier scene: 15 minutes, $5.38.

- A train scene: 52 minutes, $2.31.

- A KiCad circuit board: 35 minutes, $13.80.

- An average Terminal-Bench task on medium: $1.31.

On a subscription the bill is quota, not dollars. TokenGremlin's zombie game took 50 minutes and about 2% of a $200 Pro plan: a burning city in a storm, 80 original Blender meshes with 759,212 triangles, zombies on 19-bone procedural skeletons, zero external assets.

Persistent runs use far more tokens than a normal turn. The launch film's first cut alone was 30M tokens. Start a new world on medium, move to Persistent once the brief is right.

---

# Where it still breaks

Matt Shumer put 450B tokens through Astra in one week. His verdict on 3D: "best at 3D by miles". His list of bad habits matters more for long builds. It frequently loses sight of goals, often simplifies problems instead of solving them, and is lazy unless pushed hard. That is exactly what the CHECK line, the time budget and REPORT.md are for.

The rest, from the numbers:

- Fixing visual bugs in an existing codebase is weaker than building fresh. It ranks 14th of 25 on SWE-bench Multimodal (43.13%). Start new worlds in clean repos, give old ones a screenshot of the bug.

- Rigs and mechanisms come out flatter than the renders. It gets the camera angle right before it gets the joints right. Ask for a rig test before the hero shot.

- Its video review misses things. OpenAI says analysis can be incomplete or inaccurate. Watch the final cut yourself.

- Low effort got worse. 6.3 on low scores below 6.2 on low. Medium is the floor for builds.

- Long runs need a fence. The system card numbers above are the reason for the worktree, the allowlist and the stop-and-report line.

---

# The prompt pack

Ten prompts. Paste into Codex with Astra on medium unless the prompt says /goal.

1. The idea round

```
Here is the concept as a story: [3-5 sentences].
Give me 12 ideas for how to show it: games, 3D scenes, short films.
For each: one line on the moment people will remember, and what it would take to build.
Then tell me which 3 you would pick and why.
```

2. The world brief

```
Write BRIEF.md for this idea with five parts: STORY, FEEL, LOOK, LIMITS, CHECK.
FEEL describes how motion and play feel, not which tools to use.
LIMITS has fps, triangles, megabytes and a time budget.
CHECK says how you will prove it works. Ask me only what you cannot decide.
```

3. A browser game

```
Build the game in BRIEF.md with three.js + Vite. One playable minute first.
Write a Playwright test that plays it and records 20 s. Watch the recording,
fix the worst issue, play again. Only then add the next part.
```

4. A building

```
Rebuild [building, year]. Research first and write SOURCES.md: found vs guessed.
One bpy script, no downloaded models. Render 4 corners and 1 eye-level still,
compare each with the closest reference, fix, render again. Export glTF under 20 MB.
```

5. A whole place

```
Build [place] in Blender from separate Python builders: terrain, roads, buildings,
trees, people, light. One command rebuilds everything headless and fails loudly
on any error. One SEED controls all randomness. Report the triangle count per builder.
```

6. Light from a reference

```
Use $imagegen to make one still of this mood: [mood]. Do not use it as a texture.
Match its light direction, color temperature and depth of field in Blender.
Show me the reference and your render side by side.
```

7. A film from code

```
Build an offline renderer for a [length]-second film. One 60 fps timeline evaluated
from absolute time, independent 3-second takes. Start with one still and one
3-second preview, check silhouette and text at phone size, then build the rest.
```

8. A motion library

```
Here are 5 of our past videos. Break them into reusable HyperFrames components:
cursor moves, card reveals, text builds, transitions. Name each one, render a
2-second sample of each, and write MOTION.md showing when to use which.
```

9. The self-review

```
Render the full piece. Contact sheet at 9 timestamps. Watch it once with sound.
List flaws as timestamp, problem, fix. Fix the worst three, watch again.
Stop when two watches in a row find nothing new. Tell me what you could not check.
```

10. The night run

```
/goal Finish [project] from BRIEF.md. Time budget: 8 hours. Tell me the plan first.
After each stage render a preview, watch it, fix. Use subagents, never two on one file.
If blocked, finish everything else and write BLOCKED.md. End with REPORT.md.
If an environment blocks an action, stop and report it.
```

---

# Your first evening

Hour 1. Update Codex, set the config, install HyperFrames or TasteSkill. Clean your AGENTS.md down to budgets, source of truth and how to check.

Hour 2. Run the idea round on something you care about. Pick one. Write the five-line brief with Astra and argue with it about LIMITS.

Hour 3. Build one playable minute or one 3-second shot on medium. Add the self-review block. Watch what it catches.

Before bed. New worktree, /goal, a time budget, the stop-and-report line. Check it from your phone once. Read REPORT.md with coffee.

The launch week winners did not have better prompts than you. They gave Astra a world to build, the budgets to build it in, and a way to watch itself. That part is now yours.

If you build something, post it and tag me. I want to see your world.

---

# One more thing

This article is the course. The builds come next: games, 3D worlds and films made with GPT-6.3 Astra, each one posted with the exact prompts and settings behind it, so you can rebuild it on your own machine the same evening.

If you want to see them first and copy the prompts before everyone else does, follow [@woodxbt](https://x.com/woodxbt) 

New films, new designs and the next breakdowns land there first.

