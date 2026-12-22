# Use Cases

### 📦 Copy a Node.js project without `node_modules`

```bash
clean-mount cp /path/to/node-project /tmp/node-source-only
```

Since `node_modules` is typically in `.gitignore`, it simply won't exist in the mounted view.

### 🐍 Archive a Python project without `venv` / `__pycache__`

```bash
clean-mount tar /path/to/python-project /tmp/project-source.tar.gz
```

Virtual environments, cache directories, and other gitignored files disappear automatically.

### 🚀 Rsync only source files to a server

```bash
clean-mount exec /path/to/project -- rsync -avz . user@server:/deploy-path
```

Build artifacts, dependencies, and configs (if gitignored) are excluded from the transfer.

### 🤖 Feed a clean project tree to an AI coding agent

```bash
clean-mount mount /path/to/project /tmp/clean --hide-git --hide-gitignore
# Point your AI agent at /tmp/clean
```

The agent sees your source code, but not gitignored files such as `.env`, API keys or credentials — as long as they are listed in `.gitignore`. This is a filtered view, not a sandbox: if a secret file is not gitignored it stays visible, and an agent that can still read the original directory can bypass the mount.
