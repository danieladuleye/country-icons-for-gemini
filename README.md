# Start Your Own Country! Icon job for Gemini

A bright toy city builder on Roblox: you are a giant and build your own little country on an island. The game needs 38 icons for its shop, its Roblox purchase windows and its badges.

![Style sheet](STYLE_SHEET.png)

## The style, in short

- Glossy stylised 3D toys: chunky, rounded, thick bevels, soft painted textures. Never flat vector art, never realistic.
- Very bright, saturated colours. One soft light from the top left.
- One thick, even, dark navy outline (`#03032E`) round the whole object, none inside it.
- One clear idea per icon, readable at 60 pixels. The object fills 88% of the square.
- Money is always green banknotes with white bands. Never coins.
- No floor, no platform, no scene, no glow, no border. Plain light grey background (`#E8ECF2`), it gets cut away later.
- No words. Only the few icons that need a number have one: `2x`, `3x`, `+30`, `x5`.
- No real countries, flags, brands or people.

## How to do it

1. Open [PROMPTS.md](PROMPTS.md). Every block has a reference picture and a prompt.
2. In Gemini, start a new chat, choose picture creation, attach `STYLE_SHEET.png` and the reference picture of that block (`references/<name>.png`), and paste the prompt.
3. Stay in the same chat for the next icons, so they look like one set. Attach the style sheet again after about eight pictures.
4. Not good yet? Answer with one of the lines below instead of starting over.
5. Save the picture under the name in the block, 1024x1024 PNG.

Good follow-up lines:

- `Same picture, but the object bigger: it must almost touch the edges.`
- `Fewer and bigger shapes. I can't read it at 60 pixels.`
- `Make it look like the 3D toys in the style sheet, not like a flat drawing.`
- `The navy outline must be thicker, even, and closed all the way round.`
- `Remove the floor, the shadow and every small detail in the background.`

## What each picture is used for

| Group | In the game shop | In the Roblox purchase window | Size on Roblox |
|---|---|---|---|
| Game passes, packs, rods, boosts, boxes | yes | yes | 512x512 |
| Cash, merchant deal | no | yes | 512x512 |
| Badges | no | shown on the game page | 512x512, cut to a circle |

Roblox shows many of these pictures in a circle, so nothing important belongs in the corners.

The gift versions of the game passes need no picture of their own: they are the same icon with a small present in the corner, added afterwards.

## Folders

- `references/` one picture per icon, to attach to Gemini
- `renders/` every single toy with a clear background, if you need one alone
- `already_done/` finished icons that stay as they are: both luck clovers and the special buildings. Also good as extra style examples.
