# Roblox VFX catalog

[Open the master catalog](catalogs/master_catalog.json) · [Check a source or add a new one](VERIFICATION_QUEUE.md)

**1,680 records · 320 distinct source URLs · 616 records labeled CC0-1.0**  
Research snapshot • 25 December 2026

A searchable index of free VFX resources, conditional licenses and leads for Roblox creators. It contains metadata and links only. Every `rbx_asset_id` is `null`. No asset was uploaded to Roblox or tested in Studio.

| Kind | Verified | Lead | Total |
| --- | ---: | ---: | ---: |
| Flipbooks and animation sources | 639 | 277 | 916 |
| Textures, masks and material sets | 552 | 70 | 622 |
| Meshes and geometry sources | 104 | 38 | 142 |
| **Total** | **1,295** | **385** | **1,680** |

## Start with a useful file

Search [the JSON](catalogs/master_catalog.json) for the ID in the left column. For the simplest licensing review, start with `"verification": "verified"` and an exact `"license": "CC0-1.0"`. Skip `source-only` if you need an existing image or mesh. That leaves **595** CC0 records, including packs and texture families.

| Find this ID | What you get |
| --- | --- |
| [`unity-labs-fireball01`](https://unity.com/blog/engine-platform/free-vfx-image-sequences-flipbooks) | CC0 fireball. The 8×8 TGA is RGB with black corners. Check the blend or prepare an opacity mask. |
| [`aehser-explosion-1`](https://devforum.roblox.com/t/2-free-realistic-flipbook-particle-explosions/3035597) | Custom game-use permission. The first attachment is a 1024×1024 RGBA sheet with 64 cells. |
| [`testudio-steel-sword-slash`](https://testudio.itch.io/rpg-combat-pixel-vfx-pack-cc0) | CC0 eight-frame strip. The pack also includes a looping heal, lightning, a portal and fire. |
| [`north-retro-ground-aura`](https://cs5475.itch.io/free-retro-3d-effects) | CC0 aura loop. Only 12 frames play in the 4×4 grid. |
| [`living-world-surface-foam`](https://zimraz.itch.io/living-world-fx-rainy-soapy-free) | Transparent foam sheet. Commercial projects allowed. Standalone redistribution prohibited. |
| [`tilewise-worley-f1`](https://sheetwise.itch.io/tilewise-noise-textures) | CC0 cellular breakup mask. The same source offers Perlin and ridged noise. |
| [`aliko-trail-loop-beam-512x128`](https://aliko-labs.itch.io/free-vfx-texture-sampler) | Beam strip in a CC BY sampler with a radial gradient, slash arcs and shockwave ring. Credit required. |
| [`olaf-scifi-cyber-katana-neon-slash`](https://olaf-dev.itch.io/10-free-sci-fi-cyberpunk-hologram-3d-vfx-godot-4-unity-urp-sfx-starter-pack) | CC0 GLB/OBJ geometry. Look in the free Sci-Fi Starter for domes and a vortex. |
| [`base-dashed-torus`](https://github.com/M3-org/base-meshes) | CC0 ring geometry. Search the same repository for `dome.glb`, `rock_01.glb` and `pyramid_spike.glb`. |

## Publish these three files using GitHub in a browser

This example uses a **public** personal repository named `roblox-vfx-catalog` so the Raw URL works for signed-out readers. Creating it publishes the text you commit. Keep credentials, private links and third-party binaries out of it.

```text
roblox-vfx-catalog/
├── README.md
├── VERIFICATION_QUEUE.md
└── catalogs/
    └── master_catalog.json
```

1. **Create the repository.** Sign in to GitHub. Click the **+** menu at top right, then **New repository**, or open [the prefilled new-repository form](https://github.com/new?name=roblox-vfx-catalog&visibility=public). Choose your personal account under **Owner**. Confirm the repository name and **Public** visibility. Turn **Add README** on. Leave the template, `.gitignore` and license options unset. Keep other defaults. Click **Create repository**. GitHub makes the initial README commit. Note the branch name on the **Code** tab. The examples below use `main`.
2. **Replace `README.md`.** Click the existing file, then the **pencil**. Select all text inside the editor and paste this entire Markdown file, starting with its `#` heading. Use the original Markdown text, including its formatting characters. Click **Commit changes…**. Enter `Document catalog scope, licenses and Raw URLs`. Choose **Commit directly to the main branch** if offered and click **Commit changes**.
3. **Create `catalogs/master_catalog.json`.** Click **Code** to return to the repository root. Choose **Add file → Create new file**. In the filename field type `catalogs`, then `/`, then `master_catalog.json`. GitHub turns `catalogs` into a folder when the file is committed. Paste the complete JSON array, from the first `[` to the last `]`, without Markdown fences. Commit directly as in step 2 with `Add master VFX catalog`.
4. **Create `VERIFICATION_QUEUE.md`.** Click **Code** again. At the root, select **Add file → Create new file**. Enter `VERIFICATION_QUEUE.md` with no folder prefix. Paste the entire Markdown file. Commit with `Add source and asset verification queue`.
5. **Check the tree.** At the root you should see the two Markdown files and one `catalogs` folder. Open the folder. It should contain only `master_catalog.json`. Check capitalization and make sure no filename ends in `.txt`. If a branch rule requires a pull request, merge the changes into the default branch before testing its URL.

If pasting the large JSON is difficult, replace step 3 with **Add file → Upload files** from the repository root. Drag in the local **catalogs folder** containing the JSON. Check that the staged path is exactly `catalogs/master_catalog.json` before committing. Use just one method.

GitHub documents [creating a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository), [editing a file](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files), [creating nested files](https://docs.github.com/en/repositories/working-with-files/managing-files/creating-new-files) and [uploading files](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository).

## Copy and test the Raw URL

Open **Code → catalogs → master_catalog.json → Raw**. Copy the browser's address bar with **Ctrl+L**, then **Ctrl+C** on Windows. The copy-content button copies the text itself. A link containing `/blob/` opens GitHub's file viewer.

These are URL templates. Replace `OWNER` with your account name. Keep the actual branch name and the form GitHub gives you.

```text
https://raw.githubusercontent.com/OWNER/roblox-vfx-catalog/refs/heads/main/catalogs/master_catalog.json
https://raw.githubusercontent.com/OWNER/roblox-vfx-catalog/main/catalogs/master_catalog.json
```

Open the copied address in a private window. The result should be the JSON array or a downloaded JSON file. Check for `north-retro-ground-aura` at the start and `oga-spikey-ball` at the end of this snapshot. A sign-in page, HTML or a 404 fails this check. Never share a URL containing an access token.

A branch URL follows later commits. For a fixed snapshot, return to the normal GitHub file page, press **Y** to pin the current commit, then click **Raw**. Confirm the copied URL contains the commit hash. See [GitHub's Raw instructions](https://docs.github.com/en/repositories/working-with-files/using-files/viewing-and-understanding-files) and [permalink instructions](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files).

## Read the evidence

A record can identify a named effect, file, pack, texture family or exportable source. Multiple entries can share a page. `id` identifies a record across revisions. `kind` describes the resource or intended export. `category` and `tags` describe its VFX use.

| Verification | Meaning |
| --- | --- |
| `verified` | A retrieved publisher page, repository, archive or official index identifies the item and states applicable terms. This covers source evidence only. Downloads, third-party ownership, platform rights and Studio compatibility need their own checks. |
| `lead` | An identifiable candidate has an open issue such as original licensing, download access, a mixed bundle or an indirect listing. Keep it on hold. |
| `unverified` | Reserved for unchecked records without enough supporting evidence. None are included in this snapshot. |

- `png-checked` and `tga-checked` mean decoded pixels were checked for dimensions and alpha range. `glb-checked` means the binary header and mesh metadata were inspected. `metadata-checked` identifies individual flipbook metadata. `archive-listed` means the official asset index and sitemap were matched.
- `mirror-only` means an OpenGameArt link came from the [Zuujis index](https://github.com/zuujis-cc0/cc0-catalog/blob/main/topics/art-2d.md). The original listing was not retrieved. Some mirror files were measured directly. Their rights still need confirmation. The separate Kenney records use the [pack mirror and bundled licenses](https://github.com/GeorgeQLe/assets-vfx-particles).
- `source-only` flags templates, loose sequences and bundles requiring extraction checks. This includes 326 templates. A Blender scene, shader or effect generator requires a separate export. `pack` and `family` group resources when individual files or variants should be reviewed together.
- `grid` is source columns × rows, written as `"8x4"`, or `null` for unknown or inapplicable. It describes the individual strip when one is listed. `grid-inferred` marks estimates. `filename-grid` comes from an archive filename. `grid-listed` comes from the author. Check the actual number of active frames.
- `alpha_type` is `transparent` for documented or measured transparency, `additive_black` for a known black matte intended for additive/screen use, `pbr` for material maps, or `unknown` when none is established. An opaque grayscale mask can be useful with `unknown`.

## License and Roblox review

The repository offers links and research notes. It grants no license to the linked art. Keep a copy of the exact source, file, license and credit requirements for each asset you use.

- **[CC0](https://creativecommons.org/publicdomain/zero/1.0/)** is the first choice. Check provenance, trademarks, likenesses and third-party components. A mirror's CC0 label alone is insufficient.
- **[MIT](https://choosealicense.com/licenses/mit/)** requires retaining the copyright and permission notice in copies or substantial portions of the software. Read any `NOTICE` file and check separate terms for images, fonts, demo art and exports.
- **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)** requires attribution. Keep the author, title, source, license link and a description of changes. For the [Aliko sampler](https://aliko-labs.itch.io/free-vfx-texture-sampler), use “VFX textures: Free VFX Texture Sampler by Aliko Labs (https://aliko-labs.itch.io) (CC BY 4.0)” with the license link and edits. For [Cone](https://sketchfab.com/3d-models/cone-91575569962c447a93d15c0fff5c6d26), credit matejv.
- **[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)** restricts commercial use and requires credit and share-alike terms for shared adaptations. The 25 GDQuest art entries are on hold for Roblox publication. The MIT grant for the demo code does not cover that artwork. See [GDQuest's license split](https://github.com/gdquest-demos/godot-4-VFX-assets).
- **[KanaWorks](https://github.com/kanaworksai-hue/kanaworks-sakuga-vfx)** requires visible credit `VFX: KanaWorks_AI (@KanaWorks_AI)`. The free grant applies only below USD 1 million in prior fiscal year gross revenue including affiliates. No standalone asset packs. Check `LICENSE.md`, whose Japanese terms govern.
- **Other custom licenses** can permit finished games while prohibiting standalone sharing, sublicensing or redistribution of modified files. Check Roblox's required rights before uploading. Keep raw artwork out of this catalog and out of public asset packs unless the creator expressly permits that use.
- **Moderation and copyright** apply separately. Reject game rips, copied anime frames, logos, unlicensed fan recreations and uncertain provenance. A public asset ID or prior moderation pass does not establish ownership. Copyright complaints, including DMCA notices, can lead to removal. Never re-upload removed material to evade moderation. Review [Roblox's terms](https://en.help.roblox.com/hc/en-us/articles/115004647846-Roblox-Terms-of-Use), [moderation guidance](https://en.help.roblox.com/hc/en-us/articles/21416271342868-Content-Moderation-on-Roblox) and [asset permissions](https://create.roblox.com/docs/production/creator-store).

