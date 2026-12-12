---
type: article
title: "How to Make Real Pixel Art Games with AI"
url: https://mopan.ai/blog/how-to-make-real-pixel-art-games-with-ai
author: Mopan
date_published: 2026-12-11
date_ingested: 2026-12-11
status: processed
compiled_at: 2026-12-12
compiled_to: "[[src_how-to-make-real-pixel-art-games-with-ai]]"
source: mopan.ai
---

# How to Make Real Pixel Art Games with AI

AI has made making games easy, and pixel art is one of the styles people love most when they make games with AI. It has a natural retro charm, and many people assume pixel art, especially low-bit pixel art, is the simpler choice. It isn't. A lot of the AI-made pixel art screens and games people share online look bad. They look sloppy, and it's often hard to say exactly why. Take the top picture below. The bottom one is the same scene after following this guide:

![Image 1: The same Knight Kitten fight drawn twice: the top one with eight common problems, numbered; the bottom one fixed.](https://d2xgca3wj83hg6.cloudfront.net/storage/v1/object/public/user-assets/blog/e23e217860ca7be3e976df7c681c476e62fb0f77a3be57b8535a546873cc35d0-1860x1374.png)
Pixel art is a craft with rules, and most of the time nobody gives the AI the rules. Each mistake above breaks one of them. Understand the logic behind them, explain it clearly to your agent, and most of the problem goes away.

One caveat first. Keeping these rules doesn't guarantee a beautiful game; that still takes composition, subject and taste. But break any one of them and the game will look rough. This guide covers those rules. It's for creators who love pixel art, make games with AI, and aren't happy with the results yet.

## Why AI pixel games look like slop

Pixel art is a picture made on a deliberately small grid, where each pixel is placed on purpose from a small set of colors. The game draws at that small size, then enlarges the picture by a whole number (2×, 3×, 4×) without blending, so each art pixel becomes a crisp square block on your screen. The limits are the point. Pedro Medeiros, the artist behind Celeste, [puts it this way](https://saint11.art/blog/thoughts_on_low_resolution): "Having few pixels to work with means that each and every one of them is very valuable… You won't be able to show everything, you just won't." Madeline, Celeste's hero, has a hitbox of 8×11 pixels.

AI, though, leans toward complexity. Much of the "AI look" in generated images is exactly that: too polished, too detailed, with no room to breathe and no restraint. In pixel games, it goes wrong in two places.

**Image models paint the look without the grid.** They produce a picture over a thousand pixels wide that imitates chunky pixels, but nothing in it sits on a real grid: the "pixels" vary in size, edges are soft, and the colors number in the thousands.

**Coding agents scale, rotate and smooth.** They stretch the canvas to fit the window at 2.37×, tween a sprite's scale for "juice", fade particles with transparency and draw the score in a system font. Each of these harmless-looking habits invents pixels of a new size or colors outside the palette.

None of this means AI can't make good pixel art. [Emberwick](https://xikhar.github.io/emberwick-demo/), a pixel-art platformer demo by Shikhar, has no image files at all: every pixel is drawn by code, and [its author says](https://x.com/xikhar/status/2127443467651747840) it was "made using Fable 5.2 and fal MCP in a day." It looks hand-made because the code follows the craft's rules: one 640×360 grid, a 72-color palette, light that falls off in steps, and depth built from layers. The author has since released the same ideas as an open Agent Skill, [pixelcore](https://github.com/xikhar/pixelcore).

![Image 2: Emberwick in play: mossy ruins in a forest, the hero on a wooden ledge, a few lamps hanging in the distance.](https://d2xgca3wj83hg6.cloudfront.net/storage/v1/object/public/user-assets/blog/39c66c66f4143139bb09873d9cf59ed090fc189734d3e9efff330644f079ad57-1280x720.png)

Emberwick, from its [public demo](https://xikhar.github.io/emberwick-demo/).

## Eight principles to fix them

From the common problems above, we drew eight principles. We go through them one by one below:

![Image 3: The eight principles: one grid, whole-number scaling, one palette, one light, depth from layers, motion in whole pixels, generated art on the grid, rules as numbers.](https://d2xgca3wj83hg6.cloudfront.net/storage/v1/object/public/user-assets/blog/642840f8538e803e291838397dd2e6dfd60c57efd29630226937d897f8ee5ca7-1640x900.png)
## Principle 1. One grid

Before anything is drawn, choose the size of the canvas in art pixels, say 640×360. That choice sets how chunky the game looks and how much of the world the player sees. Every asset is then drawn for that canvas and shown at the same scale. A character drawn for a 640-pixel-wide canvas doesn't belong in a 320-pixel-wide scene.

Breaking this rule has a name: **mixels**, pixels of different sizes on one screen. Pedro Medeiros puts it bluntly: "Every time someone mixes pixel art resolutions, an angel dies." Celeste's interface and 3D map are actually high-resolution, but they never share the screen with the pixel world: "The trick here is the quarantine; styles never leak from one world to another" ([Consistency](https://saint11.art/blog/consistency/)).

**Common practice:** Pick a canvas that divides evenly into common screens. Celeste uses 320×180; Godot's documentation recommends 640×360, because it scales by a whole number to fill every common screen.

| Canvas | 720p | 1080p | 1440p | 4K | Feel |
| --- | --- | --- | --- | --- | --- |
| 320×180 | — | 6× | 8× | 12× | Chunky, classic handheld |
| 384×216 | — | 5× | — | 10× | Chunky, a bit more room |
| 480×270 | — | 4× | — | 8× | Detailed |
| 640×360 | 2× | 3× | 4× | 6× | Fine, modern pixel art |

Then size tiles and characters to the canvas: tiles are usually 8, 16 or 32 pixels, 16 being the most common, and characters are one to two tiles tall.

If your characters are generated, don't pick too coarse a grid. A generated character needs about 48 pixels of height before its face reads (Principle 7 has a picture). So for generated art, a finer grid like 640×360, with characters around 64 pixels tall, usually works better. If you want the chunky retro feel of 320×180, design the faces to be a few pixels from the start, or draw the characters in code.

Text is on the grid too. A smooth system font beside pixel art is the most common mixel of all. Use a **pixel font**, drawn on a grid and shown at a whole multiple of its size, such as [m5x7](https://managore.itch.io/m5x7) for Latin or [Fusion Pixel](https://github.com/TakWolf/fusion-pixel-font) for Chinese, Japanese and Korean.

**Prompts for your agent:**

> Draw the game at 640×360: every character, tile, effect and piece of text is made for that size. Ground tiles are 32×32 and the hero is about 64 pixels tall. Only ever enlarge by whole numbers (2×, 3×), never 1.5×. Use one pixel font for all text. No text inside generated pictures.

**On [Mopan](https://mopan.ai/):** The [Pixel Art](https://mopan.ai/skills/a0f87361-9061-57ca-a2e9-c6e3b39f75af) Game Skill has the agent choose the grid before anything is made. The default is a fine 640×360, with characters 64 to 96 pixels tall; if you want chunkier pixels, it can switch to classic or coarse. From then on every generated picture and Sprite is made at the grid's pixel size, and the ground and effects the agent draws in code land on the same grid. Text uses a system font by default, so if you want a pixel font, name one in your prompt.

## Principle 2. Crisp scaling, smooth camera

The canvas is small; screens are big and come in every shape. Enlarging the canvas by a whole number with nearest-neighbor sampling (each art pixel becomes an N×N block, with no blending) keeps the grid perfect. Enlarge it by 2.5× and some art pixels become 2 screen pixels wide while others become 3, so outlines thicken and thin as things move. Smooth scaling hides the wobble by blurring everything, which is worse.

![Image 4: A line of pixel art enlarged by 3×, by 2.5× with nearest-neighbor, by 2.5× with bilinear, and by 2.5× with a sharp-bilinear shader.](https://d2xgca3wj83hg6.cloudfront.net/storage/v1/object/public/user-assets/blog/4a1589a53598cc4fb52a748ebc74e5429ef43023f909a2d3669eee9f49c89137-1565x440.png)

Whole-number scaling stays crisp; fractional nearest-neighbor makes uneven pixels; bilinear blurs; a sharp-bilinear filter keeps the art crisp at any scale.

**Common practice:** Draw into a small canvas, then enlarge it once. When a screen isn't an exact multiple, there are three choices: scale by a whole number and fill the rest with bars; scale by a whole number and show more of the world to fill the space; or fill the screen with a sharp-bilinear filter that keeps each art pixel crisp and blends only a thin seam between them.

The camera is the other half. If it moves only in whole art pixels, a slow pan jumps 4 screen pixels at a time on a 4× screen; if the world is drawn at fractional positions instead, the scene shimmers. The usual fix is to draw the world at whole pixels and apply the leftover fraction when enlarging, in screen pixels. Pedro Medeiros: "I let my camera move at the screen resolution, not at the game resolution." And step the game in fixed slices of time, or the browser's frame-time jitter makes a character sometimes move an extra pixel, which the eye sees as a stutter.

**Prompts for your agent:**

> Keep the picture sharp, never blurry: draw the whole game on a small 640×360 screen, then enlarge it by a whole number to fill the display, and use any extra room to show more of the world instead of stretching. The camera should follow the hero smoothly, without jittering from pixel to pixel. The game should play at the same speed on 60 Hz and 120 Hz phones.

**On [Mopan](https://mopan.ai/):** With the [Pixel Art](https://mopan.ai/skills/a0f87361-9061-57ca-a2e9-c6e3b39f75af) Game Skill, the game is drawn the way described above: everything goes on a small canvas where one cell of the grid is one canvas pixel, pictures and rectangles land on whole cells, and the canvas is enlarged once with nearest-neighbor to fill the screen. The cost of filling is that at some screen sizes a few columns of art pixels are slightly wider; if your game needs a perfect grid, ask the agent for a whole-number scale with bars. The camera follows with smoothing; ask separately for a fixed step and a sub-pixel camera offset.

## Principle 3. One palette

A **palette** is the fixed set of colors a game may use, often 16 to 64. Each material (skin, stone, grass, metal) gets a **ramp** in it, one run from dark to light. Good ramps **shift hue** as they go: shadows lean toward blue and purple, lights toward yellow, instead of just getting darker or lighter. The palette is what makes separately made pieces look like one world.

**Value**, how light or dark a color is, matters more than hue. Players read a scene by light and dark first: turn a screenshot gray, and if the player and the hazards don't stand apart, no choice of hue will save them.

![Image 5: A ramp that only changes brightness, next to a ramp that shifts hue toward purple in the shadows and yellow in the light.](https://d2xgca3wj83hg6.cloudfront.net/storage/v1/object/public/user-assets/blog/15be87d31f346597a47569d53a83f8473629e0944c45da59ef7cad2cb77d8b62-1496x1122.png)

A ramp that only gets darker reads as dull and muddy. The same ramp with hue shifting reads as light.

**Common practice:** Derek Yu's [advice](https://www.derekyu.com/makegames/pixelart.html): "put any theorizing about palettes aside and just pick an existing one." [Lospec](https://lospec.com/palette-list) lists thousands, all downloadable. Slynyrd builds ramps with about 20° of hue shift between neighboring swatches. Enemy variants, damage flashes and day and night can be the same pixels with a different palette; and when a game computes color (light, fog, fades), a final pass snaps every pixel to its nearest palette color.

With few colors, a transition turns into visible stripes, called bands. **Dithering** softens them: where two colors meet, you alternate them like a checkerboard, and from a distance the eye sees a color in between.

![Image 6: The same dusk sky drawn three times: a smooth gradient with hundreds of colors; 5 colors with visible bands; the same 5 colors with dithering, soft again.](https://d2xgca3wj83hg6.cloudfront.net/storage/v1/object/public/user-assets/blog/3de80ad38310bb1b94c99c85b86c6378ea6ec408bfcc7949a0bb32e794f1d6e7-1504x618.png)

Left: a smooth gradient, hundreds of colors. Middle: cut to 5 colors, the sky turns into bands. Right: the same 5 colors, alternated where they meet, and the transition is soft again. The zoomed insets show the checkerboard.

Dithering has one trap: the pattern must move with the world, not sit on the screen. Otherwise the world slides under it as the camera moves, and the pattern seems to crawl. Lucas Pope [wrote about](https://blog.playstation.com/archive/2019/10/17/lucas-pope-on-return-of-the-obra-dinns-art-style) solving exactly this for Return of the Obra Dinn. You don't have to dither at all: Emberwick, admired for its color, barely does.

**Prompts for your agent:**

> Use one palette of 32 to 48 colors for the whole game, interface and effects included; pick one from Lospec. Give each material 4 to 6 colors from dark to light: darks lean purple, lights lean yellow, rather than one color made darker and lighter. Hit flashes, fades and tints use only colors from this palette.

**On [Mopan](https://mopan.ai/):** The [Pixel Art](https://mopan.ai/skills/a0f87361-9061-57ca-a2e9-c6e3b39f75af) Game Skill gives each grid a color budget: about 48 colors for fine, 16 to 24 for classic, 8 to 12 for coarse. When a generated picture is snapped to the grid, near-identical colors are merged, and what the agent draws in code uses only the art style's palette. Mopan doesn't snap the whole frame to one palette at the end, though; for a strict palette, ask the agent for a final snap pass.

## Principle 4. One light

**Form first.** Pixel art suggests volume with a few flat patches of color lit from one direction. Touching pixels of the same color form a **cluster**: clusters read as shapes, lone pixels as noise. The whole game has one light direction, usually top-left, and every asset agrees with it. Outlines work best as a **selective outline**, lighter on the lit side and darker in shadow, instead of a uniform black line.

The common mistakes have names too. **Pillow shading** darkens every edge toward the outline, as if lit from the viewer; **banding** lines colors up in parallel stair-steps that expose the grid; and there are uneven jaggies and stray single pixels.

![Image 7: A sphere shaded four ways: pillow shading, banding, noisy texture, and a correct version lit from the top left with clean clusters.](https://d2xgca3wj83hg6.cloudfront.net/storage/v1/object/public/user-assets/blog/8cfd27ec15464d495784e3b589acc54124036358658e452e5802d1dcffa0855a-1480x400.png)

Pillow shading, banding, noise, and the same form shaded from one light with clean clusters.

**Then light.** There are two ways to light pixel art, and both are legitimate. **Painted light** is the traditional way: the artist paints light and shadow into each sprite from the game's one light direction. It's cheap and fully controlled, and for most games it's the right choice; its limit is that nothing reacts, so a torch carried into a dark room doesn't light the walls. **Computed light** is calculated by the engine every frame, which is how a lantern's pool follows the player and a room darkens when a lamp goes out. The craft is in keeping it pixel-clean, because a smooth light calculation produces exactly the gradients and in-between colors pixel art avoids.

![Image 8: The debug views of one frame: flat material colors, surface directions, depth, glowing parts, the light alone, and the final picture.](https://d2xgca3wj83hg6.cloudfront.net/storage/v1/object/public/user-assets/blog/756a40c387431419faa56f3df787faf2532f496ba8dd3b40bb2cfac89d85b41c-1936x754.png)

One frame, taken apart: flat colors, surface directions, depth, emitters, light, final. The light view carries the structure. (From pixelcore's gallery, MIT.)

![Image 9: An afternoon in a glass greenhouse: sunbeams fall through the glass roof and drift slowly.](https://d2xgca3wj83hg6.cloudfront.net/storage/v1/object/public/user-assets/blog/053df0745ac0c1272e7cd4edf4f5f45d0cbeaf5232cfe25d06170d65a00b57ba-960x720.gif)

A greenhouse afternoon with computed light. The sunbeams, the window shadows and the warm bounce are calculated every frame, then snapped to the palette. (From pixelcore's gallery, MIT.)

**Common practice:** For computed light, each sprite usually gets a **normal map**, a second image recording which way each pixel faces, so a 2D light can shade it as if it were round; [Laigter](https://github.com/azagaya/laigter) generates them. Light falls off in a few flat steps rather than a smooth gradient, and a final pass snaps every pixel back to the palette, so the palette needs colors like "skin under a warm lamp" ready in advance. To go deeper, Jason McGhee's [interactive series](https://jason.today/gi) builds 2D global illumination from scratch in the browser.

The agent's favorite shortcut is a semi-transparent yellow circle as "light", which adds off-palette colors and lights nothing.

**Prompts for your agent** (painted light):

> Light comes from the top left in every asset. Shade with a few clean, flat patches of color: no gradients, and no "pillow" that darkens in rings from the middle. Don't trace characters in solid black: make the outline lighter on the lit side and darker on the shadow side. Draw the glow of torches and lamps as two or three rings of color, each darker than the last, not a see-through yellow circle. Then look at a grayscale screenshot: the hero, enemies and dangers must stand out by lightness alone.

Or (computed light, needs WebGL):

> I want light that changes: torches light up the walls around them, the room goes dark when a lamp goes out, and the main light comes from the top left. Make the light fall off in a few clear steps, not smooth gradients, and bring every color on screen back into the palette at the end.

**On [Mopan](https://mopan.ai/):** Mopan's 2D Runtime has no lighting system, so the light is painted. The [Pixel Art](https://mopan.ai/skills/a0f87361-9061-57ca-a2e9-c6e3b39f75af) Game Skill has the agent draw lamps as two or three flat rings, with no gradients, blur or transparency, and separate characters, dangers and backdrops through value and silhouette.

## Principle 5. Depth from layers

A 2D game shows space by stacking **layers**: sky, distant hills, nearer trees, the ground you play on, things in front of you, effects and the interface. Each layer moves at its own speed when the camera moves, called **parallax**: far layers slowly, near ones faster, the foreground faster than the player.

Layers do three jobs. Depth: far layers are hazier and lower in contrast, so the world feels deep rather than flat. Readability: the play layer carries the most contrast and detail, so you can always tell what you can stand on and what will hurt you; the most common amateur mistake is a background as bright and busy as the platforms. Overlap: the player walks behind pillars, effects land on top of characters, and the interface never scrolls or shakes with the camera.

![Image 10: One scene split into five layers: sky, mountains, forest, the hero's layer, foreground, paler with distance; as the camera moves, farther layers move slower.](https://d2xgca3wj83hg6.cloudfront.net/storage/v1/object/public/user-assets/blog/54313b788313ffabb524b6f4f7bf4282e3e056aeedaf447d03abb52440433714-2056x944.png)

Sky, mountains, forest, the hero's layer, foreground. Farther layers are paler, with less contrast; the hero's layer stays the clearest.

![Image 11: As the camera pans left and right, five layers slide at different speeds: the sky stays still, the mountains move slowest, the foreground fastest.](https://d2xgca3wj83hg6.cloudfront.net/storage/v1/object/public/user-assets/blog/05932bd5b0f6d0f7ad0c3fc9ab61d8c97fa6beeed7991d570ada5d8d369786d9-512x360.gif)

The camera pans: the sky stays put, the mountains creep, the hero's layer moves with the camera, and the foreground silhouettes sweep past fastest.

**Common practice:** Every engine has this built in: Godot's Parallax2D, Unity's Sorting Layers, Phaser's `setScrollFactor`. The one rule to keep: foreground art never covers anything you can walk on, climb or touch.

**Prompts for your agent:**

> Split the scene into layers. The sky stays still. Distant mountains move slowest and are the palest; the nearer forest moves a little faster; the hero's layer is the clearest, with the strongest contrast. In front, a few dark leaves or pillars can drift past, but never over a platform, a ladder or an enemy. The health bar and score stay fixed on screen and don't shake with the camera.

**On [Mopan](https://mopan.ai/):** This one is built in. The 2D Runtime's `layers` gives every game seven layers with sensible parallax, and the camera's follow and shake never move the interface; a packaged Agent Skill teaches the agent what goes on which layer.

You can play a game built on these layers, _Knight Kitten_, at the end of this guide.

## Principle 6. Motion in whole pixels

Pixel animation is usually frame by frame: each pose is its own drawing with its own duration. Fewer, better-timed frames beat many frames. Holding a key pose a little longer gives it weight, a short wind-up before an action gives it force, and squash and stretch are drawn in whole pixels, never made by scaling the sprite.

What keeps motion pixel-clean: things move in whole pixels; a sprite is never rotated or stretched by the engine, because a rotated sprite gets new, uneven pixels; and particles step down through palette colors instead of fading through transparency. Agents do the opposite: they play every animation at one fixed frame rate, "animate" by rotating or scaling sprites in code, and add bouncy tweens to everything.

![Image 12: The same slime jumping twice: on the left, one picture rotated and stretched in code, with blurry edges and pixels of changing size; on the right, a jump drawn frame by frame, with a crouch and a hold, every frame on the grid.](https://d2xgca3wj83hg6.cloudfront.net/storage/v1/object/public/user-assets/blog/17a08116098e65a9ae9e87692166d84221af7cfdd0ff72ab842264319bab7611-1080x510.gif)

Left: one picture rotated and stretched in code, so pixels change size and edges blur. Right: a jump drawn frame by frame: it crouches to wind up, stretches as it leaves the ground, hangs for a moment at the top and squashes when it lands.

**Common practice:** Slynyrd [finds](https://www.slynyrd.com/blog/2018/8/19/pixelblog-8-intro-to-animation) that for runs, "6-frame cycles work well in most cases." Each frame can have its own duration, so a sword's follow-through can hold a moment longer and gain weight. On rotation, Pedro Medeiros: "Rotating 90 degrees almost always works, and sometimes you can get away with 45 degrees." For anything else, redraw each angle or use a pixel-aware rotation such as RotSprite, built into Aseprite.

Not every game locks motion to the grid. Celeste moves in whole pixels, while many modern pixel games let art glide smoothly across screen pixels. Both are valid; what matters is that one game makes one choice.

**Prompts for your agent:**

> Animate with frames drawn one by one, never by rotating or stretching a picture in code. Walks and runs get 6 to 8 frames, and key poses hold a little longer, like the end of a sword swing. Flash white when hit. Sparks and particles are small squares that move a pixel at a time and darken a step at a time, never fading out with transparency. Characters and plants standing still still move a little: breathing, blinking, swaying in the wind.

**On [Mopan](https://mopan.ai/):** Sprites are a PNG sheet plus Aseprite JSON, generated or brought from Aseprite. Generated actions are frame by frame: a video model makes the motion, then an image model redraws every frame as your character, and in a pixel-art game each frame is snapped to that character's own grid. The Runtime plays each frame for its own duration, so the timing an artist sets in Aseprite survives into the game too.

## Principle 7. Generated art on the grid

Image models learned what pixel art _looks like_, not what it _is_. As the author of [unfake.js](https://github.com/jenissimo/unfake.js)[puts it](https://dev.to/jenissimo/how-to-tame-your-ai-pixel-art-3pk5): "AI has no idea what a pixel is." The output has "pixels" of varying size on a grid that drifts, hundreds of near-duplicate colors, soft edges and half-transparent backgrounds.

**Common practice:** The open-source fixers share one pipeline. Find the real pixel size and the grid's offset from the spacing of edges in the image. Take one color per cell, the most common one, never the average, because averaging invents colors. Reduce to your game's palette, and make transparency hard, each pixel fully transparent or fully opaque. Fix the rest by hand. Ready-made tools include [Pixel Snapper](https://github.com/Hugo-Dz/spritefusion-pixel-snapper), [unfake.js](https://github.com/jenissimo/unfake.js) and [proper-pixel-art](https://github.com/KennethJAllen/proper-pixel-art), all MIT.

One more thing matters a lot: match the grid to the art, not the art to the grid. Every generated picture has a natural pixel density, and crushing a detailed picture into a tiny sprite destroys it. Pick a canvas that respects that density instead, and keep every asset at the same density.

![Image 13: The same generated Knight Kitten crushed to 16, 24 and 48 pixels tall, and snapped at its own pixel density.](https://d2xgca3wj83hg6.cloudfront.net/storage/v1/object/public/user-assets/blog/c07bf3f2e8720852d2c71d7fb39c45895697a829339315b01f0404005b4f977a-1810x506.png)

The same generated Knight Kitten. Crushed to 16 pixels tall, the face and armor are gone; at 24 it's still a blob; at 48 you can just tell what it is. Snapped at its own density, the detail survives, and it's real pixel art.

Keeping a whole set consistent is plain work: write the style down in one sentence and reuse it word for word in every request; use your first approved asset as the reference for the next; run every asset through the same cleanup; and judge them side by side.

**Prompts for your agent:**

> Generate every picture with the same style sentence and the same reference image, lit from the same direction. Before a picture goes into the game, turn it into real pixel art: snap it to the grid with one color per cell, reduce it to the game's palette, and give it hard edges with no see-through pixels. When the characters are done, show them to me side by side at game size.

**On [Mopan](https://mopan.ai/):** Each game keeps one art style, and Mopan adds it to every picture and Sprite generated for that game. With the [Pixel Art](https://mopan.ai/skills/a0f87361-9061-57ca-a2e9-c6e3b39f75af) Game Skill, Mopan also runs the cleanup above for you. Each request carries a sample picture that shows the model how big to draw its pixel blocks; afterwards the picture's own grid is measured, each cell takes its most common color, edges are made fully opaque or fully clear, near-identical colors are merged, and the picture is reduced to the number of cells it fills in the game.

## Principle 8. Rules as numbers

Everything above comes down to three habits.

**1. Write a brief with numbers, not adjectives.** "Pixel art" pulls in a model's average idea of pixel art. Numbers can be followed and checked. A brief you can copy:

> **Screen:** 640×360, enlarged only by whole numbers; extra room shows more world.
> 
> 
> **Sizes:** 32×32 ground tiles; the hero is 64 px tall; every asset is drawn to that scale.
> 
> 
> **Colors:** one palette of 32 to 48 colors (name one from Lospec, or list them); 4–6 colors per material, darks lean purple, lights lean yellow; no other colors anywhere.
> 
> 
> **Light:** from the top left; flat patches, no gradients, no "pillow"; lamps are two or three rings.
> 
> 
> **Outlines:** on characters, lighter on the lit side and darker on the shadow side; none on the background.
> 
> 
> **Layers:** sky, distant mountains, forest, the hero's layer, foreground; the farther, the slower and paler; a sparse foreground that never blocks the way.
> 
> 
> **Motion:** frame-by-frame animation, 6–8 frames for walks; no rotating or stretching pictures; particles move a pixel at a time.
> 
> 
> **Text:** one pixel font at whole multiples of its size.
> 
> 
> **Avoid:** CRT scanlines, synthwave sunsets, neon rain, glowing mushrooms, black outlines on everything.

**2. Give the agent a Skill.** Agent Skills are folders of instructions, scripts and references that coding agents such as Claude Code, Codex and Cursor load when a task needs them. There are quite a few open-source pixel-art Skills by now; these are worth a look:

*   [codixel](https://github.com/mankidev/codixel) asks you for a reference image, turns it into pixels, then animates it and exports a sprite sheet. Its craft is solid, from hue-shifted ramps to dithering and selective outlines, and it works with any engine.
*   [pixel-art-studio](https://github.com/Gamezxz/pixel-art-studio) has the agent write a script that places every pixel, then check the result and fix it, and comes with a tool that snaps generated pictures to their grid.
*   [pixelcore](https://github.com/xikhar/pixelcore), from Emberwick's author, teaches lit, layered, living pixel art with its own WebGL2 engine. It's heavy, and its methods are tied to that engine.
*   If you own Aseprite, [aseprite-ai-artist](https://github.com/with-pebbly/aseprite-ai-artist) lets the agent draw right in Aseprite.

All are MIT and install with `npx skills add <owner>/<repo>`.

**3. Make the agent look, and measure.** Agents are good at checking numbers and bad at noticing that something looks off. So have them check a screenshot: no more colors on screen than the palette has, every art pixel the same size and equal to your scale, and the player and hazards still apart in grayscale. Then crop the busiest area at 1× and zoomed in, and hand it to an agent that hasn't seen the game to find problems. Pixelcore has a line worth stealing: "The first working version is a blockout, not the deliverable." Once the game first works, ask for rounds of polish.

## Bonus: sprite stacking

One last, special effect. **Sprite stacking** slices an object into horizontal layers, like a stack of paper cutouts, then draws the slices bottom to top, each rotated by the same angle and lifted one pixel. Turn the angle and the object turns: it looks solid, yet every slice is flat pixel art. It suits top-down games with a fixed camera tilt, and Moppin's NIUM made it popular.

Daniel White turned it into an Agent Skill, [sprite-stacking](https://github.com/danielwh2/sprite-stacking) (MIT). Give it top, side, front and back views of an object, and it carves a voxel volume that fits all four, cuts it into slices, and writes a viewer you can spin.

![Image 14: A cottage's top, side, front and back views, carved into 42 slices, then stacked and shown at four angles.](https://d2xgca3wj83hg6.cloudfront.net/storage/v1/object/public/user-assets/blog/b8a8d73b6b12e06ef96e6996fe145ad7844b73cd7d26bc216c5edf1c8934b131-1600x1072.png)

Four views become 42 slices, which stack into an object you can turn to any angle. (From sprite-stacking, MIT.)

![Image 15: A lighthouse, a hot-air balloon, a rocket, a car, a cottage and a tree, each turning in place.](https://d2xgca3wj83hg6.cloudfront.net/storage/v1/object/public/user-assets/blog/f004fbc96ef74af3eb04b96485874371276f4f44e72b307fb40923f0865a5b5d-540x540.gif)

Six stacked objects made with the same Skill. Every slice is flat pixel art. (From sprite-stacking, MIT.)

## Try it on Mopan

Pixel art rewards people who learn its rules, and AI rewards people who can state their rules clearly. To try it, start a new game on [Mopan](https://mopan.ai/), add the [Pixel Art](https://mopan.ai/skills/a0f87361-9061-57ca-a2e9-c6e3b39f75af) Game Skill, and paste in the brief from Principle 8.

_Knight Kitten_, below, was made this way: the Pixel Art Game Skill, the brief from Principle 8, and a few rounds of feedback on the look. Click it to play.

## References

1.   Arne Jansson. [Pixel Art tutorial](https://www.androidarts.com/pixtut/pixelart.htm).
2.   azagaya. [Laigter](https://github.com/azagaya/laigter). GPL-3.0.
3.   Daniel Linssen. [m5x7](https://managore.itch.io/m5x7) and [m6x11](https://managore.itch.io/m6x11).
4.   Daniel White. [sprite-stacking](https://github.com/danielwh2/sprite-stacking). MIT.
5.   Derek Yu. [Pixel Art Tutorial](https://www.derekyu.com/makegames/pixelart.html).
6.   Gamezxz. [pixel-art-studio](https://github.com/Gamezxz/pixel-art-studio). MIT.
7.   Glenn Fiedler. [Fix Your Timestep!](https://gafferongames.com/post/fix_your_timestep/)
8.   Godot Engine. [Multiple resolutions](https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html).
9.   Hugo-Dz. [Pixel Snapper](https://github.com/Hugo-Dz/spritefusion-pixel-snapper). MIT.
10.   Igara Studio. [Aseprite](https://www.aseprite.org/).
11.   Jason McGhee. [Building Real-Time Global Illumination](https://jason.today/gi).
12.   jenissimo. [How to Tame Your AI Pixel Art](https://dev.to/jenissimo/how-to-tame-your-ai-pixel-art-3pk5).
13.   jenissimo. [unfake.js](https://github.com/jenissimo/unfake.js). MIT.
14.   JorenJoestar. [Pixel Art Filtering](https://jorenjoestar.github.io/post/pixel_art_filtering).
15.   KennethJAllen. [proper-pixel-art](https://github.com/KennethJAllen/proper-pixel-art). MIT.
16.   Lospec. [Palette List](https://lospec.com/palette-list).
17.   Lucas Pope. [Lucas Pope on Return of the Obra Dinn's art style](https://blog.playstation.com/archive/2019/10/17/lucas-pope-on-return-of-the-obra-dinns-art-style). PlayStation Blog, 2019.
18.   Maddy Thorson. [Celeste and TowerFall Physics](https://maddymakesgames.com/articles/celeste_and_towerfall_physics).
19.   mankidev. [codixel](https://github.com/mankidev/codixel). MIT.
20.   Michael Azzi. [Pixel Logic](https://michafrar.gumroad.com/l/pixel-logic).
21.   Noel Berry and Maddy Thorson. [Celeste player code](https://github.com/NoelFB/Celeste).
22.   Pedro Medeiros. [Consistency](https://saint11.art/blog/consistency/).
23.   Pedro Medeiros. [Pixel art tutorials](https://saint11.art/blog/pixel-art-tutorials/).
24.   Pedro Medeiros. [Scaling pixel art](https://saint11.art/blog/scaling/).
25.   Pedro Medeiros. [Thoughts on low resolution](https://saint11.art/blog/thoughts_on_low_resolution).
26.   Phaser. [Phaser 4 Pixel Art Guide](https://github.com/phaserjs/phaser/tree/master/docs/Phaser%204%20Pixel%20Art%20Guide). MIT.
27.   Siilwyn. [awesome-pixel-art](https://github.com/Siilwyn/awesome-pixel-art). CC0.
28.   Slow Rush Games. [Pixel Perfect Rendering](https://www.slowrush.dev/news/pixel-perfect-rendering/).
29.   Slynyrd. [Pixelblog 1: Color Palettes](https://www.slynyrd.com/blog/2018/1/10/pixelblog-1-color-palettes).
30.   Slynyrd. [Pixelblog 8: Intro to Animation](https://www.slynyrd.com/blog/2018/8/19/pixelblog-8-intro-to-animation).
31.   Slynyrd. [Pixelblog 23: Parallax Scrolling](https://www.slynyrd.com/blog/2019/11/12/pixelblog-23-parallax-scrolling).
32.   Surma. [Ditherpunk](https://surma.dev/things/ditherpunk/).
33.   t3ssel8r. [Crafting a Better Shader for Pixel Art Upscaling](https://www.youtube.com/watch?v=d6tp43wZqps).
34.   TakWolf. [Fusion Pixel Font](https://github.com/TakWolf/fusion-pixel-font). OFL-1.1.
35.   with-pebbly. [aseprite-ai-artist](https://github.com/with-pebbly/aseprite-ai-artist). MIT.
36.   xikhar. [Emberwick demo](https://xikhar.github.io/emberwick-demo/).
37.   xikhar. [pixelcore](https://github.com/xikhar/pixelcore). MIT.
