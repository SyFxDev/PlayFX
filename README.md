<h1 align="center">SyFx Player</h1>
<p align="center"><strong>Play local videos and music. Browse photos in the same library.<br>Pick your next video without leaving fullscreen.</strong></p>
<p align="center"><a href="https://github.com/JohnSmithyyyy/syfx-player-releases/releases/latest/download/SyFx-Player.exe"><strong>Download for Windows (EXE)</strong></a> &nbsp; · &nbsp; <a href="https://github.com/JohnSmithyyyy/syfx-player-releases/releases/latest/download/Install-SyFx-Player.bat"><strong>Installer (BAT)</strong></a> &nbsp; · &nbsp; <a href="https://github.com/JohnSmithyyyy/syfx-player-releases/releases/latest">Release notes</a> &nbsp; · &nbsp; <a href="media/syfx-player.mp4">21-second preview (MP4)</a></p>

<p align="center"><img src="media/syfx-player.gif" width="800" alt="A video opens in fullscreen, the playlist appears at the left edge, and a camera photo becomes a transparent PNG."></p>

## Install on Windows

You'll need **64-bit Windows 10 or 11**. The build is unsigned, so Windows may show an unknown publisher warning.

1. **Download both files.** Save [SyFx-Player.exe](https://github.com/JohnSmithyyyy/syfx-player-releases/releases/latest/download/SyFx-Player.exe) and [Install-SyFx-Player.bat](https://github.com/JohnSmithyyyy/syfx-player-releases/releases/latest/download/Install-SyFx-Player.bat) from the same release in one folder. Keep their original names.
2. **Close SyFx Player and run the BAT.** It checks the EXE and adds a Start menu shortcut for your Windows account. If FFmpeg and FFprobe are missing, it offers to download them for playback.
3. **Drop a file or folder into the player.** You can also press **Ctrl + O** to choose files from different drives. The originals stay where they are.

Already have FFmpeg and FFprobe on your PATH? You can run the EXE directly from a writable folder.

## Inside SyFx Player

| Video · Resume playback | Fullscreen · Left-edge playlist |
| --- | --- |
| [![Video resumed with the ten-second skip controls over the picture](media/video.png)](media/video.png) | [![A translucent playlist and playback controls over a fullscreen video](media/fullscreen.png)](media/fullscreen.png) |
| Reopen a video to pick up where you left off. | Move to the left edge to choose what plays next. |

Double-click a video to enter or leave fullscreen. Move the mouse to show the controls. After two seconds of inactivity, the controls fade and the cursor hides during playback. Use **Panel opacity** to adjust how much of the picture shows through.

| Music · Playback controls | Photos · Image viewer |
| --- | --- |
| [![Music player with a record graphic and playback controls](media/audio.png)](media/audio.png) | [![A coastal illustration in the image viewer](media/photos.png)](media/photos.png) |
| Skip 10 seconds with the on-screen arrows or 5 seconds with the arrow keys. | Use the arrow keys to browse, or double-click for fullscreen. |

**Recent** shows up to 50 items across folders. Switch to **Playlist** for the longer list. The player remembers your volume, fullscreen panel opacity and playback positions on this PC.

| Remove background · Preview | Transparent window · Sample backdrop |
| --- | --- |
| [![A camera cutout over a checkerboard with a tolerance slider](media/cutout.png)](media/cutout.png) | [![The camera in a transparent window over a blurred coastal scene](media/transparent.png)](media/transparent.png) |
| Pick a background color, adjust **Tolerance**, then choose **Save PNG**. | Select the overlapping squares beside the app name to toggle window transparency. |

Background removal works best with solid colors. It saves a separate PNG beside the original. Window transparency only changes how the player looks.

*Select any screenshot to enlarge it. These v0.2.7 examples use fictional track names and AI-generated sample images. The blurred scene behind the transparent window is a sample backdrop.*

## Get updates

SyFx Player checks GitHub when it starts and about every six hours while open. You can also select **Check updates** at the bottom of the left sidebar. Choose **Later** to keep watching or **Install update** to download the new version. Once the update finishes, close and reopen the player.

Coming from **v0.2.6 or earlier**? Install the [latest release](https://github.com/JohnSmithyyyy/syfx-player-releases/releases/latest) manually once to switch to the new update channel.

## PC usage

| Measurement | SyFx Player v0.2.7 |
| --- | --- |
| Windows download | 10.5 MiB EXE, plus a small BAT file |
| Media tools, if needed | 109 MiB separate download |
| CPU during playback | 3.3% across 16 logical processors |
| Memory during playback | 369 MiB combined working set |
| GPU during playback | 1.5% on the Windows 3D engine |

I tested the public build on **Windows 11 with a Ryzen 7 5700X, GeForce RTX 5060 and 32 GB of RAM**. The figures are time-weighted averages from 20 samples over 25 seconds after warm-up. They include the player and both FFmpeg processes.

The test used a moving 1080p H.264 pattern with silent AAC audio in a window. Video output currently tops out at **960 × 540 at 30 fps**, including in fullscreen. Usage varies with the file, window size and hardware.

---

<p align="center">SyFx Player &nbsp; · &nbsp; Powered by SyFx</p>
