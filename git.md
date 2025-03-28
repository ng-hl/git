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

# How it works ?

![alt text](image.png)

```bash
# Intiale git repo from scratch
git init
```

```bash
git clone <url_repo>
```

```bash
# Fetch + merge from origin/master to master (local)
git pull
```

```bash
# Pull all remotes modifications (branches)
git fetch
```

![alt text](image-1.png)

![alt text](image-2.png)

```bash
# Specify untrack files
vim .gitignore
.env
secrets/*
```

---

## Logs

```bash
git log
git log --pretty=oneline
git log --graph
```

---

## Tags

```bash
git tag v1 -m "<commit_message>"
git show v1
```

![alt text](image-3.png)

---

## Aliases

```bash
alias git st='git status'
alias git ck='git checkout'
alias git br='git branch'
```

---

## Branches

```bash
git branch <branch_name>
git checkout <branch_name>

# Both
git checkout -b <branch_name>
```

```bash
# Merge to master form branch2
git checkout master
git merge branch2
```

```bash
# Remove branch
git branch -d <branch_name>
```