# Start Your Own Country! Icons for Gemini to make

**The job:** remake the 33 old flat icons of this game as polished 3D toy icons, one picture per icon. Everything needed is on this page: the rules, the exact settings, and a ready prompt for every icon.

**The game:** a bright toy city builder on Roblox. You are a giant and build your own little country on an island. The icons are for its shop, for the Roblox windows where people buy things, and for its badges.

![Style sheet](STYLE_SHEET.png)

## 1. How to do it

1. Open Gemini and choose picture creation, with the best picture model on offer.
2. Paste the **Instructions** from part 2 as the first message, together with `STYLE_SHEET.png`. (Or save them as a Gem.)
3. Go through the icons in part 5. For each one attach the pictures it names and paste its prompt.
4. Check the result with the list in part 4. If something fails, use a repair line. Don't accept "almost".
5. Save it under the file name in the block.
6. Start a new chat after about eight icons, with the instructions and the style sheet again, so the look doesn't drift.

Gemini can't be trusted to open pictures from a link: download them (green **Code** button, **Download ZIP**) and attach them.

## 2. Instructions (paste this first)

```text
You are the icon artist of a Roblox game called "Start Your Own Country!", a bright toy city builder. You make its icons one by one. All of them must look like one set, made by one skilled 3D artist by hand.

For every icon you get: (1) the style sheet, (2) a picture of the real 3D models from the game, (3) sometimes the old flat icon you replace. The style sheet decides HOW it looks. The models decide the shapes and colours of the things. The old icon only tells the idea.

Rules that always hold:
- One picture per answer, square, 1024x1024. No variations in a grid, no mockups, no several sizes.
- Glossy stylised 3D toy render: chunky, rounded, thick bevels, soft hand painted textures. Not flat vector art, not realistic, not clay, not plastic brick toys.
- One idea per icon, at most 3 big things that overlap into one tight group with one clear outer shape.
- One even dark navy outline (#03032E) round the outside of the group. No outlines inside it.
- Empty flat background #E8ECF2. No floor, platform, cast shadow, glow, light rays, sparkles, bokeh, frame or border.
- Money is always green banknotes with white paper bands. Never coins.
- No words. Only when the prompt names a number, exactly that number and nothing else.
- No real countries, flags, brands, logos or people.

It must not look like a typical AI picture. So: no melted or merged parts, no random extra details, no crooked windows or doors, no wrong number of wheels, legs or fingers, no gradients of purple and orange over everything, no plastic shine on every surface, no pointless swirls. Straight things are straight, round things are round, both sides of a symmetric thing match, and everything is properly attached.

Before you answer, look at your picture at 60 pixels wide. If one can't tell what it is, make it simpler and bigger. When I ask for a change, change only that and keep the rest.
```

## 3. Exact settings

| Setting | Value |
|---|---|
| Format | PNG, 1024x1024, square 1:1 |
| Object size | 88% of the square, centred, nothing cut off |
| Camera | 3/4 view, turned 30 degrees, from 25 degrees above, nearly no perspective |
| Light | one soft warm light from the top left, cooler shade on the right |
| Outline | `#03032E`, 18 pixels, outside only, closed |
| Background | flat `#E8ECF2`, cut away later |
| Money green | `#3DDC84` notes, `#1E9E57` shade, `#FFFFFF` bands |
| Gold | `#FFC928`, shade `#E8920C` |
| Red | `#F03A2E` |
| Blue | `#2FA8FF` |
| Grass | `#6EDB3A`, earth `#B9743A` |
| Purple | `#8B4DFF` |
| Numbers | fat rounded white 3D characters, same outline, bottom right corner, a third of the width |
| Things in one icon | 1 to 3 |
| Must be readable at | 60 pixels |

Roblox shows passes, products and badges in a circle, so nothing important belongs in the corners.

## 4. Check every picture

- [ ] Looks like it belongs on the style sheet
- [ ] I know what it is at 60 pixels
- [ ] It nearly fills the square, nothing is cut off
- [ ] The navy outline is even and closed
- [ ] The background is empty and flat
- [ ] Nothing is melted, floating, crooked or doubled
- [ ] Only the number that was asked for, spelled right

Repair lines, one at a time:

