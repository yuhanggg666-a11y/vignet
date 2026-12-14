# Vignet

Four coding-agent skills for small animated scenes. Each one hands you a single self-contained HTML file that draws itself, offline, with nothing to load.

| Skill | What it makes |
| --- | --- |
| `vignet` | Lightweight interactive SVG figures. No WebGL, no dependency. |
| `vignet-worlds` | Textured 3D miniature places with articulated people at work. |
| `vignet-pixel` | Dithered pixel-art miniatures on a 2D canvas. |
| `vignet-dither` | Yards drawn on the Pixel kernel with a harder dither finish. |

## Install

```bash
npx skills add yuhanggg666-a11y/vignet --skill vignet -g
npx skills add yuhanggg666-a11y/vignet --skill vignet-worlds -g
npx skills add yuhanggg666-a11y/vignet --skill vignet-pixel -g
npx skills add yuhanggg666-a11y/vignet --skill vignet-dither -g
```

Every skill lives in `skills/<name>/` with its own `SKILL.md`, benchmark page, scripts, references and examples.

## Use

Ask your agent for the skill by name and describe the place:

```text
/vignet a harbour at dusk for the top of our README, brand colour #5b4ae0
```

The agent offers concepts, builds the one you pick, runs the validator and the browser look, and hands you `vignet-<name>.html`.

## Licence

MIT. Built on Diorama by Eduardo Calvo.

Site: https://trysa.si
