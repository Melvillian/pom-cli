# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

pom-cli is a Rust-based Pomodoro timer CLI that locks your screen and displays a desktop notification after a specified time period. The process automatically daemonizes, running in the background without requiring manual backgrounding.

## Key Architecture

**Single-file application** (`src/main.rs`): The entire application logic resides in one file with three main functions:
- `main()`: Parses CLI arguments (message body and minutes), configures daemonization with PID file tracking, sleeps for the specified duration, then locks the screen and displays a notification
- `lock_screen()`: Wraps the `lock` crate to handle cross-platform screen locking
- `notify()`: Wraps `notify-rust` to display macOS system notifications

**Daemonization strategy**: Uses the `daemonize` crate with a PID file in `/tmp/pom-cli-{message}.pid`. The parent process exits immediately after forking, while the child daemon continues with the sleep/lock/notify sequence. A 500ms delay between screen locking and notification prevents the notification from disappearing on M1 Macs (see src/main.rs:49-55).

**Critical dependencies**:
- `lock` crate: Handles platform-specific screen locking (macOS via screensaver commands)
- `notify-rust`: Creates macOS system notifications
- `daemonize`: Unix daemon creation with builder pattern
- `clap` (derive feature): Declarative CLI argument parsing

## Development Commands

**Run the application**:
```bash
cargo run <message> <minutes>
# Example: cargo run "go to standup meeting" 30
```

**Build**:
```bash
cargo build          # Debug build
cargo build --release # Release build
```

**Format code**:
```bash
cargo fmt
```

**Run tests** (if any exist):
```bash
cargo test
```

## Platform Considerations

This tool is primarily designed for **macOS**. The `lock` crate will panic on Linux systems without `xdg-screensaver`, `gnome-screensaver`, or `dm-tool` (see src/main.rs:72-75). Notifications also rely on macOS notification system integration.