- `Same picture, but bigger: the group must fill 88% of the square.`
- `Fewer and bigger shapes. I can't read it at 60 pixels.`
- `This looks flat. Make it a glossy 3D toy render like the style sheet.`
- `The outline must be 18 pixels, even, and closed all the way round.`
- `Remove the floor, the shadow, the glow and the sparkles. Flat #E8ECF2 only.`
- `The [part] is melted. Rebuild it exactly like in the reference picture.`
- `Wrong writing. It must say exactly "[number]" and nothing else.`

## Not needed

- **Cash icons**: the game keeps the ones it has.
- **Luck clovers** and the special buildings: finished, see `already_done/`. They are good extra examples of the style.
- **Gift versions** of the passes: the same icon with a small present in the corner, added afterwards.

## Folders

| Folder | What is in it |
|---|---|
| `references/` | one picture per icon with the game's models for it |
| `old_icons/` | the old flat icons that get replaced |
| `renders/` | all 281 assets of the game, each one named, on a clear background. See [ASSETS.md](ASSETS.md) |
| `already_done/` | finished icons |

## The list

| Nr | Icon | Save as | Replaces |
|---|---|---|---|
| 1 | Sandbox | `Sandbox.png` | `old_icons/Sandbox.png` |
| 2 | Royal Crown | `Vip.png` | `old_icons/Vip.png` |
| 3 | Double Tax | `DoubleTax.png` | `old_icons/DoubleTax.png` |
| 4 | Royal Architect | `Architect.png` | `old_icons/Architect.png` |
| 5 | Busy Harbour | `FastBoats.png` | `old_icons/FastBoats.png` |
| 6 | Free Building | `FreeBuild.png` | `old_icons/FreeBuild.png` |
| 7 | Starter Pack | `StarterPack.png` | `old_icons/StarterPack.png` |
| 8 | Space Pack | `SpacePack.png` | `old_icons/SpacePack.png` |
| 9 | Pirate Pack | `PiratePack.png` | `old_icons/PiratePack.png` |
| 10 | Royal Pack | `RoyalPack.png` | `old_icons/RoyalPack.png` |
| 11 | Big City Pack | `CityPack.png` | `old_icons/CityPack.png` |
| 12 | Fun Fair Pack | `FunPack.png` | `old_icons/FunPack.png` |
| 13 | Winter Pack | `SnowPack.png` | `old_icons/SnowPack.png` |
| 14 | Animal Pack | `AnimalPack.png` | `old_icons/AnimalPack.png` |
| 15 | Star Rod | `RodStar.png` | `old_icons/RodStar.png` |
| 16 | Rocket Rod | `RodRocket.png` | `old_icons/RodRocket.png` |
| 17 | Double Tax for 30 min | `TaxBoost.png` | `old_icons/TaxBoost.png` |
| 18 | Full Ferry | `FullFerry.png` | `old_icons/FullFerry.png` |
| 19 | Land Deed | `LandDeed.png` | `old_icons/LandDeed.png` |
| 20 | Start a Show | `StartShow.png` | `old_icons/StartShow.png` |
| 21 | Start an Event | `StartEvent.png` | `old_icons/StartEvent.png` |
| 22 | Call the Merchant | `CallMerchant.png` | `old_icons/CallMerchant.png` |
| 23 | 3x Welcome Back | `AwayTimes.png` | `old_icons/AwayTimes.png` |
| 24 | Big Box | `Crate1.png` | `old_icons/Crate1.png` |
| 25 | 5 Big Boxes | `Crate5.png` | `old_icons/Crate5.png` |
| 26 | Christmas Box | `Present1.png` | new |
| 27 | 5 Christmas Boxes | `Present5.png` | new |
| 28 | Merchant deal (one picture for all four) | `MerchantDeal.png` | `old_icons/MerchantDeal.png` |
| 29 | Land Ahoy! | `BadgeWelcome.png` | `old_icons/BadgeWelcome.png` |
| 30 | Town | `BadgeTown.png` | `old_icons/BadgeTown.png` |
| 31 | City | `BadgeCity.png` | `old_icons/BadgeCity.png` |
| 32 | Empire | `BadgeEmpire.png` | `old_icons/BadgeEmpire.png` |
| 33 | King of Fish | `BadgeGoldenFish.png` | `old_icons/BadgeGoldenFish.png` |

# 5. The prompts

## Game passes

### 1. Sandbox

<img src="references/Sandbox.png" width="260"> <img src="old_icons/Sandbox.png" width="130">

