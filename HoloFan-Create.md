# HoloFan Create

The Create studio turns a video scene, an image or logo, or text into a clip for the fan. It renders the clip in your browser and puts it in the HoloFan library like any import. It is part of the HoloFan feature: see [[HoloFan-Tab]] for turning it on and setting it up.

It is still being built: a banner under its top bar says so, and some things may change or not work yet.

<!-- screenshot:holofan-create-overview - Studio with the frame, On the fan view, settings sections and timeline -->

![Create studio on a text clip: the frame, the On the fan view, the settings sections and the timeline](images/holofan-create-overview.png)

## Opening the studio

**Create** in the [[HoloFan tab|HoloFan-Tab]] opens the studio in the same browser tab, and **Back to Signal Booster** at its top left comes back (asking first when there are unsaved changes, or while a save runs: leaving stops it). It needs a laptop or desktop: on a phone the page says so.

The studio starts with **Make a new clip**: **Scene**, **Image or logo** or **Text**. Under it are **Your projects**, newest first, each with **Open**, **Duplicate** and **Delete**; the project you have open says **Open now** instead. **Edit in studio** in a created clip's view opens its project directly.

- **Duplicate** makes a draft copy with the same settings and files. Saving it makes a new clip in the next free slot; the original is untouched.
- **Delete** on a draft deletes it. On a saved project it deletes the project and its clip from the library: if the clip is on the fan, the fan keeps its copy, listed under **Only on the fan** where you can remove it.

## Kinds of clip

A clip is one main layer, an optional text line, and a sound, and is 2 to 68 seconds long.

- **Scene:** choose a video, set where the clip starts and ends, frame it, and clean it up. A video under 2 seconds is too short for the fan, and the studio says so. Clean-up options:
  - **Black point** crushes dark noise to black, which is an LED that is off.
  - **Dark background (luma key)** removes everything darker than a level.
  - **Green or blue screen (chroma key)** removes the screen colour: use **Pick the screen colour** and click the frame, then set tolerance, spill removal, softness, choke and feather.
  - **Light background (dark logo)** removes everything lighter than a level and lights what is left in one colour, since black on the fan is an LED that is off.
- **Image or logo:** a PNG, JPG or SVG. A transparent background stays black. It can spin, pulse or slowly zoom, and fade in and out. **Loop-safe** rounds a spin to whole turns, so a looping clip has no jump. For a logo on a white background, **Remove the white and light the logo** turns on **Light background (dark logo)**.
- **Text:** your words in Sans, Syne or Mono, in a colour and size of your choice. It can spin, run round the rim, pulse, zoom and fade.
- **Text line:** a caption over a scene or image, at the top, middle or bottom, between two times you set on the timeline.

## The frame and the fan view

**Frame** and **On the fan** sit side by side. Drag in the frame to move the picture; for a scene, **Fit**, **Fill** and **Centre** (in Framing) reset it. The dashed circle is the fan's disc: what lies outside it never shows. **On the fan** shows what the fan will show.

Warnings appear under the views when part of the picture or text falls outside the circle, text is too small to read, the picture is small and in the middle of the fan, most of it is very dim or too dark to light anything, or the clip is over 68 seconds. The bar at the top shows the clip's length, its size and about how long Sync takes to put it on the fan.

The settings are on the right in sections you open and close: Source, Text, Framing, Motion, Clean-up, Background, Text line and Sound (each kind of clip has the ones it uses). Every slider has a box beside it where you can type a number.

## Timeline, undo and redo

The **timeline** under the views has a row for the video (a scene), the text line and the sound. Drag the ends of the video's bar to set where the clip starts and ends, or type the times. Drag the text line's bar to set when it shows. Click or drag along the time scale to go to a moment.

**Undo** and **Redo** in the bar (⌘Z and ⇧⌘Z on a Mac, Ctrl+Z and Ctrl+Y on other computers) step back and forward through your changes. The steps last while the project is open. **Choosing a new video, image or sound file can't be undone.**

## Sound

Choose **Holoprojector** (the default), **Silence**, the **Scene soundtrack** or a **Sound file** (MP3, WAV, M4A or OGG), with the holoprojector underneath if you like. **Use the sound of a library clip** borrows a clip's sound and loops it, and **Loop it** loops any sound file. **Hear it like the fan** previews with the fan's 8-bit sound and small speaker.

## Saving

**Save to library** uploads what the clip needs, renders the clip and stores it. A video is cut on the Booster to the part you use plus 2 seconds either side; to use more of it later, choose the source file again. Saving an edit replaces the clip in place: it keeps its slot and play command, and shows **Changed** until the next Sync. A project whose first save didn't finish is a draft in **Your projects**.

Saving is refused while a Sync runs, and a Sync waits for a save to finish. **Cancel** stops a save at any point: nothing new reaches the library. A file is checked when you pick it: the wrong kind, or one over its limit (1 GB for a video, 20 MB for an image, 50 MB for a sound file), is refused before anything is uploaded.

<!-- screenshot:holofan-create-start - Start panel with Make a new clip and Your projects -->

![Create studio start panel with the Scene, Image or logo and Text tiles and three projects under Your projects](images/holofan-create-start.png)

## Related pages

- [[HoloFan-Tab]]
- [[Config-Tab]]
