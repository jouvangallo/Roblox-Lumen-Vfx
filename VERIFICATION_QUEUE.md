# VFX verification queue

[Master catalog](catalogs/master_catalog.json) · [Reading the evidence and licenses](README.md)

**Start with the 385 leads.** A verified listing can still be unsuitable for Roblox. Keep `rbx_asset_id` set to `null` throughout this research catalog. Update a record in place when evidence improves.

## 1. Resolve the open leads

| Priority | Records | What to check before use |
| --- | ---: | --- |
| Original rights | 361 | Search for `mirror-only`. Open the original OpenGameArt URL, match the author, filename and license, and check the description for upstream components. Confirm the file is still offered. |
| Bundled licenses | 11 | Open [Ember Lite 1](https://inkharbor.itch.io/ember-flipbooks-lite) and [Ember Lite 2](https://inkharbor.itch.io/ember-flipbooks-vol-2-lite). Read the supplied terms and `effects.json`. Eight columns alone do not give a row count. |
| Roblox attachments | 10 | Verify the second explosion, Pew's mesh pack, StarAsh and seven Yuruzuu effects. Confirm the actual component type and whether individual images or meshes may be reused. |
| Commercial scope | 1 | [Chadderbox's cloud pack](https://chadderbox.itch.io/low-poly-clouds-free) offers free game use. Confirm commercial terms and rights to the individual models. |
| Free access | 2 | Confirm zero-price checkout for [BoltLab](https://emimath.gumroad.com/l/procedurallighting) and [3D Simplex Noise](https://ko-fi.com/s/57d78944c1). Check original Blender files, dependencies and output rights. |

### Specific source findings

- **OpenGameArt.** Direct automated access was limited. [Cuzco's Explosion](https://opengameart.org/content/explosion) was retrieved directly. All other OpenGameArt listings came through [the Zuujis catalog](https://github.com/zuujis-cc0/cc0-catalog/blob/main/topics/art-2d.md) or its GitHub manifests. For 140 mirror PNGs, file hashes matched the manifests and dimensions and alpha were measured. Confirm the original pages even for those files. In the [RPG VFX pack](https://opengameart.org/content/rpg-vfx-pack), compare against [Unity Labs](https://unity.com/blog/engine-platform/free-vfx-image-sequences-flipbooks) to avoid republishing the same effect twice. Three mirror PNGs failed to decode and were omitted. Recheck `vfx_sequence_x32_earth.png`, `vfx_sequence_x64_fire_2.png` and `vfx_sequence_x64_smoke_2.png` against the original archive.
- **DevForum.** [aehser's first attachment](https://devforum.roblox.com/t/2-free-realistic-flipbook-particle-explosions/3035597) has a measured 1024×1024 canvas, 8×8 visible cells and alpha ranging from 0 to 255. Both inline Roblox ID links point to the same destination in the retrieved post. Compare the second Drive file independently. [Pew's pack](https://devforum.roblox.com/t/open-source-mesh-flipbook-pack/3635032) uses multiple images on meshes. Inspect the linked files and dependencies without running embedded code. For [Yuruzuu](https://devforum.roblox.com/t/yuruzuus-open-source-vfx/1840021) and [StarAsh](https://devforum.roblox.com/t/%E3%80%8Eopensource-vfx%E3%80%8Fstarash/1944572), check for expired attachments, third-party references and permission to extract components.
- **Mixed editions.** Confirm the filenames inside [HoaKit Standard](https://hoakit.itch.io/pixel-vfx-pack) before splitting its 78 free effects. The 128-effect list includes paid content. In [Olaf's stylized pack](https://olaf-dev.itch.io/stylized-3d-vfx-meshes-100-pack), only the ten marked meshes and three sample textures are indexed. Its [Sci-Fi Starter](https://olaf-dev.itch.io/10-free-sci-fi-cyberpunk-hologram-3d-vfx-godot-4-unity-urp-sfx-starter-pack) has a different license.
- **Unavailable packs.** Nine 1.snipper listings showed “This asset pack is currently unavailable” in the download area, including [Fire FX](https://1snipper.itch.io/fire-fx-8-animated-sprites-cc0) and [Water & Ice FX](https://1snipper.itch.io/water-ice-fx-10-animated-sprites-cc0). These were excluded. Recheck availability before adding them.
- **Restricted use.** Keep `gd3-` and `gd4-` entries on hold. Both [GDQuest 3](https://github.com/gdquest-demos/godot-visual-effects) and [GDQuest 4](https://github.com/gdquest-demos/godot-4-VFX-assets) separate NC artwork from MIT code. Check the [KanaWorks asset license](https://github.com/kanaworksai-hue/kanaworks-sakuga-vfx) before any use. Confirm eligibility, affiliate revenue, visible credit and the restriction on raw redistribution. Check each `custom-license` record against the creator's current terms and [Roblox Creator Terms](https://en.help.roblox.com/hc/en-us/articles/115004647846-Roblox-Terms-of-Use).

## 2. Verify files, grids and channels

### Page and download

- [ ] Open `source_url` in a signed-out window. Match title, author, free edition, download name and terms. Check the destination after every redirect.
- [ ] Click the actual download. Confirm an accessible free file, a genuine zero-price choice or a clearly identified free sample. A working landing page can hide an expired download, paid checkout or removed file.
- [ ] If needed, use the browser's **Network** panel and reload. Check the final response and content type. A `200` sign-in page is still a failed download. Retry `429` or temporary server errors later. Review `401` or `403` as access limitations. Treat `404`, `410`, deletion notices, unrecognized redirects and unrelated replacements as broken until resolved.
- [ ] Search the exact title and author for a new official location. Preserve the existing `id`. Record the date, old and new URLs, filename, terms and reason for the change in the commit description. Keep the record as `lead` while unresolved. Remove a confirmed rip or withdrawn work from the active list.
- [ ] Keep source terms, date, notices, attribution, modifications and archive version with your private working copy. Avoid posting archive contents, temporary links, access tokens or watermarked previews.

### Flipbook layout

- [ ] Read the source atlas or metadata first. Check columns, rows, frame width and height, margins, gaps, trim offsets, rotation, anchor, frame order, count, timing and loop flags.
- [ ] With uniform unpadded cells, divide canvas width by cell width and height by cell height. With outer margins, subtract the two horizontal or vertical margins first. Add one gap to the remaining span, then divide by the cell dimension plus one gap. Repeat on the other axis. Confirm both quotients are integers.
- [ ] Overlay grid lines at actual pixel size. Inspect the first and last cells and every row transition. Scrub all frames. Look for misplaced centers, cropped glow, missing frames, multiple clips, repeated tails and unused cells. A square canvas alone cannot determine a grid.
- [ ] Record `grid` as `"columnsxrows"`. Keep `null` for unknown grids, irregular or rotated atlases, loose sequences and standalone assets. A strip 768×48 with 48×48 cells is `"16x1"`. A three-dimensional mesh is still `kind: mesh` even if paired with texture animation.
- [ ] Check the actual particle layout against [Roblox's flipbook guide](https://create.roblox.com/docs/effects/particle-emitters#flipbooks). Presets are 2×2, 4×4 and 8×8. Custom grids also exist. Test the chosen layout, spacing and playback in Studio. Leave transparent gutters for filtering. The documented frame-rate ceiling is 30 fps. Check timing after converting faster sources.

| Case | Expected check |
| --- | --- |
| `north-retro-ground-aura` | 4×4 capacity is 16. The listing says 12 active frames. Inspect the other four. |
| `kana-water-impact-01` and `kana-wind-impact-01` | Both have 8×8 grids. Their metadata reports 45 and 41 active frames respectively. |
| `unity-labs-explosion01` | The filename says 5×5, but 1024 ÷ 5 is 204.8. Use the original sequence or recover boundaries before repacking. |
| `unity-labs-candlesmoke01` | The 20×4 filename and 1024px width also require manual review. |
| `unity-labs-fireball01` to `04` | The TGAs are RGB with black corners. Check the blend before assigning `additive_black`. The EXR channels are unchecked. |
| `seamproof-flame-aura` | Source uses multiple 8×4 portrait sheets for a 128-frame loop. Confirm sheet order and retime from 60 fps. |
| `ghost-city-` and `grid-inferred` | Compare inferred strip direction or cell size to original atlas data. Keep `null` if it cannot be resolved. |
| `sbs-transition-dissolve` | Black means opaque in these loose masks. Convert coverage before combining the frames. |

### Alpha and color

- [ ] Open the **original** file in an editor with channels and a checkerboard. Inspect the alpha histogram or minimum and maximum. Indexed PNGs can also contain transparency. A four-channel image can have fully opaque alpha.
- [ ] Use `transparent` for real cutout or graded opacity. Pixel-check black, white and saturated backgrounds. Inspect soft edges and empty corners. A dark or bright halo can indicate a matte or incorrect premultiplication. Retest after conversion and resizing.
- [ ] Use `additive_black` only for a documented or tested black-backed effect intended for additive/screen blending. Check [MOLOTO's beam bonus](https://milansjpg.itch.io/moloto-vfx-free-sampler) separately from its custom-license samples. A black background or a suggestion to use additive blending alone is insufficient.
- [ ] Keep `unknown` for opaque grayscale masks, unexamined channels and mesh-only records. Check whether white or black indicates coverage. Packed noise can carry randomness in its A channel. Inspect EXR channels and linear brightness before converting to PNG.
- [ ] Use `pbr` for material maps. Check albedo, normal, roughness and any packed data individually. For [Taproot decals](https://taproot-solutions-llc.itch.io/free-surface-decals), inspect opacity in the color map. For trails, test both ends and both long edges against contrasting backgrounds.

### Mesh and moderation

- [ ] Confirm the actual mesh file or source template. Inspect scale, pivot, triangle count, normals, backfaces, UV direction, texture paths and material dependencies. For rings and cones, check the central axis. For slashes, check the leading edge and taper. For debris, assess repeated instances.
- [ ] For Blender sources, disable automatic script execution while inspecting. Check linked assets and external dependencies. Confirm that evaluated geometry or rendered frames survive export. Imported geometry may lose procedural animation or shader behavior.
- [ ] Verify rights to upload, share and modify the content under the intended account or group. Check [Roblox asset permissions](https://create.roblox.com/docs/production/creator-store) and [moderation rules](https://en.help.roblox.com/hc/en-us/articles/21416271342868-Content-Moderation-on-Roblox). Quarantine suspicious rips, trademarked symbols and unlicensed game or anime extracts. Do not retry removed assets to bypass moderation.

## 3. Exact search queries for expansion

Paste one line at a time into a web search engine. These are discovery queries. Open and inspect the publisher page before adding a record.

```text
site:devforum.roblox.com/t/ "Community Resources" "VFX" "free" "textures" -plugin
site:devforum.roblox.com/t/ "flipbook" "explosions" "credit"
site:devforum.roblox.com/t/ "open-source" "mesh" "VFX" "pack"
site:devforum.roblox.com/t/ "particle" "free" "healing" "aura"
site:github.com "CC0" "VFX textures" particles trail slash
site:github.com "flipbook" "assets" smoke fire "license" sprite sheets
site:github.com "VFX" "mesh" "cone" "ring" "MIT"
site:github.com "shader" "simplex" "noise" "MIT" textures
site:github.com "dissolve" "mask" "png" "CC0"
site:itch.io "CC0" "sword slash" "sprite sheets" free
site:itch.io "CC0" "impact" "sparks" "horizontal" "frames"
site:itch.io "CC0" "explosion" "smoke" "4x4" flipbooks
site:itch.io "free" "lightning" "beam" "VFX" "CC0"
site:itch.io "water" "foam" "spritesheets" "commercial" free
site:itch.io "CC0" "healing aura" "loop" "sprite"
site:itch.io "CC0" "shockwave" "free sample" VFX
site:itch.io "noise" "Worley" "Perlin" "CC0" "PNG"
site:itch.io "CC0" "trail" "radial" "texture" "VFX"
site:itch.io "decal" "scorch" "PBR" "free"
site:opengameart.org/content/ "CC0" "animated particle effects" spritesheet
site:opengameart.org/content/ "CC0" "magic" "slash" "explosion"
site:opengameart.org/content/ "CC0" "shockwave" "Blender"
site:opengameart.org/content/ "CC0" "masks for particles"
site:polyhaven.com/a/ debris rock stone CC0
site:poly.pizza/m/ "Cloud" "Public Domain" low poly
site:sketchfab.com/3d-models "cone" "Download" "CC Attribution" -traffic
site:itch.io "VFX" "GLB" "free sample" "slash" "dome"
site:itch.io "3D" "VFX" "shockwave" "tornado" "spike" free
site:gumroad.com/l/ "Geometry Nodes" "VFX" "free" "commercial"
site:gumroad.com/l/ "Geometry Nodes" "lightning" "CC BY"
"Blender" "geometry nodes" "disintegrate" "free download" license
"CC0" "stylized clouds" Blender mesh download
```

## 4. Prevent duplicates and validate the commit

1. Read the master and every existing shard. Match `id` first, then compare the canonical publisher URL **plus** the pack-relative filename or named effect. Keep distinct files that share a product page. Check renamed packs, ports and mirrors against creator names and file hashes.
2. Count the same pixels at another resolution, on another background or in a different engine package once. Compare previews, dimensions, frame timing and geometry when hashes differ. If replacing a pack with individual files, reconcile the parent record so the same material is not counted twice.
3. Preserve exactly the twelve fields used by the master. Require unique stable IDs, usable source URLs, nonempty tags, allowed values and a literal `null` for `rbx_asset_id`. Keep uncertain grids null. Check for duplicate object keys, trailing commas, comments and pasted Markdown fences.
4. Save as UTF-8. Reopen the Raw URL signed out and confirm the file parses as one JSON array. For this snapshot, compare the first and last IDs and totals with the [README](README.md). Update counts after future commits.

