# Credits and provenance

**Ahmet Şahin ([ahmtsahin](https://github.com/ahmtsahin))** created [PC Aquarium](https://github.com/ahmtsahin/pc-aquarium). The original aquarium supplied the process-as-fish idea, Windows wallpaper integration, system sampling, procedural rendering and the foundation for this work. Moonveil branched from [d2e0908](https://github.com/ahmtsahin/pc-aquarium/commit/d2e0908). Thank you, Ahmet.

**[themightyikari](https://github.com/themightyikari)** directs this independent Windows fork. The studio work includes lighting and terrain for seven habitats, new models and movement, the dock, camera and scene memories, pause controls, wallpaper interpolation, optional RTX experiments and this interactive field guide.

## Moonveil Cove · Seven connected reefs

The [interactive guide](https://themightyikari.github.io/moonveil-cove/) and [diver’s guide](COVE.md) use recordings and stills from the 3D development build of this fork. The opening reel cuts together the seven reefs. The [long swim](https://themightyikari.github.io/moonveil-cove/#tour) follows one continuous camera path. The clock measures aquarium time. The images and films use simulated PC activity. The frame-time plots come from two separate runs on one Windows PC. The [test record](docs/measurements.txt) lists settings, frame counts, fish observations and limitations.

The animated loading screen combines a [Moonveil reef capture](docs/moonveil.webp) and the [aquarium emblem](docs/art/mark.svg) with moving light and progress drawn in the app.

The head of David in Ruins uses the [Statens Museum for Kunst scan of cast KAS2232](https://open.smk.dk/en/artwork/image/KAS2232) from the Royal Cast Collection. The 1890 plaster cast is after Michelangelo Buonarroti. [The scan](https://commons.wikimedia.org/wiki/File:Michelangelo_Buonarroti,_Hoved_fra_statuen_af_David,_,_KAS2232,_Statens_Museum_for_Kunst,_3D_model.stl) is dedicated to the public domain under [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Moonveil converts it to a mesh, reconstructs normals and adds a weathered marble material. The drowned setting is fictional.

## Distribution

Cove branched from [Moonveil Studio](https://github.com/themightyikari/moonveil/commit/d3b08b9). [Cove 1.1.2](https://github.com/themightyikari/moonveil-cove/releases/tag/v1.1.2) includes the source, installer scripts, optional download helper and component notices. The installer includes the [DirectX Shader Compiler](THIRD-PARTY.md) and its license notices. It does not bundle NVIDIA runtimes. The optional helper offers a separate download under NVIDIA’s terms. The helper and the combined application are distributed under [GPL-3.0-or-later](LICENSE-streamline.txt). The installer uses [Inno Setup](https://jrsoftware.org/).

## Source and components


- Original aquarium code retains **Copyright (c) 2026 The PC Aquarium authors** and its [MIT notice](LICENSE).
- [Streamline bindings](cove/src/streamline.rs) were adapted from the GTezA vodka-v055-mods larp-gpu work. The changes include local paths, resource tagging, evaluation and diagnostics. The file carries **GPL-3.0-or-later**. See [the full license](LICENSE-streamline.txt). The complete fork includes GPL-covered code. The upstream MIT notice covers the original work.
- [Third-party notices](THIRD-PARTY.md) and [country data](cove/assets/README.md) retain their own terms. **IP to Country Lite** by [DB-IP](https://db-ip.com), December 2026, is converted into the local lookup table under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- The source distribution omits proprietary graphics runtimes, driver components, neural models and compatibility DLLs. Product names identify technologies and controls. The fork is independent of the original author and graphics vendors.
