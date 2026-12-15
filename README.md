# Home Assistant blueprints

Video tutorial: https://youtu.be/GUnilxo4Lug

Blueprints from the [Sanjuro Smart Home](https://www.youtube.com/@SanjuroSmartHome) YouTube channel.

## Govee LED strip + music

One dropdown decides what your Govee strip does while music plays: take the
color of the album cover, follow the beat, or stay off.

I tested it on my Govee H612C (firmware 27) with Nest speakers and Spotify.
You need Home Assistant 2024.10 or newer and the strip added over Matter.

### Import

[![Import the blueprint into Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSanjuroSmartHome%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fgovee_strip_music.yaml)

Or by hand: Settings > Automations & scenes > Blueprints > Import blueprint,
and paste this address:

```
https://github.com/SanjuroSmartHome/home-assistant-blueprints/blob/main/govee_strip_music.yaml
```

### Setup

1. Add the ColorExtractor integration.

2. Add this to `configuration.yaml` and restart:

   ```yaml
   homeassistant:
     allowlist_external_urls:
       - "https://i.scdn.co/"
   ```

   Already have a `homeassistant:` line? Then put the other two lines
   under it, don't add it twice.

3. Create a Dropdown helper with three options in this order:
   album color, rhythm, off. Name them however you like.

4. Create an automation from the blueprint: pick your speaker, your strip,
   the strip's "Music" entity and the helper. Save.

That's it. Play a song and switch the helper.

### A few things I ran into

- Color and rhythm don't work together. Music mode picks its own colors.
- My strip on firmware 29 has no Music entity in Home Assistant, the one on
  firmware 27 does. Look at your strip's device page: no Music dropdown
  means no rhythm. Album color still works, just leave that field empty.
  And think twice before updating if you want rhythm.
- When rhythm starts, you'll see another effect for a second. The strip
  ignores a mode that is already selected, so I switch to a different one first.
- Covers with one main color work best. Busy or very dark covers can give
  a color you don't expect, and grey covers give white light.
- Not using Spotify? Check the `entity_picture` attribute of your speaker and
  add the start of that address to the allow list in step 2.

If the color doesn't change, check step 2 first: the indentation and the
restart.

Please don't re-upload or resell the file. If a friend wants it, send them
this page.
