# Utils

Package: `internal/utils`

## Purpose

Typed parameter extraction helpers for `map[string]any` param maps. Used by actor and feature factories that receive loosely-typed params from two sources: direct Go construction (exact types) and JSON deserialization (numbers arrive as `float64`, structs as `map[string]any`).

---

## Helpers

`Int`, `UInt64`, `Bool`, `String`, `StringSlice`, `Uint64Slice` — each takes a param map, key, and default. They return the extracted value and an error if the key exists with the wrong type; if the key is missing or nil, the default is returned silently.

The numeric helpers (`Int`, `UInt64`) accept both the exact Go type and `float64` so JSON-decoded values work without a separate fixup step.

`WrapError(err, er error) error` — accumulates errors: if `err` is nil returns `er`, otherwise wraps both with `%w: %w`.

---

## Usage

```go
id, err := utils.UInt64(params, "id", 0)
hp, err := utils.Int(params, "hp", 10)
name, err := utils.String(params, "name", "unnamed")
```

`types.ApplyParams` calls these internally when applying a `Params` schema to a raw map.
