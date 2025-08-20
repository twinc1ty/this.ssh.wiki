

### Key Storage

- Keys stored in standard `~/.ssh/` location
- Follows system SSH conventions
- No additional encryption beyond system defaults

### Key Operations

- **Creation**: Uses system `ssh-keygen` command
- **Removal**: Direct file deletion (irreversible)
- **Display**: Shows public key information only

### Agent Integration

- Monitors SSH agent status
- No direct agent manipulation
- Read-only access to loaded keys
