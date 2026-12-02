# Kintsugi design notes

## Identity

A mended tea bowl on indigo paper. Kintsugi should feel calm, handmade and a little old, like a museum print you could stare at for an hour. It must not read like the many bright blue themes (Ethereal, Ethereal Nebula, Sapphire): the ground is a deep indigo washi, the window border is antique gold, and rust appears only in small accents. On the wallpapers the cracks are mended in glowing blue, not gold: blue seams are the theme's twist on kintsugi, and gold is kept for the frame.

## Materials and roles

| Material | Colour | Role |
| --- | --- | --- |
| Indigo washi | `#1c2147`, `#151a3d`, `#0f1332` | Window ground, menus, darker panels |
| Print ink | `#d6ceb1`, `#e8e2c8` | Body text and bright text. Softer than most dark themes, at 9.8:1 |
| Antique gold | `#b3a678`, `#d4b47e` | The accent and the window border; kintsugi gold in the terminal |
| Seam blue | `#7b99ff`, `#9fb8ff` | Secondary colour: focus, links, the low end of every graph |
| Rust lacquer | `#d2764c` | Errors, the hot end of graphs, one corner of the window border |
| Indigo grey | `#8a8ba6` | Dim text and comments |

## Terminal colours

Every terminal slot is a named material, not a generic hue: rust lacquer (red), kintsugi gold (yellow), matcha (green), pale glaze (cyan), seam blue (blue) and wisteria (magenta). All six stay readable on the indigo ground.

## Surfaces

- Window border: antique gold that warms into rust at one corner. This lets the rust show without a full rust frame, which would be too loud.
- Graphs (btop, cava, cliamp) all run the same way: deep indigo, then seam blue, then gold, peaking in rust.
- btop uses two box colours, gold for CPU and processes, seam blue for memory and network.

## Wallpapers

Four framed prints in one style, on the same indigo paper. Rules that hold across the set:

- The print sits off-centre in a thin rust frame with a small seal, with the indigo paper visible around it so windows have somewhere to sit.
- Clouds that touch the frame drift out over its edge, on either side. Nothing else breaks the frame.
- The style comes from Japanese screen prints, not their subjects: only the first wall has a mountain, pines and a sun.

## Avoid

- Bright or electric blue grounds, and blue-only terminal colours.
- Orange window borders, glow, gradients across large areas.
- Extra wallpaper subjects added just to fill a story.
