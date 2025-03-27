# Install and configure

```bash
sudo apt install -y git
```

```bash
git -v
```

```bash
git help config
```

```bash
# Check current configuration
git config --list --system
```

```bash
git config --global
git config --system
git config --local
```

```bash
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com

# Default editor
git config --global core.editor vim

# Template message commit
git config --global commit.template ~/.gitmessage.txt

# Global file exclusion
git config --global core.excludesfile ~/.gitignore_global
```

Configuration file

```bash
/etc/gitconfig
~/.gitconfig
```

Check configurtion from

```bash
git config --list --show-origin
git config --list --show-scope
```

---

# 