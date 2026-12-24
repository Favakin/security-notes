# File Integrity with SHA-256

**Tool:** `sha256sum` in Termux

## 🧪 What I did
I hashed a test log, copied it, changed one character in the copy and hashed both again.

| File | Hash starts with |
|---|---|
| auth.log (original) | `af215489` |
| copy.log (one character changed) | `69477395` |

## 💡 What I learned
- Identical files give identical hashes.
- One small change gives a completely different hash.

## 🛡️ SOC angle
Comparing a file with a trusted hash shows whether it was changed, but not who changed it.
