<!-- languages -->
**English** · [Eesti](Graphics-et) · [Русский](Graphics-ru) · [Español (Latinoamérica)](Graphics-es-419) · [Español (España)](Graphics-es) · [Français](Graphics-fr) · [Italiano](Graphics-it) · [日本語](Graphics-ja) · [한국어](Graphics-ko) · [Polski](Graphics-pl) · [Português](Graphics-pt) · [Deutsch](Graphics-de) · [Türkçe](Graphics-tr) · [Українська](Graphics-uk) · [简体中文](Graphics-zh-Hans) · [繁體中文](Graphics-zh-Hant)
<!-- /languages -->

The **Graphics** row in the mod menu (F1) opens a page of its own. It can make the game much sharper,
up to an 8K picture and more, or keep its original look. Available since mod version **v1.1.0**,
1440p, 2160p and the separate supersampling setting since **v1.2.0**, 2880p (5K), 3240p (6K), 4320p (8K)
and the render limit since **v1.3.0**, the three tabs with shadows, bloom, brightness, sharpening,
debanding, VSync and the FPS limit since **v1.4.0**, shadow resolution from 32 to 262144, movable FPS and shell displays and the debug log since **v1.5.0**.
Since **v1.6.0**, cheats and mods have pages of their own ([Cheats and mods](Cheats-and-mods)); the graphics
page is unchanged.

![Graphics page, QUALITY tab](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics.png)

<details>
<summary>The DETAILS and SCREEN tabs</summary>

![Graphics page, DETAILS tab](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-details.png)

![Graphics page, SCREEN tab](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-screen.png)
</details>

*Example values.*

## What the engine can do

The game's own engine with these settings turned all the way up, rendered at **15360×8640 (16K)**. Not a
single new texture or model: only what the installed game ships with.

