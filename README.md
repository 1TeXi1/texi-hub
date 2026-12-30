# TeXi Hub

Tools for people who clip, edit, stream and cast games. Everything opens in one Windows app and runs on your own PC.

I made these for myself and now anyone can use them. It's an **open beta**, so things can still change or break.

### [⬇ Download TeXi Hub for Windows](https://github.com/1TeXi1/texi-hub/releases/latest/download/TeXi-Hub-Setup.exe)

[Patch notes](https://github.com/1TeXi1/texi-hub/releases) · [Report a problem](https://github.com/1TeXi1/texi-hub/issues)

![The TeXi Hub menu](images/menu.jpg)

*All pictures use made-up teams, clips and songs.*

## What's inside

| | Tool | What it's for |
| --- | --- | --- |
| **TeXi Cast** | [Casting overlay](#casting-overlay) | Scores, lineups, map veto, popups and a CS2 minimap in OBS |
| | [Matchday](#matchday) | Announcement, lineup, result and player of the match pictures |
| | [Stream screens](#stream-screens) | Starting soon, break and ending, with a countdown |
| | [Stream Deck plugin](#stream-deck) | Keys for the overlay, marks, sounds and every tool |
| **TeXi Suite** | [Clips](#clips-and-captions) | Find, trim, caption and export clips |
| | [Montage](#montage) | Puts the big moments of your clips on the beat of a song |
| | [Stream Marks](#stream-marks) | Marks moments while you record and turns them into clips |
| | [Songs and beat markers](#songs-and-beat-markers) | Your music by tempo, and markers on the beat |
| | [Asset shelf](#asset-shelf) | Your sounds, overlays, presets and LUTs, sorted by software |
| | [Soundbites](#soundbites) | Cuts sounds out of YouTube videos for your soundboard |
| | [CS2 demo highlights](#cs2-demo-highlights) | Finds multi-kills and clutches in a demo |
| | [Editing helpers](#premiere-after-effects-and-resolve) | Silence cutting, relinking, new projects and cleanup |

## Install

**You need:** 64-bit Windows 10 (version 1809 or newer) or Windows 11. Python and ffmpeg are included.

1. Download [TeXi-Hub-Setup.exe](https://github.com/1TeXi1/texi-hub/releases/latest/download/TeXi-Hub-Setup.exe) and open it.
2. Windows may say it doesn't know the app, because it isn't signed with a paid certificate. Choose **More info**, then **Run anyway**.
3. Choose **Install on this PC**, or **Portable folder** for a USB drive.
4. Open TeXi Hub, pick a tool and press **Open**.

TeXi Suite asks which clip recorders and editing apps you use the first time. You can change that later in **Settings**.

**Getting around:** open apps become tabs at the top, and **Apps** takes you back to the menu. F11 is full screen. Closing the window doesn't stop an app that is still in use, such as an overlay in OBS. Closing its tab does, and asks first.

---

# TeXi Cast

## Casting overlay

![The TeXi Cast control page](images/cast.jpg)

Run a whole match from one page. The preview with the red frame is what viewers see.

### Add it to OBS

1. Open TeXi Cast and press **Add to OBS**. Copy the address.
2. In OBS, add a **Browser** source and paste the address.
3. Set the size to **1920 × 1080** and put it above your game.

That one source shows whichever scene you pick in TeXi Cast.

### Your first match

1. Press **New match or tournament**. It asks for the game, teams, maps and casters, and nothing changes on screen until you press Finish.
2. No teams yet? Press **Add test teams** at the bottom of the Teams page to try it out. The same button removes them.
3. Press **Practice match** to watch a pretend match play by itself.
4. Use the scene buttons, or keys 1 to 9: Starting, Match, Map veto, Lineups, In game, Casters, Break, Results and Empty.
5. After a map, press **Won this map**, then **Next map**. **Undo** takes back the last change.

### Games

| Game | Live data |
| --- | --- |
| Counter-Strike 2 | Yes. Open **Game data**, press **Connect** and restart the game. Player details need you to be spectating |
| Rocket League | Yes, the same way |
| Valorant, Rainbow Six Siege and others | Type the scores yourself |

CS2 also gets a minimap, bomb and defuse timers, economy, and automatic popups for multi-kills, clutches and round wins.

### More you can do

- **Popups:** scoreboard, top players, player comparison, team stats, sponsors, messages and more. One with nothing to show can't go out by accident.
- **Teams and players:** logos, pictures, country flags and a separate roster for each game.
- **Casters:** one to four people, with an OBS camera, a VDO.Ninja camera or a picture.
- **Live veto:** click maps as they're banned or picked, and each one is revealed on screen.
- **Look:** colours, shapes and backgrounds. Save them as presets and share them as one file.

## Matchday

![A match result picture](images/matchday.jpg)

Pictures ready to post, in three sizes: post, wide and story.

1. Pick **Announcement**, **Lineup**, **Result** or **Player of the match**.
2. Choose the two teams. Logos, colours, flags and players come from your team list.
3. **Take from the match in TeXi Cast** fills in the scores.
4. Press **Save picture** or **Save all three sizes**. They go to `Pictures\TeXi Matchday`.

## Stream screens

![The starting soon screen](images/screens.jpg)

Starting soon, break and ending, with a countdown, your links and the current song.

1. Fill in the text and links.
2. Press **Add to OBS** and add one browser source per scene, or a single source that you switch from the page.
3. The countdown starts when OBS switches to that scene. You can turn that off.

The song comes from music apps such as Spotify. Browsers are off at first, because viewers would see the title of any video you play.

## Stream Deck

1. Open the folder TeXi Hub is installed in (normally `%LOCALAPPDATA%\Programs\TeXi Hub`), then `apps\TeXi Cast`.
2. Double-click **TeXi Cast.streamDeckPlugin** and choose Install.
3. Drag keys from the **TeXi** group, or double-click **TeXi Stream page.streamDeckProfile** for a ready-made 15-key page.

| Key | What it does |
| --- | --- |
| Mark a moment | Marks this moment, even if TeXi Suite is closed |
| Stream screen, Stream countdown | Puts a screen on air and controls its countdown |
| Sound | Plays a sound from your Asset shelf, or stops them all |
| Demo highlight | Copies the command that jumps to the next CS2 highlight |
| Open a tool | Opens any tool in TeXi Hub |
| Popup, Scene, On or off | Controls what's on the overlay |
| Score, Timer, Match control | Runs the match |

---

# TeXi Suite

## Clips and captions

![The clip library](images/clips.jpg)

All your clips in one place, from SteelSeries Moments, NVIDIA, Medal, Outplayed, OBS, AMD, Xbox Game Bar, Discord or any folder. Your original clips are never changed.

![A vertical clip with captions](images/editor.jpg)

1. Click a clip and drag the yellow edges to trim it, or press **I** and **O**.
2. Choose **Wide**, **Vertical, cropped** or **Vertical, full view**.
3. Set the volume of game, chat and mic, if your recorder saves them separately.
4. Turn on **Captions** for your mic or everyone, and correct any wrong words.
5. Press **Export clip**. There's a switch to keep it under 10 MB for Discord.

**Search by what was said:** press **Make clips searchable by speech**. If nobody is heard in chat, it listens to the game sound instead, for games with their own voice chat such as REPO and Lethal Company. The first time, it downloads a speech model of about 1.6 GB. Speech recognition runs on your PC.

## Montage

![A montage lined up with a song](images/montage.jpg)

1. Choose a song. It finds the beats and starts at the drop.
2. Press **Add clips** and click them in order. For CS2 clips from SteelSeries Moments it looks for the kill by itself. For others, find the moment and press **M**.
3. Press Space to watch it. Drag a yellow diamond to another beat, or drag an edge to move a cut.
4. Press **Make Premiere timeline** or **Send to Resolve**. You get normal, editable clips.

## Stream Marks

![Marks on a recording](images/marks.jpg)

1. While OBS records, press **Mark this moment** or the Stream Deck key.
2. When the recording is finished, your marks are listed on it.
3. Adjust the start and end, then export them all as clips or send them to Montage.

If you pause recordings, press **Connect to OBS** so the times stay right.

## Songs and beat markers

![The song shelf](images/songs.jpg)

**Songs** shows your music folder with the tempo and drop of every song. Click one to hear it from the drop, or save a slowed, sped-up or reverb version. Check that you may use a song before you post it.

![Beat markers](images/beats.jpg)

**Beats** puts markers on every beat, bar or big hit, for Premiere, After Effects or Resolve. **½×** and **2×** fix a song that got too many or too few.

## Asset shelf

![The asset shelf](images/assets.jpg)

Add the folders with your sounds, overlays, pictures, colour looks, presets and fonts, and search them all at once. Double-click copies a file, ready to paste. In Premiere and After Effects you can drag from the **Assets** tab of the TeXi panel.

**Sorted by software.** Everything is grouped by what it's made for: Premiere Pro, After Effects, DaVinci Resolve, Photoshop, Illustrator, or any editor. Pick one at the top to see only that. The preview says how to use each file.

**Folders and Envato packs.** The menu next to the search box shows one folder at a time. Packs downloaded from Envato are recognised by their name and get their own entry. Zip files aren't opened, so unpack a download first.

**Template parts.** Pictures and videos that only belong to a template are hidden, so they don't bury everything else. **Show template parts** brings them back.

### Compare colour looks

![Colour looks on the same photo](images/looks.jpg)

Every colour look (LUT) is shown on the same photo, with skin tones, colours and greys below it. In the preview, drag across the photo to see it with and without the look. Looks made for log footage get a note when their name or folder says so, because they look too strong on normal video.

## Soundbites

![Choosing a part of a video](images/soundbites.jpg)

1. The first time, install the free program [yt-dlp](https://github.com/yt-dlp/yt-dlp). The page shows the command to copy.
2. Paste a link to a YouTube video, short or clip and press **Get sound**. With a clip link, your clip is already selected.
3. Drag across the sound to choose a part, then drag its yellow edges. Scroll to zoom, and press Space to hear it.
4. Name it and press **Save MP3**. It's saved in a `Soundbites` folder on your PC, about as loud as your other soundbites.
5. For Voicemod, press **Show in folder** and drag the file onto your soundboard, or choose **Add > Upload Sounds** there. It takes up to 8 minutes per sound.

YouTube's terms generally don't allow downloading, and sounds belong to whoever made them. Only use what you're allowed to.

## CS2 demo highlights

![Highlights of a CS2 demo](images/demos.jpg)

Open a demo to get its multi-kills, clutches, trick shots and opening kills, with the round and time. **Copy** gives you the command that jumps there: paste it in the CS2 console while the demo is open.

## Premiere, After Effects and Resolve

**Premiere Pro and After Effects**

1. Close both, then press **Install the panel** on the **Tools** page. Do this again after an update.
2. Open your project, then choose **Window > Extensions > TeXi Suite**.

The panel adds beat markers, cuts silence, relinks moved files and holds your assets. Save your project before cutting or relinking.

**DaVinci Resolve,** free or Studio

1. Tick Resolve in **Settings**, and restart it once if it's open.
2. Press **Send to Resolve** in TeXi Suite.
3. In Resolve, choose **Workspace > Scripts > TeXi Suite**.

**Other apps** can open the finished video, or the timeline file if they read XML.

---

# Good to know

## Updates

TeXi Hub looks for updates by itself. When **Update ready** appears at the top, click it. Your teams, clips and settings stay, and it won't start while something is in use. Only updates signed by me are accepted, and the previous version comes back if a new one doesn't open.

Version numbers have three parts, for example **0.10.03**:

| Part | Meaning |
| --- | --- |
| **0** | 0 is the beta, 1 is the full version |
| **10** | Goes up with major updates |
| **03** | Goes up with minor updates |

## Your data

Your clips, recordings, songs, soundbites and teams stay on your PC. TeXi Hub goes online for these things only:

- checking for and downloading updates from GitHub
- downloading the speech model, the first time you use captions
- YouTube, when you get a sound with Soundbites
- Steam profile pictures, for players you gave a Steam ID (you can turn this off)
- VDO.Ninja cameras, if you add one

Everything you add is saved in the TeXi Hub folder. Uninstalling keeps it.

## Beta: what still needs testing

- Montage timelines in Premiere and Resolve
- Stream Marks with long or paused OBS recordings
- The newest version of the Premiere and After Effects panel
- Live CS2 and Rocket League data in real matches
- Clips from Medal, Outplayed, AMD and Xbox Game Bar

## Something doesn't work?

| Problem | Try this |
| --- | --- |
| Windows blocks the installer | **More info**, then **Run anyway** |
| The overlay is empty in OBS | Check that TeXi Cast is open and a scene other than Empty is chosen |
| No live CS2 data | Press **Connect** on Game data, restart CS2, and spectate or watch a demo |
| Clips are missing | Check the recorder and its folder in TeXi Suite's **Settings** |
| Captions are slow | They run on your processor, so long clips take a while |
| Soundbites can't get a sound | Update yt-dlp in Terminal: `winget upgrade yt-dlp.yt-dlp` |
| Stream Deck keys are grey | Open TeXi Cast |

Still stuck? [Open an issue](https://github.com/1TeXi1/texi-hub/issues) and say what you did, what happened and which version you have.

## Credits

[ffmpeg](https://ffmpeg.org) (GPL), [Beat This!](https://github.com/CPJKU/beat_this) from Johannes Kepler University Linz (MIT), [yt-dlp](https://github.com/yt-dlp/yt-dlp) (installed separately), flag-icons (MIT), the Hexaza icon pack by Piotezaza (MIT), the Kanit font (SIL Open Font License), and a [photo of longtail boats](https://www.rawpixel.com/image/6040652/photo-image-public-domain-trees-nature) from rawpixel (CC0).

TeXi Hub isn't connected to Valve, Riot Games, Ubisoft, Psyonix, SteelSeries, NVIDIA, Medal, Overwolf, OBS, Elgato, Adobe, Blackmagic Design, YouTube or Voicemod.
