
### State Management

```typescript
interface State {
  status: "success" | "failed" | "loading" | "idle";
  message?: string;
  data?: object;
}
```

## Data Structures

### SSHKeyInfo (Backend)

```rust
struct SSHKeyInfo {
    filename: String,    // Key filename (e.g., "id_ed25519_example")
    key_info: String,    // ssh-keygen -lv output
}
```

### Key (Frontend)

```typescript
interface Key {
  keyPid: string; // Key fingerprint/size
  publicKey: string; // Public key hash
  email: string; // Associated email
  isActive: boolean; // Whether key is loaded in agent
  keyType: string; // Key algorithm (ED25519, RSA, etc.)
  filename: string; // Filename for removal operations
}
```