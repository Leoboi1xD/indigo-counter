<img src="logo.png" alt="" width="120" align="right">

# Indigo Counter

A [Geode](https://geode-sdk.org) mod for Geometry Dash on Windows: it shows how precise every click in a level has to be, with a frame window counter like in the videos of NaN GD.

- **It finds a run through the level by itself.** A pathfinder plays the level until it gets to the end. Then it makes the run easier, so that it's more like the run of a person.
- **Or you play the level yourself,** with checkpoints if you like, and the mod records your clicks.
- **Every click is measured** in the real game: earlier and later, one frame at a time.
- **You can watch the run** with the counter, rings in the level and one number for how precise it is.

## Download

**[Download the newest version](https://github.com/Leoboi1xD/indigo-counter/releases/latest/download/indigo.counter.geode)** ([what is new](https://github.com/Leoboi1xD/indigo-counter/releases))

1. You need Geometry Dash 2.2091 on Steam, with [Geode](https://geode-sdk.org) 6.1.0 or newer.
2. In the game, open Geode, choose to add a mod from a file, and pick the file that you have downloaded. The first time, Geode only shows a warning about mods from files: press the button once more after that.
3. Restart the game.

After that, the mod updates itself: when there is a new version, it tells you in the main menu and installs it if you want.

## How to use it

1. Start a level, pause it, and press this button on the right: <img src="counter-button.png" alt="the counter button" height="28">
2. Choose who plays the level:
   - ***Mod's Run* and *Find a Run*:** the mod looks for a run by itself. Most levels take less than a minute, also very hard ones.
   - ***My Macro* and *Record*:** you play it from the beginning. You can place and remove checkpoints with the keys and buttons of practice mode. After a death you go on from the last one.
3. When there is a run to the end, the mod measures every click of it. That usually takes less than a minute as well.
4. Now you see all numbers. Choose *Play* to watch the run with the counter.

## What the numbers mean

- **The counter** shows how many clicks have a window of 1 frame, 2 frames, and so on. One frame is 1/240 of a second. Letting go counts as well, if the moment matters.
- **The precision** is one number for the whole level. A higher number is harder. With this precision, a player needs 24 hours on average to beat the level.

## Good to know

- It works in classic levels, also with two players, but not in platformer levels.
- Some levels take the pathfinder much longer, and for a few it never finds a run. It asks you every 10 minutes if it should go on, and you can stop it at any time.
- The run that it finds can be another one than people play, and it can use a secret way. *New Run* looks for another one.
- What the mod plays doesn't count, and neither does what you play while you record: no attempts, no jumps, and the level isn't beaten.
- When the game starts, the mod asks GitHub for new versions. You can turn that off in its settings.

The look and the idea of the precision come from [NaN GD](https://nandl.pages.dev). NaN GD has nothing to do with this mod.
