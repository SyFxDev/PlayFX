<h1 align="center"><img src="media/playfx-header.png" width="420" alt="PlayFX"></h1>
<p align="center"><strong>Play local videos and music. Browse photos in the same library.<br>Pick your next video without leaving fullscreen.</strong></p>
<p align="center"><a href="https://github.com/SyFxDev/PlayFX/releases/latest/download/PlayFX.exe"><strong>Download for Windows (EXE)</strong></a> &nbsp; · &nbsp; <a href="https://github.com/SyFxDev/PlayFX/releases/latest/download/Install-PlayFX.bat"><strong>Installer (BAT)</strong></a> &nbsp; · &nbsp; <a href="https://github.com/SyFxDev/PlayFX/releases/latest">Release notes</a> &nbsp; · &nbsp; <a href="https://syfx.dev/playfx/#demo">Watch PlayFX</a></p>

## Meet PlayFX with Syra · 18 seconds

<p align="center"><a href="https://syfx.dev/playfx/#demo"><img src="media/syra-playfx.jpg" width="860" alt="Syra introduces PlayFX beside the fullscreen playlist demo. Watch on syfx.dev."></a></p>

[Watch on syfx.dev](https://syfx.dev/playfx/#demo) · [Widescreen MP4](https://github.com/SyFxDev/PlayFX/releases/download/v0.2.10/PlayFX-Syra-Widescreen.mp4) · [Vertical MP4](https://github.com/SyFxDev/PlayFX/releases/download/v0.2.10/PlayFX-Syra-Vertical.mp4) · [English captions](media/PlayFX-Syra.srt)

Drop in a folder, pick a song from fullscreen and save a photo as a transparent PNG. The intro shows the v0.2.9 interface. The tour below shows v0.2.10.

## PlayFX v0.2.10 · Blue and silver

The new interface puts the current track, playback position and selected tools in electric blue. Silver controls stay visible over video, and the fullscreen panels soften the picture behind them.

<p align="center"><a href="media/playfx.mp4"><img src="media/playfx.gif" width="960" alt="PlayFX v0.2.10 playing video and music, opening the fullscreen playlist and removing a photo background."></a></p>

[Watch the 13-second tour as an MP4](media/playfx.mp4) · [View screenshots](#screenshots)

## Install on Windows

You'll need **64-bit Windows 10 or 11**. The build is unsigned, so Windows may show an unknown publisher warning.

1. **Download both files.** Save [PlayFX.exe](https://github.com/SyFxDev/PlayFX/releases/latest/download/PlayFX.exe) and [Install-PlayFX.bat](https://github.com/SyFxDev/PlayFX/releases/latest/download/Install-PlayFX.bat) from the same release in one folder. Keep their original names.
2. **Close PlayFX and run the BAT.** It checks the EXE and adds a Start menu shortcut for your Windows account. If FFmpeg and FFprobe are missing, it offers to download them for playback.
3. **Drop a file or folder into the player.** You can also press **Ctrl + O** to choose files from different drives. The originals stay where they are.

Already have FFmpeg and FFprobe on your PATH? You can run the EXE directly from a writable folder.

## Screenshots

Select any screenshot to see it at full size.

| Video player | Fullscreen playlist |
| --- | --- |
| [![PlayFX video controls with ten-second skips over the picture](media/video.png)](media/video.png) | [![Translucent navy playlist and playback controls over a coastal scene](media/fullscreen.png)](media/fullscreen.png) |
| Jump ten seconds in either direction without leaving the picture. | Move to the left edge to choose the next file. |
| **Music player** | **Photo viewer** |
| [![Midnight Signals playing beside a blue vinyl record](media/audio.png)](media/audio.png) | [![Camera on a pale blue background](media/photos.png)](media/photos.png) |
| The track title and artist sit beside the record artwork. | Browse photos with the arrow keys or double-click for fullscreen. |

### Remove a background

Select **Remove background**, sample the background and adjust **Tolerance**. Choose **Save PNG** to keep the original intact.

[![Camera after background removal on the transparency grid](media/cutout.png)](media/cutout.png)

- **Video** · Double-click to enter or leave fullscreen. Move the mouse to show the controls. After two seconds of inactivity, the controls fade and the cursor hides during playback. **Panel opacity** adjusts how much of the video shows through.
- **Library** · **Recent** shows up to 50 items across folders. **Playlist** shows the longer list. PlayFX remembers volume, panel opacity and playback positions on this PC.
- **Photos** · Background removal works best with solid colors. It saves a separate PNG beside the original. Window transparency only changes how the player looks.

*The examples use fictional track names and AI-generated sample images.*

## Get updates

PlayFX checks GitHub when it starts and about every six hours while open. You can also select **Check updates** at the bottom of the left sidebar. Choose **Later** to keep watching or **Install update** to download the new version. Once the update finishes, close and reopen the player.

Coming from **SyFx Player v0.2.7 or earlier**? Install the [latest release](https://github.com/SyFxDev/PlayFX/releases/latest) manually once. PlayFX reads your existing recent files, settings and playback positions on this PC.

## PC usage

| Measurement | PlayFX v0.2.8 |
| --- | --- |
| Windows download | 10.5 MiB EXE, plus a small BAT file |
| Media tools, if needed | 109 MiB separate download |
| CPU during playback | 3.1% across 16 logical processors |
| Memory during playback | 368 MiB combined working set |
| GPU during playback | 1.6% on the Windows 3D engine |

I tested the v0.2.8 public build on **Windows 11 with a Ryzen 7 5700X, GeForce RTX 5060 and 32 GB of RAM**. The figures are time-weighted averages from 20 samples over 23 seconds after warm-up. They include the player and both FFmpeg processes.

The test used a moving 1080p H.264 pattern with silent AAC audio in a window. Video output currently tops out at **960 × 540 at 30 fps**, including in fullscreen. Usage varies with the file, window size and hardware.

---

<p align="center">PlayFX &nbsp; · &nbsp; Windows x64</p>