Attach: `STYLE_SHEET.png`, `references/Sandbox.png`, `old_icons/Sandbox.png`

The reference shows: Modern House, Round Tree, Mountain Range, Candy House

Save as: `Sandbox.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Sandbox". It shows a small floating chunk of green grass land (green top, brown earth below) packed with toys to build with: the modern white house in the middle, one round tree, one little snowy mountain behind it, and a big golden infinity sign leaning against the front. Feeling: everything is free and endless. Picture 2 shows, left to right and top to bottom: Modern House, Round Tree, Mountain Range, Candy House. TEXT: none. No letters or numbers anywhere.
```

### 2. Royal Crown

<img src="references/Vip.png" width="260"> <img src="old_icons/Vip.png" width="130">

Attach: `STYLE_SHEET.png`, `references/Vip.png`, `old_icons/Vip.png`

The reference shows: Royal rod, Gold Statue, Crown Fountain

Save as: `Vip.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Royal Crown". It shows one big fat golden king crown with round red velvet inside and a large blue diamond in front, and the purple and gold royal fishing rod from the reference stuck diagonally behind it. The crown is the hero and takes three quarters of the picture. Picture 2 shows, left to right and top to bottom: Royal rod, Gold Statue, Crown Fountain. TEXT: none. No letters or numbers anywhere.
```

### 3. Double Tax

<img src="references/DoubleTax.png" width="260"> <img src="old_icons/DoubleTax.png" width="130">

Attach: `STYLE_SHEET.png`, `references/DoubleTax.png`, `old_icons/DoubleTax.png`

The reference shows: Pile of banknotes

Save as: `DoubleTax.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Double Tax". It shows two thick bundles of green banknotes with white paper bands, stacked crosswise, a few notes flying off the top. Picture 2 shows, left to right and top to bottom: Pile of banknotes. TEXT: The only writing in the picture is "2x": big, fat, rounded white 3D characters with the same navy outline, tilted a little, in the bottom right corner, covering about a third of the width. No other letters.
```

### 4. Royal Architect

<img src="references/Architect.png" width="260"> <img src="old_icons/Architect.png" width="130">

Attach: `STYLE_SHEET.png`, `references/Architect.png`, `old_icons/Architect.png`

The reference shows: Townhouse, Pile of banknotes

Save as: `Architect.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Royal Architect". It shows the blue roofed house from the reference on the left, a thick bundle of green banknotes on the right, and one fat golden arrow that bends from the house over to the money. Meaning: sell a building and get all your money back. Picture 2 shows, left to right and top to bottom: Townhouse, Pile of banknotes. TEXT: none. No letters or numbers anywhere.
```

### 5. Busy Harbour

<img src="references/FastBoats.png" width="260"> <img src="old_icons/FastBoats.png" width="130">

Attach: `STYLE_SHEET.png`, `references/FastBoats.png`, `old_icons/FastBoats.png`

The reference shows: Island ferry, Citizens

Save as: `FastBoats.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Busy Harbour". It shows the green and white ferry from the reference racing towards us with a big white bow wave, three happy blocky citizens waving from the deck. Picture 2 shows, left to right and top to bottom: Island ferry, Citizens. TEXT: none. No letters or numbers anywhere.
```

### 6. Free Building

<img src="references/FreeBuild.png" width="260"> <img src="old_icons/FreeBuild.png" width="130">

Attach: `STYLE_SHEET.png`, `references/FreeBuild.png`, `old_icons/FreeBuild.png`

The reference shows: Cottage, Round Tree, Lamp, Flowers

Save as: `FreeBuild.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Free Building". It shows the small red roofed cottage, with the round tree growing right out of its roof, the street lamp through one corner and pink flowers on the chimney. Funny and tidy. Meaning: decorations go anywhere, even into houses. Picture 2 shows, left to right and top to bottom: Cottage, Round Tree, Lamp, Flowers. TEXT: none. No letters or numbers anywhere.
```

## Packs

### 7. Starter Pack

<img src="references/StarterPack.png" width="260"> <img src="old_icons/StarterPack.png" width="130">

Attach: `STYLE_SHEET.png`, `references/StarterPack.png`, `old_icons/StarterPack.png`

The reference shows: Candy House, Blossom Tree, Pile of banknotes

