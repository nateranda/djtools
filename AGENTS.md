# AGENTS.md

`djtools` is a Go library to manipulate, convert, and manage DJ software libraries (Engine DJ, Rekordbox XML, Serato, etc.).

## Core Commands

```bash
# Run all tests
go test ./...

# Run tests with race detection and verbose output
go test -v -race ./...

# Run tests for a specific package
go test -v ./engine

# Compare the beat-grid encoder with Engine DJ's native writer (fixtures are not distributed with djtools)
DJTOOLS_ENGINE_FIXTURES=/path/to/engine-dj-app/tests/fixtures go test -v -run NativeWriter ./engine

# Format code
go fmt ./...

# Run go vet
go vet ./...
```

## Architecture & Package Topology

- `engine/`: Granular in-place `*engine.DB` operations (Track, Playlist, PlaylistEntity linked-lists, AlbumArt, PerformanceData) and SQLite (`m.db`, `hm.db`) import/export logic.
- `rbxml/`: Rekordbox XML document (`Document`, `Track`, `Node`) inspection, mutation, import, and export logic.
- `serato/`: Serato library crate extraction, binary `.crate` encoding/decoding, and ID3 GEOB marker parsing.
- `lib/`: Canonical core data models (`Library`, `Song`, `Playlist`, `HotCue`, `Loop`, `Marker`, `Smartlist`, `AlbumArt`) and search/manipulation helpers.
- `engine-to-rekordbox/`: Standalone TUI/CLI sync tool (`engine-to-rekordbox/AGENTS.md`).

## Key Rules & Conventions

- **SQLite Driver:** Use `modernc.org/sqlite` (pure Go, CGO-free) so GCC/CGO is not required.
- **Red/Green Development:** All new features or fixes must be accompanied by unit tests.
- **Go Idioms:** Follow standard Go rules (`fmt.Errorf` with `%w`, table-driven tests, concise parameter names, no `panic`s on runtime errors).
- **Error Handling:** Always wrap database errors with context describing what operation was being attempted.
- **Zero Values:** Ensure struct zero values are valid and safe.
- **No Binaries in Git:** Never commit built binaries or compiled test databases. Use test SQL fixtures or temporary SQLite files via `t.TempDir()`.

## Boundaries

- Run affected Go tests and vet checks. Use `go test ./...` and `go vet ./...` when the full scope applies.
- For executable behavior changes, add or update meaningful behavioral tests and apply the coverage scope and metrics in the `programming` skill.
- **Always:** Automatically record all new user instructions in the most appropriate `AGENTS.md` file without requiring the user to ask.
- **Ask First:** Before modifying existing `lib.Library` public API fields if it breaks backwards compatibility with callers.
- **Never:** Hardcode absolute file paths in tests or code; use `t.TempDir()` or relative fixture paths.
