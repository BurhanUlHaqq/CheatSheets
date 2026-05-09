# Complete Multi-GitHub Account Setup Guide (Windows)

## Overview

This guide helps you manage:

- Multiple GitHub accounts
- Separate SSH keys for each account
- Automatic Git identity switching
- Smooth repository management per folder/project

This setup is ideal for:

- Personal projects
- Client projects
- Company projects

---

# Recommended Folder Structure

```text
D:\projects\
 ├── personal\
 ├── client\
 └── company\
```

Each folder should contain repositories related to one GitHub account.

---

# Step 1 — Install Git

Download and install Git:

https://git-scm.com/download/win

After installation, open:

- Git Bash
- OR Windows Terminal

Verify installation:

```bash
git --version
```

---

# Step 2 — Create SSH Keys

You will create one SSH key per GitHub account.

---

## Personal GitHub Account

```bash
ssh-keygen -t ed25519 -C "personal@example.com"
```

Save as:

```text
~/.ssh/id_ed25519_personal
```

---

## Client GitHub Account

```bash
ssh-keygen -t ed25519 -C "client@example.com"
```

Save as:

```text
~/.ssh/id_ed25519_client
```

---

## Company GitHub Account

```bash
ssh-keygen -t ed25519 -C "company@example.com"
```

Save as:

```text
~/.ssh/id_ed25519_company
```

---

# Step 3 — Start SSH Agent

Open Git Bash:

```bash
eval "$(ssh-agent -s)"
```

---

# Step 4 — Add SSH Keys

```bash
ssh-add ~/.ssh/id_ed25519_personal
ssh-add ~/.ssh/id_ed25519_client
ssh-add ~/.ssh/id_ed25519_company
```

Verify:

```bash
ssh-add -l
```

---

# Step 5 — Add Public Keys to GitHub

Copy public key:

## Personal

```bash
cat ~/.ssh/id_ed25519_personal.pub
```

## Client

```bash
cat ~/.ssh/id_ed25519_client.pub
```

## Company

```bash
cat ~/.ssh/id_ed25519_company.pub
```

---

## Add Key to GitHub

For each GitHub account:

1. Login to GitHub
2. Open Settings
3. SSH and GPG Keys
4. Click "New SSH Key"
5. Paste public key
6. Save

---

# Step 6 — Configure SSH Aliases

Open SSH config file:

```text
C:\Users\YOUR_USERNAME\.ssh\config
```

If file does not exist, create it.

Add:

```ini
# PERSONAL ACCOUNT
Host github-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_personal

# CLIENT ACCOUNT
Host github-client
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_client

# COMPANY ACCOUNT
Host github-company
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_company
```

Save file.

---

# Step 7 — Test SSH Authentication

## Personal

```bash
ssh -T git@github-personal
```

## Client

```bash
ssh -T git@github-client
```

## Company

```bash
ssh -T git@github-company
```

Expected output:

```text
Hi username! You've successfully authenticated...
```

---

# Step 8 — Configure Git Identity Per Folder

This automatically switches Git username/email depending on project location.

---

## Edit Global Git Config

```bash
git config --global --edit
```

Add:

```ini
[includeIf "gitdir:D:/projects/personal/"]
    path = ~/.gitconfig-personal

[includeIf "gitdir:D:/projects/client/"]
    path = ~/.gitconfig-client

[includeIf "gitdir:D:/projects/company/"]
    path = ~/.gitconfig-company
```

---

# Step 9 — Create Git Identity Files

---

## ~/.gitconfig-personal

```ini
[user]
    name = Personal Name
    email = personal@example.com
```

---

## ~/.gitconfig-client

```ini
[user]
    name = Client Name
    email = client@example.com
```

---

## ~/.gitconfig-company

```ini
[user]
    name = Company Name
    email = company@example.com
```

---

# Step 10 — Clone Repositories Correctly

IMPORTANT:
Always use SSH aliases.

---

## Personal Repository

```bash
git clone git@github-personal:username/repository.git
```

---

## Client Repository

```bash
git clone git@github-client:client/repository.git
```

---

## Company Repository

```bash
git clone git@github-company:company/repository.git
```

---

# Step 11 — Configure Existing Repositories

If repository already exists locally:

---

## Personal

```bash
git remote set-url origin git@github-personal:username/repository.git
```

---

## Client

```bash
git remote set-url origin git@github-client:client/repository.git
```

---

## Company

```bash
git remote set-url origin git@github-company:company/repository.git
```

---

# Step 12 — Initialize and Push New Project

Inside project folder:

```bash
git init
```

Add files:

```bash
git add .
```

Commit:

```bash
git commit -m "Initial commit"
```

Set branch:

```bash
git branch -M main
```

Add remote:

## Personal Example

```bash
git remote add origin git@github-personal:username/repository.git
```

Push:

```bash
git push -u origin main
```

---

# Daily Workflow

## Pull latest changes

```bash
git pull
```

---

## Check status

```bash
git status
```

---

## Add changes

```bash
git add .
```

---

## Commit changes

```bash
git commit -m "your message"
```

---

## Push changes

```bash
git push
```

---

# Useful Verification Commands

## Check current Git identity

```bash
git config user.name
git config user.email
```

---

## Check current remote

```bash
git remote -v
```

---

## Check active branch

```bash
git branch
```

---

## Check SSH authentication

```bash
ssh -T git@github-personal
```

---

## Show all Git configs

```bash
git config --list --show-origin
```

---

# Common Problems and Fixes

---

## Permission denied (publickey)

Cause:
- Wrong SSH key
- SSH key not added to GitHub
- Wrong alias used

Fix:

```bash
ssh -T git@github-personal
```

Verify SSH config and remote URL.

---

## Repository not found

Cause:
- Wrong repository URL
- No access to private repository

Fix:

Verify:

```bash
git remote -v
```

---

## Wrong GitHub account used

Fix remote:

```bash
git remote set-url origin git@github-personal:username/repository.git
```

---

# Recommended Best Practices

- Use SSH instead of HTTPS
- Use separate SSH keys per account
- Organize projects by folder
- Use automatic Git identity switching
- Always verify remote before pushing
- Commit frequently with clear messages

---

# Final Professional Workflow

Result after setup:

- Each folder automatically uses correct Git identity
- Each repository uses correct GitHub account
- No login/logout needed
- No token/password issues
- Clean professional multi-account workflow

---

# Quick Reference Commands

## Test account

```bash
ssh -T git@github-personal
```

---

## Check remote

```bash
git remote -v
```

---

## Push code

```bash
git push
```

---

## Pull code

```bash
git pull
```

---

## Change remote

```bash
git remote set-url origin git@github-personal:username/repository.git
```

---

## Clone repository

```bash
git clone git@github-personal:username/repository.git
```