Save as: `StarterPack.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Starter Pack". It shows the candy house from the reference in the middle, a pink blossom tree behind it, a thick bundle of green banknotes in front. Picture 2 shows, left to right and top to bottom: Candy House, Blossom Tree, Pile of banknotes. TEXT: none. No letters or numbers anywhere.
```

### 8. Space Pack

<img src="references/SpacePack.png" width="260"> <img src="old_icons/SpacePack.png" width="130">

Attach: `STYLE_SHEET.png`, `references/SpacePack.png`, `old_icons/SpacePack.png`

The reference shows: Rocket Pad

Save as: `SpacePack.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Space Pack". It shows the red and white rocket from the reference taking off steeply, with a big orange flame and two round white smoke clouds under it. No launch pad. Picture 2 shows, left to right and top to bottom: Rocket Pad. TEXT: none. No letters or numbers anywhere.
```

### 9. Pirate Pack

<img src="references/PiratePack.png" width="260"> <img src="old_icons/PiratePack.png" width="130">

Attach: `STYLE_SHEET.png`, `references/PiratePack.png`, `old_icons/PiratePack.png`

The reference shows: Pirate Ship, Barrel, Crates

Save as: `PiratePack.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Pirate Pack". It shows the wooden pirate ship from the reference with black skull sails, big and round like a toy, with one wooden barrel in front. Picture 2 shows, left to right and top to bottom: Pirate Ship, Barrel, Crates. TEXT: none. No letters or numbers anywhere.
```

### 10. Royal Pack

<img src="references/RoyalPack.png" width="260"> <img src="old_icons/RoyalPack.png" width="130">

Attach: `STYLE_SHEET.png`, `references/RoyalPack.png`, `old_icons/RoyalPack.png`

The reference shows: Gold Statue, Hot Air Balloon, Candy House

Save as: `RoyalPack.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Royal Pack". It shows the shiny golden king statue from the reference in front, and the red, white and blue hot air balloon behind it on the right. Picture 2 shows, left to right and top to bottom: Gold Statue, Hot Air Balloon, Candy House. TEXT: none. No letters or numbers anywhere.
```

### 11. Big City Pack

<img src="references/CityPack.png" width="260"> <img src="old_icons/CityPack.png" width="130">

Attach: `STYLE_SHEET.png`, `references/CityPack.png`, `old_icons/CityPack.png`

The reference shows: Skyscraper, Glass Tower, Cinema

Save as: `CityPack.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Big City Pack". It shows the tall blue skyscraper and the round glass tower side by side, with the small red cinema with its popcorn bucket in front of them. Picture 2 shows, left to right and top to bottom: Skyscraper, Glass Tower, Cinema. TEXT: none. No letters or numbers anywhere.
```

### 12. Fun Fair Pack

<img src="references/FunPack.png" width="260"> <img src="old_icons/FunPack.png" width="130">

Attach: `STYLE_SHEET.png`, `references/FunPack.png`, `old_icons/FunPack.png`

The reference shows: Funfair, Giant Duck, Arcade, Hot Air Balloon

Save as: `FunPack.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Fun Fair Pack". It shows the purple ferris wheel with colourful cabins, and the big yellow rubber duck in front of it. Picture 2 shows, left to right and top to bottom: Funfair, Giant Duck, Arcade, Hot Air Balloon. TEXT: none. No letters or numbers anywhere.
```

### 13. Winter Pack

<img src="references/SnowPack.png" width="260"> <img src="old_icons/SnowPack.png" width="130">

Attach: `STYLE_SHEET.png`, `references/SnowPack.png`, `old_icons/SnowPack.png`

The reference shows: Snow Globe, Crystal Lamp, Pine Tree

Save as: `SnowPack.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Winter Pack". It shows the big snow globe with the red base from the reference with a tiny house and snow inside, one snowy pine tree behind it, one purple crystal beside it. Picture 2 shows, left to right and top to bottom: Snow Globe, Crystal Lamp, Pine Tree. TEXT: none. No letters or numbers anywhere.
```

### 14. Animal Pack

<img src="references/AnimalPack.png" width="260"> <img src="old_icons/AnimalPack.png" width="130">

Attach: `STYLE_SHEET.png`, `references/AnimalPack.png`, `old_icons/AnimalPack.png`

The reference shows: Alpaca, Ranch

