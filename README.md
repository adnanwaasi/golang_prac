# golang_prac

Practice programs written while learning Go. Each folder is a small, self-contained `package main` program that demonstrates one language feature: variables, arrays and slices, maps, loops, functions, pointers, runes and strings, structs and interfaces, goroutines with `sync`, and channels.

## Topics

| Folder | Covers |
|--------|--------|
| `variable/` | Typed variables, integer arithmetic, raw string literals, `len` vs `utf8.RuneCountInString`, short declarations |
| `array/` | Fixed-size arrays, slicing, slices, `append`, `len` / `cap` growth |
| `map/` | `make`, map literals, lookup, `delete`, iterating with `range` |
| `forloop/` | `range` over maps and slices, classic `for` loop |
| `functions/` | Functions with multiple return values (integer division and remainder) |
| `pointers/` | Passing an array by pointer, modifying it in place, printing addresses with `%p` |
| `runes/` | Byte indexing vs rune iteration over a UTF-8 string, `strings.Builder` |
| `struct/` | Structs, embedded structs, methods, and an interface (`engine`) implemented by two types |
| `goroutines/` | Goroutines with `sync.WaitGroup` and `sync.RWMutex` protecting a shared slice |
| `channels/` | Unbuffered channel fed by a goroutine, `defer close`, `range` over a channel |
| `try/` | Scratch module (`go.mod`, module `help`) |

## Requirements

- Go (the `try/go.mod` declares `go 1.26.2`)

## Running

The topic folders have no `go.mod`, so run each file directly:

```bash
go run variable/variables.go
go run array/array.go
go run map/map.go
go run forloop/for.go
go run pointers/pointers.go
go run runes/runes.go
go run struct/struct.go
go run goroutines/goroutines.go
go run channels/channels.go
```

## Known issues

- `functions/functions.go` does not compile: the import block is malformed (`errors` is missing its opening quote and is unused). Fix it to `import "fmt"` to run it.
- `try/check.go` contains only an import and no `package` clause, so it does not compile.
- The file named `\` in the repo root is an earlier version of the goroutines example (using `sync.Mutex` and a 2-second sleep per goroutine); it looks like it was committed by accident.