[![The dealer's table, rendered at 15360x8640 and scaled down to 3840x2160](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)

![Left: the game's own 960x540 picture. Right: the same view, rendered at 15360x8640](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare.jpg)

![The dealer's face: 192x108 pixels in the original, 3072x1728 pixels with the mod](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-zoom.jpg)

<details>
<summary>More renders</summary>

![The player's view of the table](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-player-view.jpg)

![The player's view: original and mod side by side](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare-player-view.jpg)

![The dealer up close](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-dealer.jpg)

![The restroom](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-restroom.jpg)

![The defibrillator and the boombox](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-defibrillator.jpg)

![The club](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-club.jpg)

![A guest of the club](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-smoker.jpg)
</details>

How these were made:

- Each picture is **one frame of 15360×8640**, rendered on a GeForce RTX 3050 (6 GB, low profile) at about
  1 frame per second, then scaled down to 4K or 1080p, so every pixel you see is the average of 16 or 64
  rendered ones.
- Settings: texture filter anisotropic 16x, shadow resolution 16384, shadow filter Ultra, FXAA, debanding,
  retro filter off, bloom off (bloom would not have fit into 6 GB at this size). MSAA and TAA were off, as
  the [beta](#beta-render-limit) asks.
- Graphics memory: up to about 4.6 GB for the render, on top of what Windows and other programs already
  used: 5.6 of the card's 6 GB at the peak.
- The camera sits at the game's own camera positions. For these pictures the scene ran without the game's
  scripts, so nothing lies on the table and the click markers `[ ]` are always visible.
- The "original" side is the game's own 960×540 picture with its retro filter, enlarged without smoothing.
- In the game, the same size is 3D resolution **4320p** with supersampling **200 %** and render limit
  **8x** on a 1080p or 1440p screen (4x on a 4K screen). Expect about 1 FPS on a card like this.

## How to use it

- The page has three tabs: **QUALITY**, **DETAILS** and **SCREEN**. Click a tab to switch to it. A star
  (\*) next to a tab name means that at least one setting on that tab differs from the original.
- **Click** a setting to switch to the next value, **right-click** to go back to the previous one. The
  values repeat in a circle, so the left mouse button alone reaches every value.
- Every change shows up right away, without a restart.
- **[ RESET ]** puts everything on all three tabs back to the game's original look. **[ BACK ]** returns
  to the main page.
- The bottom of the page always shows the current frame rate and the 3D resolution.
- The settings are saved and applied again at the next start.

## Settings

**Bold** = the game's original look and the default.

### QUALITY

| Setting | Values | What it does |
|---|---|---|
| **3D resolution** | **Original**, 720p, 1080p, 1440p, 2160p (4K), 2880p (5K), 3240p (6K), 4320p (8K), Native | The resolution the 3D scene is rendered at. *Original* is the game's 960×540. *Native* is your screen. Values above your screen also work: the scene is rendered larger and scaled down. As soon as this is not *Original*, texts and menus are drawn sharp at window resolution too. |
| **Supersampling** | **Off**, 125 %, 150 %, 200 % | Multiplies the 3D resolution you picked, renders that and scales it down, for the cleanest edges. Very demanding. Also works with *Original*: 200 % renders 1920×1080 and keeps the pixel look. |
| **Render limit** | **2x**, 4x (beta), 8x (beta), 16x (beta) | How far the 3D resolution may go above your screen, per side. 2x is the engine's own limit. 4x, 8x and 16x are a beta that goes past it, see [Render limit: 2x or 4x-16x?](#render-limit-2x-or-4x-16x). **Turn off MSAA and TAA first**, or the game may freeze. Only has an effect when the 3D resolution is not *Original*. |
| **Upscaling** | **Bilinear**, FSR 1.0 | How the 3D picture is scaled up when it is smaller than the window (for example 720p on a 1440p monitor). FSR 1.0 is sharper. No effect at native resolution or above. |
| **MSAA** | **Off**, 2x, 4x, 8x | Smooths the edges of 3D objects. Costs a lot of performance and graphics memory. |
| **FXAA** | **Off**, On | Smooths edges as a post effect. Barely costs anything, the picture gets a little softer. |
| **TAA** | **Off**, On | Smooths edges and flickering over several frames. Can smear in motion. |

### DETAILS

| Setting | Values | What it does |
|---|---|---|
| **Texture filter** | **Original**, Bilinear, Trilinear, Anisotropic 2x, 4x, 8x, 16x | *Original* keeps the game's mix of pixel-sharp and smooth textures. The other values apply one filter to all 3D textures. Anisotropic filtering keeps textures sharp at flat angles, for example the table. |
| **Shadow resolution** | 32, 64, 128, 256, 512, 1024, 2048, **4096**, 8192, 16384, 32768, 65536, 131072, 262144 px | The size of the shadow map of the lights. Higher values give sharper shadow edges, but need more graphics memory and cost frame rate. At 2048 the edges get visibly jagged, below that most shadows fade away. The mod checks the largest texture your graphics card allows (16384 or 32768 on today's cards): above it, it uses that limit and adds "(MAX)" to the value. See [Shadow resolution in detail](#shadow-resolution-in-detail). |
| **Shadow filter** | Hard, Very low, **Low**, Medium, High, Ultra | How soft the shadow edges are. *Hard* has no softening at all. High and Ultra cost a lot of frame rate. |
| **Bloom** | **Off**, Low, High | A soft glow around bright lights and surfaces. Not part of the original look. |

### SCREEN

| Setting | Values | What it does |
|---|---|---|
| **Brightness** | 50 %, 70 %, 85 %, **100 %**, 115 %, 130 %, 150 %, 175 %, 200 % | Makes the 3D scene lighter or darker. Menus, texts and the mod's display stay as they are. The game's own fades still work on top. |
| **Sharpening** | **Off**, 25 %, 50 %, 75 %, 100 % | A sharpening filter on the 3D picture, for crisper edges and textures, also after FXAA or TAA. Menus and texts are not sharpened. Costs almost no frame rate. |
| **Retro filter** | **On**, Off | The game's own color reduction. It is on by default, like in the original. Turn it off for smooth color gradients. It sits right above debanding, which works best with it off. |
| **Debanding** | **Off**, On | Smooths visible color steps in dark gradients. Best together with retro filter off, because the retro filter adds its own color steps on purpose. |
| **VSync** | **On**, Off, Adaptive, Fast | *On* syncs to your monitor, no tearing. *Off* allows more FPS, but the picture can tear. *Adaptive* only tears when the frame rate drops below the monitor's rate. *Fast* (mailbox) has no tearing and less input delay; not every graphics driver supports it. |
| **FPS limit** | **Off**, 30, 60, 90, 120, 144, 165, 240 | Caps the frame rate. Less heat and fan noise, especially with VSync off. |
| **FPS display** | **Off**, Top right, Bottom right, Bottom center, Bottom left, Top left, Top center | Shows the frame rate and the current 3D resolution at the chosen spot, also while you play, for example `60 FPS - 1920X1080`. |
| **Shell display** | **Top left**, Top center, Top right, Bottom right, Bottom center, Bottom left | Where the [shell display](Using-the-mod#the-shell-display) (numbers, shell row and leaderboard line) sits during a match. On the right or in the center, its text lines up with that side. If the FPS display uses the same spot, it sits right above the shell display instead of covering it. |

## Shadow resolution in detail

Every lamp in the game draws its shadow into one shared texture, the **shadow map** (Godot calls it the
shadow atlas). The value you pick is its side length in pixels. The game splits that map into four
quarters and the quarters into slots: a big, close light gets a large slot, small and distant lights
share a quarter in up to 8 × 8 slots. At the original 4096, such a small slot is 64 × 64 pixels; at
16384 it is 256 × 256.

What you see (tested on the game's table, shadow filter *Hard*):

| Value | What happens |
|---|---|
| 32 - 1024 | Most shadows fade away. At 64 and 128, ring patterns ("shadow acne") show on the table. |
| 2048 | The shadows are back, with clearly jagged, blocky edges. |
| **4096** | The original. |
| 8192, 16384 | Sharper, cleaner shadow edges. |
| 32768 and up | Only sharper on a graphics card that allows such a big texture (see below). Otherwise it looks exactly like the card's limit. |

Values below 32 are not offered: a slot would get less than 2 pixels, the engine then fails on every
frame and the picture goes black.

### The automatic check: "(MAX)"

A graphics card can only create textures up to a certain size per side. At every start the mod asks the
card for that limit:

| Graphics cards (as of 2026) | Largest texture |
|---|---|
| Intel (integrated and Arc), AMD Radeon | 16384 |
| NVIDIA GeForce, up to the RTX 5090 | 32768 |

No graphics card for PCs allows more than 32768 today (source:
[Vulkan Hardware Database](https://vulkan.gpuinfo.org/displaydevicelimit.php?name=maxImageDimension2D&platform=windows)).
If you pick more than your card allows, the mod uses the card's limit and adds **(MAX)** to the value,
for example `65536 PX (MAX)`. Nothing breaks. And if a card that allows bigger textures comes out one
day, the bigger values simply work on it, without a mod update.

### Graphics memory

The shadow map needs 2 bytes per pixel. The mod gives the map of the sun-like (directional) lights the
same size; if a scene uses it, the memory doubles:

| Value | One shadow map | Both maps |
|---|---|---|
| 4096 | 32 MB | 64 MB |
| 8192 | 128 MB | 256 MB |
| 16384 | 512 MB | 1 GB |
| 32768 | 2 GB | 4 GB |
| 65536 | 8 GB | 16 GB |
| 131072 | 32 GB | 64 GB |
| 262144 | 128 GB | 256 GB |

So 131072 would already need a server graphics card with lots of memory, and 262144 more memory than any
graphics card has today. If a card allows a size but runs out of memory, the shadows can break or the
game can hang, like with the [beta render limit](#beta-render-limit). Then set the value lower again.
## What the 3D resolution means on your monitor

| Monitor | 2160p | 4320p | Highest with render limit 2x | Highest in the beta |
|---|---|---|---|---|
| 1920×1080 | 3840×2160 (4K) | 3840×2160 (MAX) with 2x, 7680×4320 with 4x | 3840×2160 (4K) | 15360×8640 (16K) with 8x |
| 2560×1440 | 3840×2160 (4K) | 5120×2880 (MAX) with 2x, 7680×4320 with 4x | 5120×2880 (5K) | 15360×8640 (16K) with 8x |
| 3840×2160 | 3840×2160 (= Native) | 7680×4320 (8K) | 7680×4320 (8K) | 15360×8640 (16K) with 4x |

The game runs on Godot 4.1, which renders the 3D scene at most at **twice your screen resolution per
side** (four times the pixels). With render limit 2x, that is the most you get, reached for example with
*Native* and supersampling 200 %. If resolution and supersampling together ask for more than the render
limit allows, the mod renders as much as it allows and the FPS display adds **(MAX)**, for example
2160p with supersampling 150 % on a 1440p screen. The *Highest in the beta* column is 4320p with
supersampling 200 % and the render limit it needs. Godot 4.1 has no SMAA; for even smoother edges, add
MSAA, FXAA or TAA.

## Render limit: 2x or 4x-16x?

The render limit decides how much bigger than your screen the 3D picture may get, **per side**. It only
matters when 3D resolution and supersampling together ask for more than twice your screen. The page shows
the same explanation under the setting.

- **2x** (default) is what the game's engine can do on its own: up to twice the width and twice the height
  of your screen, so four times the pixels. Safe and stable on every PC.
- **4x, 8x and 16x** are a **beta** of the mod: up to 4, 8 or 16 times per side. The mod renders the scene
  into a hidden, much larger picture and scales it down into the window. Edges and fine details get even
  cleaner, but it is **extremely demanding** and meant for strong graphics cards. Turn off MSAA and TAA
  first.

Example on a **1080p screen** (1920×1080):

| Render limit | Largest 3D picture | Needed for |
|---|---|---|
| **2x** | 3840×2160 (4K) | up to 2160p, or 1080p with 200 % supersampling |
| 4x (beta) | 7680×4320 (8K) | 4320p, or 2160p with 200 % supersampling |
| 8x (beta) | 15360×8640 (16K) | 4320p with 200 % supersampling, the highest the mod offers |
| 16x (beta) | same as 8x here | only on screens smaller than 1080p, for example 1366×768 |

So the render limit is a safety cap: leave it at 2x unless you really want to go higher.

## Beta render limit

Render limit **4x**, **8x** and **16x** go past the engine's 2x. The window then stops drawing 3D itself.
A hidden picture 2, 4 or 8 times the size of your screen picture renders the scene at up to 2x again, and
a filter averages it back down into the window. The game's own screen effects, like the retro filter,
still lie on top. Clicks work as usual. Shadows, brightness, bloom, sharpening and debanding work in the
beta too.

- **It is a beta and extremely demanding.** Meant for testing what a strong graphics card can do. An
  integrated Intel GPU managed about 1 FPS at 10240×5760, a GeForce RTX 3050 (6 GB) about 1 FPS at
  15360×8640 (see [What the engine can do](#what-the-engine-can-do)).
- **The highest picture is 15360×8640 (16K):** 4320p with 200 % supersampling. The render limit it needs
  depends on your screen: 4x on a 4K screen, 8x on 1080p and 1440p, 16x on smaller screens such as
  1366×768. If the render limit is lower, the mod renders as much as it allows and the FPS display adds
  **(MAX)**. Godot 4.1 also clamps every 3D picture to 16384 pixels per side, on every graphics card.
- **Turn off MSAA and TAA before you go above 2x.** The page itself reminds you. They work in the beta
  too, but multiply the graphics memory. Measured on an integrated Intel GPU:

  | Per pixel of the 3D picture | Graphics memory |
  |---|---|
  | Without MSAA and TAA | about 26 bytes |
  | 8x MSAA | about 102 bytes more |
  | TAA | about 53 bytes more |

  At 15360×8640 that is about 3.5 GB without MSAA and about 17 GB with 8x MSAA. Other cards differ: a
  GeForce RTX 3050 needed up to about 4.6 GB at 15360×8640 with FXAA and shadow resolution 16384, without MSAA,
  TAA and bloom.
- **When the graphics memory runs out, the game freezes.** Godot cannot catch that. Press Ctrl+Alt+Del,
  open the Task Manager and end the game there.
- **Crash guard:** if the game does not end cleanly while the beta is on, the next start goes back to
  render limit 2x and shows `RENDER LIMIT BACK TO 2X: THE LAST GAME DID NOT END CLEANLY`. All other
  settings stay as they were.

## Other aspect ratios

On 16:10, 21:9 or other screens, the game always shows a 16:9 picture and fills the rest of the screen with black bars. The resolution
values refer to the height of that 16:9 picture. On a 1920×1200 screen, for example, the picture is
1920×1080, so everything works like on a 1080p screen.

## Suggestions

| You want | Try |
|---|---|
| The original look | **[ RESET ]** |
| The original pixel look, but with clean edges | Original, supersampling 200 % |
| Sharper, but still close to the original | Native, retro filter on, texture filter original |
| Very sharp on a strong graphics card | Native, supersampling 200 %, MSAA 4x, anisotropic 16x, sharpening 25 % |
| As sharp as the game can go (beta, top graphics cards only) | 4320p, supersampling 200 %, render limit 8x (4x on a 4K screen), MSAA off, TAA off, FXAA on |
| Sharper on weak or integrated graphics | 720p or 1080p, FSR 1.0, FXAA on, sharpening 50 % |
| Crisper shadows | Shadow resolution 8192, shadow filter medium or high |
| Blocky retro shadows | Shadow resolution 2048, shadow filter hard |
| A little more FPS on a weak PC | Shadow resolution 2048 (below that most shadows disappear) |
| The displays out of the way | Shell display and FPS display at the bottom, for example bottom left and bottom right |
| Smooth colors without the retro look | Retro filter off, debanding on |
| The dark rooms easier to see | Brightness 130 % or 150 % |
| A quieter, cooler PC | FPS limit 60 (or your monitor's rate) |

## Performance

Higher settings cost performance, and the game itself is already demanding in some rooms. On weak or
integrated graphics, *Native* or more can cut the frame rate in half. Turn on the **FPS display** to see
what a setting costs on your PC. If the game stutters, set the render limit back to 2x first, then turn
supersampling off, then lower the 3D resolution, then MSAA, then the shadow resolution and shadow filter.
Brightness, sharpening, debanding, VSync and the FPS limit cost almost nothing.

## Good to know

- The graphics settings only change how the game is drawn on your own screen. They **never affect the
  leaderboard or the Steam achievements**.
- They also stay active in **multiplayer**, where the menu itself is off. To change them, go back to
  single-player.
- The mod uses Godot's own render settings (render scale, anti-aliasing, texture filters, shadow map size
  and filter, the scene's exposure and glow, debanding, VSync, frame rate cap) and shows or hides the
  game's own color reduction filter. Sharpening is a small screen shader of the mod that lies over the 3D
  picture only. For the beta render limit it adds a hidden picture of its own. It does not change the
  game's settings file or any game file.
- **Not offered:** ambient occlusion (SSAO, SSIL), screen-space reflections and a glow without bloom were
  tested on the game's scenes and change nothing visible there. The field of view cannot be changed,
  because the game sets it itself every frame.
- Settings from older versions are kept; new settings start at the original. An FPS display that was "on" before v1.5.0 stays in the top right.
- Settings from v1.1.0: the old resolution values **150 %** and **200 %** become **Native** with
  supersampling 150 % or 200 %.
- Settings from v0.9.9 to v1.0.5: if you had **Sharp graphics** turned on, the mod moves that over to
  3D resolution **Native**.