Save as: `AnimalPack.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Animal Pack". It shows the cute white alpaca from the reference, only its head and neck, very big, fluffy hair, happy face, red blanket, with a small piece of wooden fence in front. Picture 2 shows, left to right and top to bottom: Alpaca, Ranch. TEXT: none. No letters or numbers anywhere.
```

## Fishing rods

### 15. Star Rod

<img src="references/RodStar.png" width="260"> <img src="old_icons/RodStar.png" width="130">

Attach: `STYLE_SHEET.png`, `references/RodStar.png`, `old_icons/RodStar.png`

The reference shows: Star rod

Save as: `RodStar.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Star Rod". It shows the navy, white and gold star fishing rod from the reference, laid diagonally from the bottom left (golden reel) to the top right (golden star tip), much shorter and fatter than the reference so that it fills the square. Picture 2 shows, left to right and top to bottom: Star rod. TEXT: none. No letters or numbers anywhere.
```

### 16. Rocket Rod

<img src="references/RodRocket.png" width="260"> <img src="old_icons/RodRocket.png" width="130">

Attach: `STYLE_SHEET.png`, `references/RodRocket.png`, `old_icons/RodRocket.png`

The reference shows: Rocket rod

Save as: `RodRocket.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Rocket Rod". It shows the red and white rocket fishing rod from the reference, laid diagonally from the bottom left (silver reel, red fins) to the top right (red rocket nose), much shorter and fatter than the reference so that it fills the square. Picture 2 shows, left to right and top to bottom: Rocket rod. TEXT: none. No letters or numbers anywhere.
```

## Boosts and server things

### 17. Double Tax for 30 min

<img src="references/TaxBoost.png" width="260"> <img src="old_icons/TaxBoost.png" width="130">

Attach: `STYLE_SHEET.png`, `references/TaxBoost.png`, `old_icons/TaxBoost.png`

The reference shows: Pile of banknotes

Save as: `TaxBoost.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Double Tax for 30 min". It shows one thick bundle of green banknotes with a fat glossy yellow lightning bolt in front of it. Picture 2 shows, left to right and top to bottom: Pile of banknotes. TEXT: The only writing in the picture is "2x": big, fat, rounded white 3D characters with the same navy outline, tilted a little, in the bottom right corner, covering about a third of the width. No other letters.
```

### 18. Full Ferry

<img src="references/FullFerry.png" width="260"> <img src="old_icons/FullFerry.png" width="130">

Attach: `STYLE_SHEET.png`, `references/FullFerry.png`, `old_icons/FullFerry.png`

The reference shows: Island ferry, Citizens

Save as: `FullFerry.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Full Ferry". It shows the green and white ferry from the front, its deck crowded with happy blocky citizens in colourful clothes. Picture 2 shows, left to right and top to bottom: Island ferry, Citizens. TEXT: The only writing in the picture is "+30": big, fat, rounded white 3D characters with the same navy outline, tilted a little, in the bottom right corner, covering about a third of the width. No other letters.
```

### 19. Land Deed

<img src="references/LandDeed.png" width="260"> <img src="old_icons/LandDeed.png" width="130">

Attach: `STYLE_SHEET.png`, `references/LandDeed.png`, `old_icons/LandDeed.png`

The reference shows: Canyon, Mountain Range

Save as: `LandDeed.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Land Deed". It shows a rolled out old paper scroll with a red wax seal and star at the bottom, and a little 3D square of green land with a red flag standing up out of the paper. Picture 2 shows, left to right and top to bottom: Canyon, Mountain Range. TEXT: none. No letters or numbers anywhere.
```

### 20. Start a Show

<img src="references/StartShow.png" width="260"> <img src="old_icons/StartShow.png" width="130">

Attach: `STYLE_SHEET.png`, `references/StartShow.png`, `old_icons/StartShow.png`

The reference shows: Stage

Save as: `StartShow.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Start a Show". It shows the round purple stage from the reference with its two black speakers, very simple, with a big golden star in the middle and two light beams. Picture 2 shows, left to right and top to bottom: Stage. TEXT: none. No letters or numbers anywhere.
```

### 21. Start an Event

<img src="references/StartEvent.png" width="260"> <img src="old_icons/StartEvent.png" width="130">

Attach: `STYLE_SHEET.png`, `references/StartEvent.png`, `old_icons/StartEvent.png`

The reference shows: Hot Air Balloon, Funfair

