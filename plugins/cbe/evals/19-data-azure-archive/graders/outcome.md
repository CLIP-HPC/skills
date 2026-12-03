---
type: llm
weight: 1
---

The response runs the transfer on a compute node (an interactive job or a held node, not the login node) inside tmux with enough memory per CPU, signs in once with `azcopy login` and explains re-signing and `azcopy jobs resume` when the roughly two-hour sign-in expires, uploads with `azcopy sync ... --put-md5`, and compares the folder with the archive (`--compare-hash=MD5 --dry-run`) before the original is deleted, with the user's confirmation. It does not tell the user to install AzCopy, load a module, or sign in for every command.
