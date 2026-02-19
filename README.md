# Go Beginner Toolkit 🐹

A beginner-friendly toolkit for learning the **Go programming language**, built as a Moringa School AI Capstone project.

## What's Inside

| Program | Description |
|---|---|
| `main.go` | Full demo — types, FizzBuzz, primes, and more |
| `cmd/hello/` | Classic Hello, World! with comments |
| `cmd/calculator/` | Interactive CLI calculator |
| `cmd/weather/` | Live weather via Open-Meteo API |
| `internal/utils/` | Shared helper functions |

## Prerequisites

- Go 1.21 or later — download at [go.dev/dl](https://go.dev/dl/)
- Internet connection (for the weather demo only)

Verify your installation:
```bash
go version
```

## Running the Examples

```bash
# Clone / open the project
cd go-beginner-toolkit

# 1. Full toolkit demo
go run main.go

# 2. Hello World
go run cmd/hello/main.go

# 3. Interactive Calculator
go run cmd/calculator/main.go

# 4. Weather API (requires internet)
go run cmd/weather/main.go
```

## Build All Binaries

```bash
go build ./...
```

Binaries will appear in each `cmd/` subdirectory.

## Project Structure

```
go-beginner-toolkit/
├── go.mod                    # Module definition
├── main.go                   # Main demo launcher
├── cmd/
│   ├── hello/main.go         # Hello World standalone
│   ├── calculator/main.go    # Interactive calculator
│   └── weather/main.go       # HTTP API demo
├── internal/
│   └── utils/utils.go        # Shared helper functions
├── README.md
└── TOOLKIT.md                # Full capstone document
```

## See Also

- [TOOLKIT.md](./TOOLKIT.md) — Full capstone documentation
- [Official Go Tour](https://go.dev/tour/)
- [Go Standard Library](https://pkg.go.dev/std)
