# Plan: SpellSpec type and SpellRegistry (issue #26)

## Context

Milestone 3 needs spell infrastructure before individual spells can be implemented.
The `ClassRegistry` pattern is already established; this issue mirrors it for spells.
A `Spell` struct and `spec.go` already exist in `specs/spell/` but need a rename.
The registry comment stub in `registry.go` just needs to be wired.

## Decisions

- Rename `Spell` → `SpellSpec` in `specs/spell/spec.go` to match `ClassSpec` convention.
- `RegisterAll()` is a no-op stub; individual spells added per follow-on issue.
- Keep filename as `spec.go` (matches `specs/class/spec.go` pattern).

## Files to modify

| File | Change |
|---|---|
| `internal/domain/specs/spell/spec.go` | Rename struct `Spell` → `SpellSpec` |
| `internal/domain/registry/spell_registry.go` | New file — SpellRegistry mirroring class_registry.go |
| `internal/domain/registry/registry.go` | Add `Spells *SpellRegistry` field; wire in `New()` |
| `internal/domain/registry/registry_test.go` | Add SpellRegistry tests mirroring class registry tests |

## Implementation details

### `specs/spell/spec.go`
Rename `Spell` → `SpellSpec`. No other changes.

### `registry/spell_registry.go`
Mirror `class_registry.go` exactly, substituting:
- `ClassRegistry` → `SpellRegistry`
- `class.ClassSpec` → `spell.SpellSpec`
- `types.ClassKey` → `types.SpellKey`
- `"class spec"` → `"spell spec"`
- `RegisterAll()` is a no-op stub (no spells yet)

### `registry/registry.go`
```go
type Registry struct {
    Classes *ClassRegistry
    Spells  *SpellRegistry
}

func New() *Registry {
    reg := &Registry{
        Classes: NewClassRegistry(),
        Spells:  NewSpellRegistry(),
    }
    reg.Classes.RegisterAll()
    reg.Spells.RegisterAll()
    return reg
}
```

### `registry/registry_test.go`
Add tests (use `types.SpellFireBolt` as the test key with an inline-constructed `SpellSpec`):
- `TestSpellRegistry_RegisterAndGet`
- `TestSpellRegistry_Register_EmptyKey`
- `TestSpellRegistry_Register_Duplicate`
- `TestSpellRegistry_MustRegister_Panics`
- `TestSpellRegistry_Get_Missing`
- `TestSpellRegistry_RegisterAll` (verifies no panic; registry is valid but empty)
- `TestRegistry_New` extended to assert `reg.Spells != nil`

## Reuse

- `internal/domain/registry/class_registry.go` — direct structural template
- `internal/domain/registry/registry_test.go` — test pattern to mirror
- `internal/domain/specs/spell/spec.go` — already has all required fields

## Verification

```
make build-internal   # no compile errors
make test             # all existing + new registry tests pass
make lint             # clean
```
