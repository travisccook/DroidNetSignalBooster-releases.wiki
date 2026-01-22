# Display Tab

The Display tab manages video and image display on HDMI-connected screens, useful for droid eyes, signage, or visual effects.

> **Note:** This tab is an optional feature. Enable it in [[Config-Tab]] → Feature Management.

## Overview

Use this tab to:

- Upload and manage video files
- Upload and manage image files
- Play videos or display images on HDMI output
- Run diagnostics on display hardware

## Display Status

The status section shows:

| Field | Description |
|-------|-------------|
| **Pi Model** | Raspberry Pi model (affects video capabilities) |
| **Video Player** | Status of the video playback service |
| **HDMI Power** | HDMI output status |
| **Videos** | Number of videos in library |
| **Images** | Number of images in library |
| **Current Display** | Currently playing/displaying content |

## Video Management

### Uploading Videos

1. Click **Choose File** in the Upload Video section
2. Select a video file (supported formats below)
3. Click **Upload Video**
4. Wait for upload to complete (progress bar shows status)

### Supported Video Formats

- `.mp4` - MPEG-4 (recommended)
- `.mkv` - Matroska
- `.avi` - AVI
- `.mov` - QuickTime
- `.webm` - WebM

### Video Library

The library shows all uploaded videos. For each video you can:

- **Play** - Start playback on HDMI output
- **Pause** - Pause current playback
- **Stop** - Stop current playback
- **Delete** - Remove from library

Click **Refresh** to update the library list.

## Image Management

### Uploading Images

1. Click **Choose File** in the Upload Image section
2. Select an image file (supported formats below)
3. Click **Upload Image**
4. Wait for upload to complete

### Supported Image Formats

- `.jpg` / `.jpeg` - JPEG
- `.png` - PNG (supports transparency)
- `.gif` - GIF (static only)
- `.bmp` - Bitmap
- `.webp` - WebP

### Image Library

The library shows all uploaded images. For each image you can:

- **Show** - Display on HDMI output
- **Hide** - Remove from display
- **Delete** - Remove from library

Click **Refresh** to update the library list.

## Diagnostics

The diagnostics section helps troubleshoot display issues:

### Video Diagnostics

Click **Video Diag** to check:

- Video player status
- Codec support
- HDMI output configuration
- GPU memory allocation

### Image Diagnostics

Click **Image Diag** to check:

- Frame buffer status
- Display resolution
- Image rendering capability

Use **Clear** to clear the diagnostics output.

## Use Cases

### Droid Eyes

Display animated eyes or patterns on screens mounted in droids:

1. Upload eye animation videos or images
2. Play video for animated eyes
3. Switch images for different expressions

### Event Signage

Use the display for information or decoration:

1. Upload welcome images or information videos
2. Display on mounted screens
3. Update content remotely via the web interface

### Visual Effects

Add visual elements to projects:

1. Upload effect videos (fire, sparks, patterns)
2. Trigger playback via the web interface
3. Combine with Comlink for remote triggering

## Performance Notes

- **Pi Zero W/2W**: Limited video performance, best for images and simple videos
- **Pi 3/4**: Good video performance, supports HD content
- Video playback uses hardware acceleration when available
- Large files take longer to upload over WiFi

## Troubleshooting

### No Display Output

- Check HDMI cable connection
- Verify HDMI output is enabled (check Display Status)
- Try a different HDMI cable
- Ensure monitor/TV is set to correct input

### Video Won't Play

- Check video format is supported
- Try re-encoding video to H.264 MP4
- Verify sufficient GPU memory (Video Diag)
- Smaller resolution videos perform better

### Image Not Displaying

- Check image format is supported
- Verify HDMI output is working (try a video first)
- Run Image Diag to check status

## Related Pages

- [[Config-Tab]] - Enable Display feature
- [[Dashboard-Tab]] - System status
