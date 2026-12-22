# AI Agents

```bash
clean-mount mount /path/to/project /tmp/clean --hide-git --hide-gitignore
# Point your AI agent at /tmp/clean
```

The agent sees your source code, but not gitignored files such as `.env`, API keys or credentials — as long as they are listed in `.gitignore`. This is a filtered view, not a sandbox: if a secret file is not gitignored it stays visible, and an agent that can still read the original directory can bypass the mount.
