# Node Version Manager (NVM) Cheatsheet

## Install & Setup

### Linux / macOS — NVM
Official repo: https://github.com/nvm-sh/nvm

Install:
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
```

Reload shell:
```bash
source ~/.bashrc
# or
source ~/.zshrc
```

Verify:
```bash
nvm --version
```

---

### Windows — NVM for Windows
Official site: https://github.com/coreybutler/nvm-windows

Verify:
```powershell
nvm version
```

---

# Common Commands

## Check Current Node Version
```bash
node -v
```

## List Installed Node Versions
```bash
nvm ls
```

Windows:
```powershell
nvm list
```

---

# Install Node Versions

## Install Latest LTS
```bash
nvm install --lts
```

Windows:
```powershell
nvm install lts
```

## Install Specific Version
```bash
nvm install 18
nvm install 20.11.1
```

Windows:
```powershell
nvm install 20.11.1
```

---

# Switch Node Versions

## Use Installed Version
```bash
nvm use 18
```

Windows:
```powershell
nvm use 18.20.2
```

## Set Default Version
Linux/macOS:
```bash
nvm alias default 20
```

Windows:
```powershell
nvm use 20.11.1
# persists globally
```

---

# Check Available Remote Versions

## All Versions
```bash
nvm ls-remote
```

## Only LTS Versions
```bash
nvm ls-remote --lts
```

---

# Remove Node Versions

```bash
nvm uninstall 18
```

Windows:
```powershell
nvm uninstall 18.20.2
```

---

# Useful Development Commands

## Check npm Version
```bash
npm -v
```

## Update npm
```bash
npm install -g npm
```

## Run Different Node Version Temporarily
```bash
nvm exec 18 node app.js
```

---

# `.nvmrc` Support

Create file:
```bash
echo "20" > .nvmrc
```

Auto use:
```bash
nvm use
```

---

# Quick React / Next.js Workflow

## Project Requires Node 18
```bash
nvm install 18
nvm use 18
npm install
npm start
```

---

# Troubleshooting

## Node Version Not Changing
Restart terminal or run:
```bash
hash -r
```

---

## Windows Permission Issues
Run terminal as Administrator.

---

## Verify Actual Binary
Linux/macOS:
```bash
which node
```

Windows:
```powershell
where node
```

---

# Recommended Versions (2026)

- Node 20 → Stable/LTS for most apps
- Node 22 → Newer projects/testing
- Node 18 → Older enterprise projects

Official Node.js website: https://nodejs.org
