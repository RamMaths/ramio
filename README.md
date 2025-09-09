# ramio

A fast, low-level I/O library for Rust focusing on non-blocking APIs and event notification, built for learning purposes. This project mimics [mio](https://github.com/tokio-rs/mio) at a smaller scale, aiming to provide performance I/O applications with minimal overhead over OS abstractions.

## Current Status

- ✅ Linux support via epoll abstraction
- ✅ TcpStream support
- ❌ Source abstraction (planned)
- ❌ macOS support via kqueue (planned)
- ❌ Windows support via IOCP (planned)

## Features

- Non-blocking I/O operations
- Event-driven architecture
- Low-level system abstractions
- Cross-platform support (planned)

## Platform Support

| Platform | Status | Implementation |
|----------|--------|----------------|
| Linux    | ✅ Supported | epoll |
| macOS    | 🚧 Planned | kqueue |
| Windows  | 🚧 Planned | IOCP |

## Usage

This is a library crate. To run the basic example:

```bash
cargo run --example basic
```

The example demonstrates creating multiple non-blocking TCP connections and handling events asynchronously.

**Note**: The basic example expects a server running on `localhost:8000` that supports delayed response endpoints.

## Project Structure

```
src/
├── lib.rs      # Library entry point
├── poll.rs     # Event polling abstraction
└── ffi.rs      # Foreign function interface for system calls

examples/
└── basic.rs    # Basic usage example
```

## Goals

- Provide a learning-focused implementation of async I/O concepts
- Maintain minimal overhead over OS abstractions  
- Support multiple platforms through unified API
- Demonstrate event-driven programming patterns

## Learning Journey

This project is built for educational purposes to understand:
- Low-level system programming in Rust
- Event-driven I/O patterns
- Cross-platform abstractions
- Performance-critical code design

## License

This project is for learning purposes.