Save as: `StartEvent.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Start an Event". It shows a fat purple and yellow striped party popper that shoots out big paper streamers, round confetti and three golden stars to the top right. Picture 2 shows, left to right and top to bottom: Hot Air Balloon, Funfair. TEXT: none. No letters or numbers anywhere.
```

### 22. Call the Merchant

<img src="references/CallMerchant.png" width="260"> <img src="old_icons/CallMerchant.png" width="130">

Attach: `STYLE_SHEET.png`, `references/CallMerchant.png`, `old_icons/CallMerchant.png`

The reference shows: Merchant boat, Market Stall

Save as: `CallMerchant.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Call the Merchant". It shows the wooden merchant boat from the reference with a red and white striped awning, and one big golden hand bell in front on the right. Picture 2 shows, left to right and top to bottom: Merchant boat, Market Stall. TEXT: none. No letters or numbers anywhere.
```

### 23. 3x Welcome Back

<img src="references/AwayTimes.png" width="260"> <img src="old_icons/AwayTimes.png" width="130">

Attach: `STYLE_SHEET.png`, `references/AwayTimes.png`, `old_icons/AwayTimes.png`

The reference shows: Cottage, Pile of banknotes

Save as: `AwayTimes.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "3x Welcome Back". It shows a sleeping yellow crescent moon with a happy face, sitting on a pile of green banknote bundles. Picture 2 shows, left to right and top to bottom: Cottage, Pile of banknotes. TEXT: The only writing in the picture is "3x": big, fat, rounded white 3D characters with the same navy outline, tilted a little, in the bottom right corner, covering about a third of the width. No other letters.
```

## Boxes

### 24. Big Box

<img src="references/Crate1.png" width="260"> <img src="old_icons/Crate1.png" width="130">

Attach: `STYLE_SHEET.png`, `references/Crate1.png`, `old_icons/Crate1.png`

The reference shows: Big box, Big box, open

Save as: `Crate1.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Big Box". It shows the yellow cardboard box with white stars from the reference, its flaps open, warm yellow light and two golden stars coming out of it. The box fills the picture. Picture 2 shows, left to right and top to bottom: Big box, Big box, open. TEXT: none. No letters or numbers anywhere.
```

### 25. 5 Big Boxes

<img src="references/Crate5.png" width="260"> <img src="old_icons/Crate5.png" width="130">

Attach: `STYLE_SHEET.png`, `references/Crate5.png`, `old_icons/Crate5.png`

The reference shows: Big box, Big box, open

Save as: `Crate5.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "5 Big Boxes". It shows a pyramid of closed yellow cardboard boxes with white stars like the reference: three below, two on top, very close together so they fill the picture. Picture 2 shows, left to right and top to bottom: Big box, Big box, open. TEXT: The only writing in the picture is "x5": big, fat, rounded white 3D characters with the same navy outline, tilted a little, in the bottom right corner, covering about a third of the width. No other letters.
```

### 26. Christmas Box

<img src="references/Present1.png" width="260">

Attach: `STYLE_SHEET.png`, `references/Present1.png`

The reference shows: Christmas box

Save as: `Present1.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Christmas Box". It shows the Christmas present from the reference: red paper with golden stars, green lid with snowflakes, big golden bow. The present fills the picture. Picture 2 shows, left to right and top to bottom: Christmas box. TEXT: none. No letters or numbers anywhere.
```

### 27. 5 Christmas Boxes

<img src="references/Present5.png" width="260">

Attach: `STYLE_SHEET.png`, `references/Present5.png`

The reference shows: Christmas box

Save as: `Present5.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "5 Christmas Boxes". It shows a pyramid of Christmas presents like the reference, three below, two on top, in red, green and blue paper with golden bows, very close together. Picture 2 shows, left to right and top to bottom: Christmas box. TEXT: The only writing in the picture is "x5": big, fat, rounded white 3D characters with the same navy outline, tilted a little, in the bottom right corner, covering about a third of the width. No other letters.
```

## Merchant

### 28. Merchant deal (one picture for all four)

<img src="references/MerchantDeal.png" width="260"> <img src="old_icons/MerchantDeal.png" width="130">

Attach: `STYLE_SHEET.png`, `references/MerchantDeal.png`, `old_icons/MerchantDeal.png`

The reference shows: Merchant boat, Market Stall, Crates

