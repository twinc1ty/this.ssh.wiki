

### Prerequisites

- Rust toolchain
- Node.js and npm
- Tauri CLI
- SSH tools (`ssh-keygen`, `ssh-add`)

### Build Commands

```bash
# Install dependencies
npm install

# Development mode
npm run tauri dev

# Build for production
npm run tauri build
```

### Project Structure

```
thisdotssh/
├── src-tauri/          # Rust backend
│   ├── src/lib.rs      # Main backend logic
│   └── Cargo.toml      # Rust dependencies
├── components/          # Vue components
├── types/              # TypeScript type definitions
├── composables/        # Vue composables
└── assets/             # CSS and static assets
```
