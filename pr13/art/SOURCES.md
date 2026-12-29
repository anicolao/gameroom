# Application artwork sources

The following are generated asset provenance, not UI or integration requirements.
The current cabinet is a Three.js/Threlte scene; these images supply its room and
cover artwork.

## Room background

`cozy-den.png` was generated with the built-in image_gen tool from the project's
cozy-den visual reference. The generation prompt was:

> Use case: precise-object-edit. Edit the reference cozy game den UI concept into a reusable full-screen environmental background asset for a real web app. Keep its beautiful warm hand-painted walnut, dusky teal, amber lamps, plants, cozy upholstered chairs, fireplace at far left and wooden communal table along the bottom. Remove ALL typography, text, logos, icons, buttons, nav bars, avatars, interface panels and every boardgame box. Remove the entire central bookshelf and replace with a calm dim teal plaster wall with subtle lamplight across the middle 75% of the image, leaving generous dark uncluttered space for actual interactive HTML shelves and controls to be rendered later. Keep the fireplace, chair, plants and window largely at the side edges. Table surface at bottom ~15%, a warm candle and small bowl at far right edge, avoid busy central objects. Wide 16:9 landscape, rich cohesive storybook painted environment, warm and intimate evening gathering mood, no people, no text anywhere.

## Original cover atlas

`game-covers.png` contains the four paintings used for Cribbage, Jaipur, Istanbul
and Robo Rally. It was generated with the built-in image_gen tool. The generation
prompt was:

> Use case: stylized-concept. Create a SINGLE 2-by-2 evenly divided artwork atlas of FOUR original boardgame cover illustrations, absolutely no words, no lettering, no logos, no UI, no external margins, no visible separator lines, each quadrant its own full-bleed painting. Overall portrait 4:5 canvas so each quadrant is 4:5. Cohesive premium hand-painted gouache storybook style, rich warm evening tones to sit on walnut shelves. TOP LEFT: Cribbage, an elegant polished maple wooden cribbage board with tiny brass and teal pegs and a fan of traditional playing cards on deep forest green felt; warm brass filigree border, cozy intimate composition. TOP RIGHT: Jaipur, majestic camel caravan before pink terracotta Indian palace domes and desert sunset, saffron and coral. BOTTOM LEFT: Istanbul, luminous turquoise and indigo grand bazaar architecture, rich rugs, brass lanterns and gemstone stalls at dusk. BOTTOM RIGHT: Robo Rally, charming retro-futuristic teal and copper toy robot in a playful amber-lit factory, gears, graphic floor arrows. Each painting leaves calm darker upper quarter and lower eighth for real HTML title overlays later. Original artwork only. No text whatsoever.

The prompt's historical mention of HTML title overlays is generation metadata;
the current renderer paints box materials and keeps selected-game controls in
accessible HTML.

## Other current assets

- [Cover prompts](covers/prompts.json): DRM, Got Five, Pantheon and Rebel Princess.
- [Can’t Stop cover source](covers/cantstop-source.md).
- [Corner menu source](ui/README.md).
- [Material provenance and licenses](../materials/SOURCES.md).
