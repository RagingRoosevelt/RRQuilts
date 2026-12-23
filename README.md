# RRQuilts is now Prunus Quilts

RRQuilts is now **Prunus Quilts**, at **<https://quilting.prunusdomestic.com/>**, developed in
[RagingRoosevelt/quilting_prunusdomestic_com](https://github.com/RagingRoosevelt/quilting_prunusdomestic_com).
Report problems and ideas there.

This repository serves the old address, <https://theodorelindsey.io/RRQuilts/>, with the **moving
build**: the app in a mode that only does one thing. A browser that kept RRQuilts data at the old
address (drafts, My library and packs, fabric pictures, settings, recent files) is shown what's there
and can move it to the new address or download it. Any other visit goes straight to the same page at
the new address, links and their query included (`?open_demo=`, `?open_gist=`, `/libraries?add=`);
with data still here, a link first asks whether to follow it now or move the data first.

Files saved by RRQuilts (`.rrq`, `.rrqlib` and so on) open in Prunus Quilts as they are.

`docs/` is the build, published by GitHub Pages. It also keeps the file format schemas at
`/RRQuilts/schemas/` for files and library tools that name them. The source and the history up to
0.11.1 are in this repository's history and in the new one.

Rebuilt from the new repository (spec 053): `make moving`, then copy `dist/moving` to `docs/`.
