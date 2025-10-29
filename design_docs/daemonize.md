# Implementation Plan: Daemonize pom-cli

## Goal
Modify pom-cli to automatically run as a background daemon, eliminating the need for users to manually append `&` to commands.

## Background
Based on daemonize crate v0.5.0 documentation. The daemonize library enables Rust programs to run as system daemons on Unix-like systems using a builder pattern for configuration.

## Implementation Steps

### 1. Import Daemonize (`src/main.rs:2`)
- Add `use daemonize::Daemonize;` after the existing imports

### 2. Configure and Start Daemon (`src/main.rs:24-34`)
Create a `Daemonize` configuration immediately after parsing arguments.

**Configuration considerations:**
- **PID file**: Add a PID file (e.g., `/tmp/pom-cli-{timestamp}.pid`) so users can track/kill the daemon if needed
- **Working directory**: Maintain current working directory to preserve relative path context
- **stdout/stderr**: Keep these connected (don't redirect to `/dev/null`) since the `lock` and `notify_rust` crates may need them
- **User/group**: No changes needed (run as current user)

Call `.start()` on the daemon and handle potential errors. The parent process will exit, and the child (daemon) will continue with the sleep/lock/notify logic.

### 3. Error Handling
Match on the `Result` from `daemonize.start()`:
- Handle common errors:
  - Permission issues with PID file creation
  - Fork failures
- Provide clear error messages to users

### 4. Code Structure
```rust
main() {
    // Parse args (existing)

    // NEW: Configure daemonization
    let daemonize = Daemonize::new()
        .pid_file(...)
        .working_directory(...);

    // NEW: Start daemon (parent exits here, child continues)
    match daemonize.start() {
        Ok(_) => {
            // Daemon process continues here

            // Sleep (existing)
            // Lock screen (existing)
            // Notify (existing)
        }
        Err(e) => {
            eprintln!("Error daemonizing: {}", e);
            std::process::exit(1);
        }
    }
}
```

### 5. Testing Considerations
- Test that the daemon process detaches properly (parent exits immediately)
- Verify screen locking still works after daemonization
- Verify notifications appear after the daemon wakes up
- Test PID file creation and cleanup

## Benefits
- Users no longer need to append `&` to run in background
- Process properly detaches from terminal session
- Clean process management with PID tracking

## Potential Issues to Watch For
- Notification system may require access to display/session - need to verify this works from daemon context
- Screen locking may require session access - need to test on macOS

## Daemonize Crate Key Information

### Core Types
- `Daemonize` - Primary configuration builder for daemon setup
- `User` / `Group` - Resolves user/group identifiers
- `Stdio` - Configures standard I/O stream handling
- `Error` - Error type for daemonization failures

### Configuration Pattern
Uses builder pattern with optional methods:
- `.pid_file()` - Set PID file location
- `.working_directory()` - Set working directory
- `.user()` / `.group()` - Change process user/group
- `.stdout()` / `.stderr()` - Redirect I/O streams
- `.umask()` - Set file mode creation mask
- `.privileged_action()` - Execute code before dropping privileges

### Starting Daemonization
Call `.start()` on configured `Daemonize` instance. Returns `Result` for error handling.

### Important Notes
- Only `.new()` and `.start()` methods are required
- All other configuration methods are optional with sensible defaults
- Library handles Unix fork/setsid process internally
