# Audio licenses

Place royalty-free music and SFX packs here once purchased by the owner.

## Expected layout (when packs arrive)

```
assets/audio/
  music/
    menu.ogg
    ch1_level.ogg
    boss.ogg
    victory.ogg
    defeat.ogg
  sfx/
    jump.wav
    land.wav
    …
  LICENSES/
    <pack-name>.txt   ← license / attribution for each pack
```

Until real files exist, `AudioCatalog` paths stay empty and `AudioService` no-ops — the game never crashes on missing audio.

**Owner supplies packs;** Cursor wires filenames into `AudioCatalog` and drops license text in this folder.
