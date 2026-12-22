# Pulse

Beat-synced photo-reel desktop app for photographers. Pick a local song, confirm
the detected beat, select & order photos, set how they cut to the beat, frame each
shot for every social aspect ratio, and batch-export videos in multiple formats at
once.

# Requirements
- macOS 11 (Big Sur) or newer
- Apple Silicon Mac (M1 or later) — builds are arm64-only right now
- ~650 MB free disk for the app, plus room for exports
- A display of at least 1280×800

# What's new

The newest version is at the top. Download any version from the
[Releases page](https://github.com/Modgift-Media/Pulse-Public/releases).

## 0.4.5 beta (22 December 2026)

**New**
- **Overlay effects.** Give the whole reel a look that is timed to your cuts and beats. Choose one on the Cadence step:
  - *Static Glitch*: color splits, tearing and bursts of static
  - *Matrix Rain*: green digits running down the screen
  - *Gritty Medium Format*: film border, grain, dust and light leaks
  - *Hand-Drawn Grunge*: black or white strokes scribbled over each cut

  Overlays are added when you export, so you won't see them in the preview.

**Improved**
- **Ken Burns follows your subject.** The slow zoom and tilt now move around the focus point you picked, or the eyes Pulse found, instead of the middle of the photo.
- The Song step is simpler: the waveform is gone.

## 0.4.0 beta (21 December 2026)

**New**
- **Automatic framing.** Pulse finds the people in your photos and crops each format around them, so landscape photos can fill a vertical reel. Drag the focal point or adjust a single format whenever you want to frame by hand.
- **Low-resolution warnings.** The Frame step tells you when a crop is too small to look sharp.
- **Automatic updates.** Pulse downloads new versions in the background and shows a "Restart to update" button when one is ready.
- **Let an AI assistant build reels for you.** Connect Pulse to Claude, ChatGPT or Gemini and describe the reel you want. The new Settings page (⌘,) shows how to set it up.

**Good to know**
- Coming from 0.3.0 or older? Download this version or newer by hand once. After that, Pulse keeps itself up to date.

## 0.3.0 beta (4 August 2026)

**New**
- **Tap your own cuts.** Tap along to the song on the Beat step, then choose the *Taps* cadence to change photos exactly where you tapped. Pulse can move your taps to the closest beat, so your timing doesn't have to be perfect.
- **Ken Burns rotation.** Choose how much your photos tilt, from 5° to 15°.
- Remove projects from the Recent list. The project file itself is not deleted.

**Improved**
- **More accurate beat detection**, especially for songs where Pulse used to pick the wrong tempo.
- Photos are shown in full by default. Use *crop to fill* on the formats where you want the photo to fill the frame.
- You now choose your photos before setting the beat.

## 0.2.0 beta (21 June 2026)

**New**
- **Preview before you export.** Watch your reel in the new *Preview & Export* step.
- **Transitions.** Choose between cut, crossfade, wipe and zoom/pan.
- **Ken Burns.** Add slow movement within each photo.
- **Backbeat cadence.** Change photos on beats 2 and 4. This replaces *Accents only*.
- **Loop photos.** If you have too few photos for the song, Pulse can repeat the set instead of holding on one photo.

**Improved**
- Better tempo detection, and Pulse now recognizes songs in 3/4 time.