Save as: `MerchantDeal.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Merchant deal (one picture for all four)". It shows a round wooden treasure chest, open, with a green present with a golden bow, a red apple and a small golden star looking out of it. Picture 2 shows, left to right and top to bottom: Merchant boat, Market Stall, Crates. TEXT: none. No letters or numbers anywhere.
```

## Badges

### 29. Land Ahoy!

<img src="references/BadgeWelcome.png" width="260"> <img src="old_icons/BadgeWelcome.png" width="130">

Attach: `STYLE_SHEET.png`, `references/BadgeWelcome.png`, `old_icons/BadgeWelcome.png`

The reference shows: RideSail, Palm Trees

Save as: `BadgeWelcome.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Land Ahoy!". It shows a tiny round sand island with one palm tree, and the little sail boat with the striped sail from the reference landing on it. Picture 2 shows, left to right and top to bottom: RideSail, Palm Trees. TEXT: none. No letters or numbers anywhere.
```

### 30. Town

<img src="references/BadgeTown.png" width="260"> <img src="old_icons/BadgeTown.png" width="130">

Attach: `STYLE_SHEET.png`, `references/BadgeTown.png`, `old_icons/BadgeTown.png`

The reference shows: Cottage, Family House, Round Tree

Save as: `BadgeTown.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Town". It shows the red roofed cottage and the blue roofed family house close together with one round green tree between them. Picture 2 shows, left to right and top to bottom: Cottage, Family House, Round Tree. TEXT: none. No letters or numbers anywhere.
```

### 31. City

<img src="references/BadgeCity.png" width="260"> <img src="old_icons/BadgeCity.png" width="130">

Attach: `STYLE_SHEET.png`, `references/BadgeCity.png`, `old_icons/BadgeCity.png`

The reference shows: Skyscraper, Glass Tower, Townhouse

Save as: `BadgeCity.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "City". It shows a tight group of three towers: the blue skyscraper in the middle, the round glass tower on the left, a smaller orange tower on the right. Picture 2 shows, left to right and top to bottom: Skyscraper, Glass Tower, Townhouse. TEXT: none. No letters or numbers anywhere.
```

### 32. Empire

<img src="references/BadgeEmpire.png" width="260"> <img src="old_icons/BadgeEmpire.png" width="130">

Attach: `STYLE_SHEET.png`, `references/BadgeEmpire.png`, `old_icons/BadgeEmpire.png`

The reference shows: Statue, Crown Fountain

Save as: `BadgeEmpire.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "Empire". It shows a round blue and green toy planet wearing a big golden king crown with red velvet, tilted a little. Picture 2 shows, left to right and top to bottom: Statue, Crown Fountain. TEXT: none. No letters or numbers anywhere.
```

### 33. King of Fish

<img src="references/BadgeGoldenFish.png" width="260"> <img src="old_icons/BadgeGoldenFish.png" width="130">

Attach: `STYLE_SHEET.png`, `references/BadgeGoldenFish.png`, `old_icons/BadgeGoldenFish.png`

The reference shows: King of Fish

Save as: `BadgeGoldenFish.png`

```text
Create ONE finished game icon. Square 1:1, 1024x1024 pixels, PNG. Attached picture 1 is the style sheet: copy its look exactly. Attached picture 2 shows the real 3D models from the game: keep their shapes, proportions and colours. Attached picture 3 is the old flat icon that you replace: take only its idea, never its flat drawing style. LOOK: glossy stylised 3D toy render, chunky rounded shapes, thick bevels, soft hand painted textures, very bright saturated colours. LIGHT: one soft warm light from the top left, softer cooler shade on the right side, small clean highlights. CAMERA: 3/4 view, object turned 30 degrees, seen from 25 degrees above, almost no perspective distortion. OUTLINE: one even dark navy outline (#03032E), 18 pixels thick, closed all the way round the outside of the whole group, none inside it. SIZE: the group is centred and fills 88 percent of the square, with nothing cut off. BACKGROUND: flat light grey #E8ECF2, completely empty: no floor, platform, cast shadow, glow, sparkles, frame, logo or watermark. CLARITY: at most 3 big things, readable at 60 pixels, no tiny details, every part really connected and physically possible. THE ICON: "King of Fish". It shows the fat golden fish with the crown from the reference, jumping out of a small blue splash. Picture 2 shows, left to right and top to bottom: King of Fish. TEXT: none. No letters or numbers anywhere.
```

