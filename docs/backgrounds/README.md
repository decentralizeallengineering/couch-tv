# Animated backgrounds

Short films for the home, black and gold with a little red. The app
carries only Black sun; nothing in this folder goes into it.

| Name | Film | Picture | Preview |
|---|---|---|---|
| Black sun | [in the app](../../tv-home/web/backgrounds/loop-eclipse.mp4), 10 seconds | [in the app](../../tv-home/web/backgrounds/loop-eclipse.jpg) | [black-sun.gif](black-sun.gif) |
| Seraph | [seraph.mp4](seraph.mp4), 7.7 MB | [seraph.jpg](seraph.jpg) | [seraph.gif](seraph.gif) |
| Stone face | [stone-face.mp4](stone-face.mp4), 3.0 MB | [stone-face.jpg](stone-face.jpg) | [stone-face.gif](stone-face.gif) |
| Cobra | [cobra.mp4](cobra.mp4), 5.2 MB | [cobra.jpg](cobra.jpg) | [cobra.gif](cobra.gif) |

The three films are 15 seconds, 1280 by 720, 24 frames a second, H.264 with no sound, and end where they begin.

## Use one

**From a link.** Put it in `config.json` under `home`, then run `apply.sh` again (and restart the bridge if you
use one), or type it on the TV in Home settings, Look:

```json
"video_url": "https://raw.githubusercontent.com/decentralizeallengineering/couch-tv/main/docs/backgrounds/cobra.mp4"
```

**From your own computer,** if it runs the bridge. Copy the film into `tv-home/web/backgrounds/mine/` (git ignores
that folder) and use the bridge's address:

```json
"video_url": "http://<your computer's address>:5400/tv/backgrounds/mine/cobra.mp4"
```

The photo stays if the film does not play. Home settings, Look switches the film off again.

## Credits

Drawn by code: no footage, no photos and no AI model. Seraph and Stone face are code alone, under the same licence as
the rest of couch-tv ([LICENSE](../../LICENSE)). Cobra starts from the 3D model
[Cobra Statue](https://sketchfab.com/3d-models/528a0cb90bce46928dfb7b3a5e503684) by Jonathan Williamson (carter2422) on Sketchfab,
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), changed: cut, lit and engraved in lines.
