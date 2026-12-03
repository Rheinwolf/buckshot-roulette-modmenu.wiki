The **Graphics** row in the mod menu (F1) opens a page of its own. It can make the game much sharper,
up to a 4K picture and more, or keep its original look. Available since mod version **v1.1.0**,
1440p, 2160p and the separate supersampling setting since **v1.2.0**.

![Graphics page](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics.png)

*Example values.*

## How to use it

- **Click** a setting to switch to the next value, **right-click** to go back to the previous one. The
  values repeat in a circle, so the left mouse button alone reaches every value.
- Every change shows up right away, without a restart.
- **[ RESET ]** puts everything back to the game's original look. **[ BACK ]** returns to the main page.
- The bottom of the page always shows the current frame rate and the 3D resolution.
- The settings are saved and applied again at the next start.

## Settings

| Setting | Values | What it does |
|---|---|---|
| **3D resolution** | **Original**, 720p, 1080p, 1440p, 2160p, Native | The resolution the 3D scene is rendered at. *Original* is the game's 960×540. *Native* is your screen. 1440p and 2160p (4K) also work on a smaller screen: the scene is rendered larger and scaled down. As soon as this is not *Original*, texts and menus are drawn sharp at window resolution too. |
| **Supersampling** | **Off**, 125 %, 150 %, 200 % | Multiplies the 3D resolution you picked, renders that and scales it down, for the cleanest edges. Very demanding. Also works with *Original*: 200 % renders 1920×1080 and keeps the pixel look. |
| **Upscaling** | **Bilinear**, FSR 1.0 | How the 3D picture is scaled up when it is smaller than the window (for example 720p on a 1440p monitor). FSR 1.0 is sharper. No effect at native resolution or above. |
| **MSAA** | **Off**, 2x, 4x, 8x | Smooths the edges of 3D objects. Costs a lot of performance. |
| **FXAA** | **Off**, On | Smooths edges as a post effect. Barely costs anything, the picture gets a little softer. |
| **TAA** | **Off**, On | Smooths edges and flickering over several frames. Can smear in motion. |
| **Texture filter** | **Original**, Bilinear, Trilinear, Anisotropic 2x, 4x, 8x, 16x | *Original* keeps the game's mix of pixel-sharp and smooth textures. The other values apply one filter to all 3D textures. Anisotropic filtering keeps textures sharp at flat angles, for example the table. |
| **Retro filter** | **On**, Off | The game's own color reduction. It is on by default, like in the original. Turn it off for smooth color gradients. |
| **FPS display** | **Off**, On | Shows the frame rate and the current 3D resolution in the top right, also while you play. |

**Bold** = the game's original look and the default.

## What the 3D resolution means on your monitor

| Monitor | 1440p | 2160p | Maximum |
|---|---|---|---|
| 1920×1080 | 2560×1440 | **3840×2160 (4K)** | 3840×2160 (4K) |
| 2560×1440 | 2560×1440 (= Native) | **3840×2160 (4K)** | 5120×2880 (5K) |
| 3840×2160 | 2560×1440 (scaled up) | 3840×2160 (= Native) | 7680×4320 (8K) |

The game runs on Godot 4.1, which renders the 3D scene at most at **twice your screen resolution per
side** (four times the pixels). That is the *Maximum* column, reached for example with *Native* and
supersampling 200 %. If resolution and supersampling together ask for more, the mod uses the maximum and
the FPS display adds **(MAX)**, for example 2160p with supersampling 150 % on a 1440p screen. Godot 4.1 has
no SMAA; for even smoother edges, add MSAA, FXAA or TAA.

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
| As sharp as possible on a strong graphics card | Native, supersampling 200 %, MSAA 4x, anisotropic 16x |
| Sharper on weak or integrated graphics | 720p or 1080p, FSR 1.0, FXAA on |
| Smooth colors without the retro look | Retro filter off |

## Performance

Higher settings cost performance, and the game itself is already demanding in some rooms. On weak or
integrated graphics, *Native* or more can cut the frame rate in half. Turn on the **FPS display** to see
what a setting costs on your PC. If the game stutters, turn supersampling off first, then lower the 3D
resolution, then MSAA.

## Good to know

- The graphics settings only change how the game is drawn on your own screen. They **never affect the
  leaderboard**.
- They also stay active in **multiplayer**, where the menu itself is off. To change them, go back to
  single-player.
- The mod uses Godot's own render settings and shows or hides the game's own color reduction filter. It
  does not change the game's settings file or any game file.
- Settings from v1.1.0: the old resolution values **150 %** and **200 %** become **Native** with
  supersampling 150 % or 200 %.
- Settings from v1.0.x: if you had **Sharp graphics** turned on, the mod moves that over to
  3D resolution **Native**.
