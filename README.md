# image-to-ascii

Converts an image into colored ASCII art as SVG, HTML, JSON or plain text.

![A drawing of a poppy next to its colored ASCII version](docs/example.png)

The right side comes from `uv run image-to-ascii docs/poppy.png -o out.json --width 100 --bright-is-dense`, drawn in the Monocraft font on a dark background.

```bash
uv run image-to-ascii blue_flower.png -o output/out.json --width 150
```

The format follows the `-o` extension (`.svg`, `.html`, `.json`, else text) unless `--format` is given.

## Character ramp and aspect

- `--ramp STR` sets the characters, ordered sparse to dense (default: `" .:-=+*#%@"`).
- `--ramp-preset {blocks,classic,minimal}` selects a named ramp. It cannot be combined with `--ramp`.
- `--char-aspect FLOAT` (> 0, default 0.52) is the cell width/height ratio used to scale the output height.

## JSON format

`--format json` writes a document that validates against [`schema/ascii-art.v1.schema.json`](schema/ascii-art.v1.schema.json):

```json
{"schemaVersion":1,"width":3,"height":1,"generator":"image-to-ascii 0.3.0","rows":[[["aa","#ff000a"],[" ",null]]]}
```

Each row is a list of runs `[text, "#rrggbb" | null, alpha?]`. `null` means uncolored (spaces). `alpha` (0..1) is optional and only emitted for colored runs that are not fully opaque.

Versioning (SemVer): a breaking change to the format bumps the major version (`schemaVersion` and a new `ascii-art.vN.schema.json`). Additive changes such as optional fields are minor. Releases are tagged `vX.Y.Z`; the release workflow attaches the schema file to the release, and the schema's `$id` is that asset's download URL (`https://github.com/zinni0/image_to_ascii/releases/latest/download/ascii-art.v1.schema.json`).

## License

MIT, see [LICENSE](LICENSE).
