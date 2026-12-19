# Rings and backgrounds

![The Ring and Background groups](images/ring-background.webp)

## Choosing a ring

Open the **Ring** group. The row under **Design** shows the Atlas ring, the plain band and the last three rings you used. Click one to use it.

- **Vault** lists every ring in your `Ring Studio/Rings` folder, with a picture of each. Type to filter.
- **Upload** adds a ring from your computer (see below).

## Colour and share

- **Colour** tints the whole ring. White leaves it as drawn; any other colour tints it, which suits plain and metal rings best.
- **Share** is how much of the token the ring takes. Higher makes the ring and the art bigger in the token; lower leaves more room around it (for an aura, say).

## Adding your own ring

Click **Upload** in the Ring group and pick:

- **A ring picture** (PNG or WebP) with a see-through middle and a see-through outside. Ring Studio finds the opening by itself and says "Ring found." Odd shapes work: wings, spikes, shields, pendants.
- **A Foundry VTT ring set**: the sprite sheet **and** its `.json`, picked together. Ring Studio picks the right ring for the token's size, and the set's background if it has one.

The ring is copied into `Ring Studio/Rings` and chosen at once. Uploading a ring with a name already used adds it as `name 1`, `name 2` and so on: nothing is overwritten. To rename or delete a ring, rename or delete its files in that folder.

Making your own rings and ring sets, and fixing a ring whose edges come out wrong: [RINGS.md](https://github.com/v3rt1go/ring-studio-for-atlas-vtt/blob/main/RINGS.md).

## Backgrounds

Open the **Background** group and pick a **Source**:

- **None**: what's behind the art is see-through.
- **Colour**: a flat colour; click the swatch to change it.
- **Image**: a picture or a video. **Upload** one from your computer or pick one from the **Vault** (`Ring Studio/Backgrounds`). A video background makes the token animated.
- **Ring set's**: the background that comes with a Foundry ring set.

The background shows only through art with a transparent background, and stays inside the ring.
