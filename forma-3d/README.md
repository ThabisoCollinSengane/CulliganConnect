# Forma: notes for a 3D tool for builders

Research notes, not part of the CulliganConnect app. Kept here to try a separate idea: software for
builders, bricklayers, architects, boilermakers and anyone who makes physical objects.

Tested on 4 Dec 2026 with Forma **0.4.4** (npm package `forma-3d`).

## What Forma is

A small 3D modelling engine made for AI agents, by `wrong-nebula`
(https://github.com/wrong-nebula/forma). You describe a part in a few lines of text, and it builds a
solid 3D model, checks it, and exports it.

- **Tiny:** about 0.8 MB as WebAssembly, so it runs in Node, browsers, Vercel/Cloudflare edge
  functions and Supabase Edge Functions. No GPU needed. (Headless Blender is about 950 MB.)
- **Fast:** our examples built in 13–35 ms. Building plus all exports took about 0.2 s.
- **Checks its own work:** after every build it prints, per part, whether it's watertight (`WT=ok`),
  non-manifold edges (`NM=0`), volume, and bounding box. A 3D printer or CNC needs watertight.
- **Real units:** `units("mm")` (also `cm`, `m`, `in`, `ft`). `.3mf` and `.step` files carry the unit.
- **Exports:** `.glb` (3D viewer / web), `.3mf` and `.stl` (3D printing), `.step` (CAD, faceted:
  flat faces only, no true curves), `.obj`, `.png` (4-view picture), `.svg` (dimensioned drawing).
- **Imports:** `.glb`, `.obj`, `.stl`.
- **AI hookup:** an MCP server (`npx -y -p forma-3d forma-3d-mcp`) so Claude and other AI tools can
  build models directly.

## Licence: read before selling anything

Forma is **GPL-3.0-or-later**. In plain words (not legal advice):

- **Running it on your own server** (users send a request, get a file or picture back) is generally
  fine for a closed, paid product. GPL-3.0 is not AGPL, so server use alone does not force you to
  publish your code.
- **Shipping it to users' devices** (a desktop/phone app, or the WASM file loaded in their browser)
  counts as distributing it. Then your app's code that includes Forma must also be released under
  the GPL.
- If you want it inside a closed app, ask the author about a commercial licence, or keep Forma on the
  server side only.

## Run it

Needs Node.js 18+.

```bash
npm install forma-3d
npx forma-3d spec                         # one-page language reference
npx forma-3d eval --strict wall.forma     # build + checks + measurements
npx forma-3d draw --out wall.svg wall.forma   # dimensioned drawing
npx forma-3d eval --strict --out part.3mf part.forma
```

For colour pictures of several parts use the JS API (the CLI's `--render` ignored `--scene` in
0.4.4, which looks like a bug). See `examples/run.mjs`:

```bash
node examples/run.mjs "$(pwd)/node_modules/forma-3d" examples/keyring   # writes .png .glb .svg .3mf
```

## The language (Forma-Pipe) in one screen

Z is up. Default unit is metres unless you write `units("mm")`. Each line is
`name = shape | operation | operation ...`.

- **Shapes:** `box(x,y,z)`, `cyl(r,h)`, `cone(r0,r1,h)`, `sphere(r)`, `torus(R,r)`, `pipe(outer,inner,h)`,
  `extrude2d([(x,y),...], z0, z1, holes=)` (floor plans), `revolve`, `loft`, `tube`, `gear`,
  `thread`, `text3d("TEXT", height=, depth=)`
- **Combine:** `add(b, at=)`, `cut(b, at=)` (holes, openings), `intersect(b)`
- **Repeat:** `array(n, step)`, `radial(n, r=)`, `mirror(x)`
- **Shape edges/faces:** `bevel(vertical|top_rim|..., width)`, `shell(thickness)`, `extrude`, `inset`,
  `subsurf`
- **Place:** `move`, `rot`, `scale`, `align(x|y|z, min|center|max, value)`, `on(base)`, `align_z0(z)`
- **Look:** `mat("name", color=(r,g,b), roughness=, metallic=)`
- **Measure:** `section(part, z)` = cut through at height z: area + perimeter; `clearance(a, b)` =
  gap between two parts.

## Examples in this folder

| File | What it is | Result |
| --- | --- | --- |
| `examples/wall.forma` | 3 m × 2.4 m brick wall, 110 mm thick, 1.2 × 1 m window | 0.66 m³ of brickwork; section through the window 0.198 m². Drawing: `wall-blueprint.png` |
| `examples/keyring.forma` | 56 × 24 × 4 mm keyring with orb and raised text | 3 watertight parts, `keyring.png` |
| `examples/stand.forma` | phone stand: base, 18° back with cable hole, lip, text | 5 watertight parts, `stand.png` |

The wall, in full:

```
units("mm")
wall = box(3000, 110, 2400) | align_z0(0)
  | cut(box(1200, 200, 1000), at=(0, 0, 1500))
  | mat("brick", color=(0.62, 0.27, 0.18), roughness=0.9)
section(wall, 1500)
```

Checked by hand: 3000 × 110 × 2400 − 1200 × 110 × 1000 = 660,000,000 mm³ = 0.66 m³. Matches.

## What it could do for builders

Things Forma already gives you that a builders' tool could sell:

- **Quantities:** volume per part (concrete, brickwork, steel) and wall face area. Example: the wall
  above is 7.2 m² − 1.2 m² window = 6.0 m² of face. Bricks = area × bricks per m² (check the local
  rule of thumb, often around 50 per m² for a single-brick wall).
- **Drawings:** a dimensioned 4-view drawing (`forma draw`) from a few lines of text.
- **Fit checks:** `clearance(a, b)` to check a pipe, door or beam fits.
- **AI input:** a client describes the job in words ("boundary wall 30 m long, 1.8 m high, gate
  3 m"), the AI writes the Forma lines, Forma builds it, the tool prints drawing + quantities.
- **Fabrication files:** `.3mf`/`.stl` for 3D-printed parts, `.step` for workshops (flat-faced).

## Limits we hit

- `text3d` letters are a blocky pixel font.
- The drawing dimensions only the outside size, not openings such as the window.
- `.step` export is faceted (no true curves), so it isn't a full CAD replacement.
- Simple solid geometry only. No characters, sculpting or anime; use Blender for that.
- No building materials, regulations (SANS 10400), or costs built in. That part would be your
  product.
