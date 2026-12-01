# Known Bugs and TODO

## Known Bugs

### Summer Festival Yukata (C356) duplicates Shrine Festival Yukata (C156)
Summer Festival Yukata (C356) appears visually identical to Shrine Festival Yukata (C156) for the author — both show the same mesh in-game. This may indicate C356 shares the same visual as C156 or they overlap. The config.yaml references SK_PC0002_C356.uasset but the rendered mesh matches C156.

### Yukari Dorm Kitchen Apron (C159) may show default mesh
The C159 mesh exists in base game IoStore but its skeleton reference (`SK_PC0002_C159_Skeleton`) and most materials (`MI_CH_OlMk_001/002`, `MI_PC0002_C159_*`) do not exist in the game IoStore. The apron may fail to render correctly or show default mesh/materials.

### Duplicates with base game entries
Costume Framework registers new costume entries via config.yaml but cannot suppress base game costume entries. Costumes that exist in both the base game IoStore and this overlay (e.g., C159 Dorm Apron, C355 Hotel Yukata, C356 Summer Festival Yukata) will appear as duplicate menu entries — one from the base game and one from this overlay.

### Broken costumes excluded
Player EO_304, EO_305, EO_307 are not included in this overlay:
- **EO_304**: No texture imports (truncated .uexp ~164KB vs ~1.6MB)
- **EO_305**: Uses C155 materials, falls back to default uniform
- **EO_307**: Missing skeleton import, uses different ABP (ABP_PC0001_C501 vs SKEL_Human)

## TODO

### Costumes to add
- [ ] Yukari: additional C-mesh costumes beyond C159/C355/C356
- [ ] Player (PC0001): EO_302 Dorm Kitchen Apron, EO_355
- [ ] Junpei/Stupei (PC0003): EO_355
- [ ] Mitsuru: EO_355
- [ ] Akihiko: EO_355
- [ ] Aigis: EO_356
- [ ] Ken/Koromaru/Metis: EO_1000

### Testing
- [ ] Test all costumes in-game and document which ones render correctly
- [ ] Verify no duplicates with base game entries for each costume
- [ ] Test C159 Apron skeleton/material rendering (may need base game assets)

### Mod improvements
- [ ] Add more costume configs to cover all Extended Outfits costumes
- [ ] Document any crash-causing costumes
- [ ] Consider adding `display_name` field support if Costume Framework supports it
