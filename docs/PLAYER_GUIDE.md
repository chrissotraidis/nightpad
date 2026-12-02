# NightPad player guide

How to play NightPad once it is installed. Getting and installing the app is in the [README](../README.md#get-nightpad).

## Supported game

NightPad needs the **original Xbox release of 007: Nightfire** (Xbox title
`0x45410026`). It has been tested with one disc image: version 1, which
carries only the 30 fps (NTSC) movie set. The upstream engine project tests the
PAL disc. Other Xbox images that contain `default.xbe`, `Driving.xbe`,
`eurocom` and `driving` should prepare and import, but have not been
played through NightPad yet.

The PC, GameCube and PlayStation 2 versions of Nightfire are different games
and cannot be used.

## Playing

1. Open **⋯ → Start Game**. The original front end appears: create or pick a
   codename, choose a difficulty and play the campaign, or set up a
   multiplayer match with bots.
2. **Xbox Start** opens the game's own pause menu. **⋯** opens NightPad's menu
   and holds the game, its timers and its audio while it is open; closing the
   last NightPad screen resumes play.
3. **⋯ → Stop Game** ends the session and returns to NightPad. Finish any save
   in the game first: stopping does not save an unfinished mission.

The ⋯ menu groups **Display, Controls, Audio and Cheats**, then **Data & Saves**
and **Help & Feedback**, then **Start/Stop Game**. **Audio → Master Volume**
offers Muted, 25%, 50%, 75% and 100% for game and movie sound; the game's own
music and effects settings still apply inside that.

## Controls

### Touch

The default layout puts movement under the left thumb and looking under the
right, with the face buttons in Xbox order: **Y above, A below, X left, B
right**. On iPad, LT and RT sit above the sticks, the D-pad is at the left
edge, the A/B/X/Y diamond is in the right corner with Black and White above it,
and Start/Back are stacked at the right edge. Phones have their own layout.

A finger that starts on a stick, the D-pad or a trigger keeps that control even
if it slides past the edge, and a stick centres on wherever your thumb lands.

### Editing the layout

Open **⋯ → Controls → Touch Controls → Edit Layout…**:

- Tap a control to select it, drag to move it, and pinch or use the **Size**
  slider to resize it.
- The A/B/X/Y diamond, the Black/White pair and Start/Back move, resize and
  hide as one item, so their buttons always match.
- **Opacity** is one setting for the whole overlay.
- **Save** keeps the layout, **Cancel** discards your changes, and **Reset**
  restores the device default when you Save.

Phone and tablet layouts are stored separately. **Always Show** keeps the
overlay visible; **Auto-Hide** hides it while your controller is in use.

### Controllers

Apple's GameController supplies up to four controllers as players 1 to 4. An
Xbox controller has been tested on the iPad; other controllers that iOS
supports should work but are untested. **⋯ → Controls → Controller** shows how
many are connected and turns rumble on or off.

### Control schemes

New codenames start on the game's **Nightfire** scheme:

| Input | Action |
|---|---|
| Left stick | Move |
| Right stick | Look and aim |
| RT / LT | Fire / scope zoom |
| Y / A | Jump / crouch |
| X | Reload |
| White (LB) | Alternate fire |
| B, Black (RB) or D-pad right | Next weapon |
| D-pad left | Previous weapon |
| D-pad up / down | Next / previous gadget; zoom in / out while scoped |
| Back | Night vision |
| Start | Pause menu |

Codenames created before 0.2.0 keep their saved scheme (often Classic Bond)
until you change it in the game's **Controller Setup**. Driving has its own
original bindings. **⋯ → Help & Feedback → Control Guide** shows the mapping in
the app, and [CONTROL-SCHEMES](CONTROL-SCHEMES.md) and
[DRIVING-CONTROLS](DRIVING-CONTROLS.md) cover every scheme.

## Display and resolution

**⋯ → Display** offers:

| Setting | Options | Applies |
|---|---|---|
| Render Resolution | Original (640×480), 2× (1280×960), 3× (1920×1440), 4× (2560×1920) | At the next Start Game |
| Anti-Aliasing | Off, FXAA | Immediately |
| Aspect Ratio | Original 4:3, Widescreen 16:9 | Immediately |
| Field of View | 60° (Original), 70°, 80° | Immediately |

The game draws into a borderless window at the device's native resolution, and
the picture is fitted inside the screen's safe area. On a 4:3 iPad the original
aspect fills the screen; on wider screens 4:3 is pillarboxed and 16:9 uses the
game's own widescreen mode. Movies are the original 640×480 videos and are
scaled, not re-rendered.

What to know about resolution today:

- **Render Resolution changes take effect at the next start.** Stop the game and
  start it again after changing it.
- **The picture shrinking after the touch editor is fixed but awaiting device
  confirmation.** Earlier builds could shrink the game into the bottom-left
  corner after saving a touch layout. 0.2.0 locks the game window to landscape
  and re-aligns it whenever NightPad's menus close. If it happens again, Stop
  and Start the game and [report it](https://github.com/chrissotraidis/nightpad/issues).
- **3× and 4× have not been measured over long sessions.** They look right on
  an iPad Pro 12.9-inch (M2), but heat, battery use and frame pacing over an
  hour of play are unmeasured. Older devices and iPhones may need 2× or
  Original.
- **Not every combination has been checked.** Scoped weapons at every field
  of view, the driving HUD in 16:9 and notched phone screens have simulator
  evidence, not full device coverage.
- **High-resolution texture packs are not supported.** A `textures` folder
  does nothing yet.

## Cheats

**⋯ → Cheats** uses the game's own cheat switches. Everything is off by default:

- **Immortality** and **Unlimited Ammo** take effect during play.
- **All Weapons** gives every weapon and gadget from the next mission start.
- **Unlock All Content** opens every mission, difficulty and multiplayer option
  without changing your saves; turning it off hands back what you had earned.

Cheats do not apply to driving missions. The game's original Secret Unlocks and
multiplayer rules stay in its own menus.

## Saves and game data

- **⋯ → Data & Saves → Data & Save Status…** shows whether game data is ready
  and lists your saves.
- **Game Data** imports the prepared folder with the file picker, or from the
  app's **NightPad Import** folder in Files with **Import from NightPad
  Folder**. Importing never touches your saves. After a re-import, **Remove
  Previous Game Data** frees the old copy for that session.
- **Saves** shares your saves as a backup, imports a backup, or restores from
  the app's **Save Import** folder. Restoring asks before replacing a save with
  the same name and is available while the game is stopped.

Saves are written as a complete new file with a backup of the previous copy,
so an interrupted save keeps the last complete one.
