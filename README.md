# Apartment 360: VR walkthrough demo

A single link 360 degree apartment walkthrough: five rooms of one real house, room to room
navigation, and a WebXR entry point so the same URL opens in a Meta Quest browser and enters VR.

Live: https://omarmohamedalawa.github.io/apartment-vr-tour/

This is a demo of the walkthrough half of a product idea: a finishing company renders a flat,
sends the customer one link, and the customer walks it in the browser or in a headset. There is
no backend, no account system and no upload step here.

## How it is built

* One file, `index.html`: CSS and JavaScript inlined, hotspot labels embedded as base64 PNGs.
* A-Frame 1.7.0 from jsDelivr renders each room as an `<a-sky>` equirectangular panorama.
* Hotspots are 3D entities placed at the yaw and pitch of the doorway in each panorama, so they
  work with a mouse, a finger tap, or a Quest controller laser.
* The room strip jumps between rooms; the current room is kept in the URL hash, so `#kitchen` can
  be shared.
* The VR button asks the browser for `immersive-vr` support. On a device with no headset it says
  so and explains the fallback.
* Hosted free on GitHub Pages, published from `main` / root.

## Photo licence and attribution

All five panoramas are by ESO, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
They are loaded from Wikimedia Commons at 3840px. The page's About panel links each source file.
Changes: cropped to an exact 2:1 aspect ratio, resized and recompressed for the web.

| Room | Source file on Wikimedia Commons |
| --- | --- |
| Entrance | https://commons.wikimedia.org/wiki/File:ESO_Guesthouse_(gh-entrance-pano).jpg |
| Hallway | https://commons.wikimedia.org/wiki/File:ESO_Guesthouse_(gh-hallway-pano).jpg |
| Living room | https://commons.wikimedia.org/wiki/File:ESO_Guesthouse_(gh-direct-suite-pan).jpg |
| Dining room | https://commons.wikimedia.org/wiki/File:ESO_Guesthouse_(gh-dining-room-pano).jpg |
| Kitchen | https://commons.wikimedia.org/wiki/File:ESO_Guesthouse_(gh-kitchen-pano).jpg |

## Not done yet

* The panoramas are a sample house, not a client render, and nothing is uploaded here.
* No upload, no per client link, no floor plan, no branding controls, no analytics, no access control.
* Not tested on a physical Quest.
