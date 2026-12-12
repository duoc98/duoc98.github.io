# How to Add Multiple GitHub Accounts Using SSH & `ssh-agent`

GitHub does not allow reusing the same SSH key across multiple accounts. To use two or more GitHub accounts (for example, **personal** and **work**) on the same machine via SSH, you need:

1. A separate SSH key pair for each account.
2. Both private keys registered with `ssh-agent`.
3. Host aliases in `~/.ssh/config` so SSH picks the exact key for each account.

---

## How It Works

```mermaid
flowchart LR
    subgraph Local["Local Device"]
        direction TB
        GEN["ssh-keygen"]

        subgraph KP1["Personal Key Pair"]
            PRIV1["Private: id_ed25519_personal"]
            PUB1["Public: id_ed25519_personal.pub"]
        end

        subgraph KP2["Work Key Pair"]
            PRIV2["Private: id_ed25519_work"]
            PUB2["Public: id_ed25519_work.pub"]
        end

        AGENT["ssh-agent (caches private keys)"]
        CFG["~/.ssh/config (Host aliases + IdentitiesOnly yes)"]

        GEN --> KP1
        GEN --> KP2
        PRIV1 --> AGENT
        PRIV2 --> AGENT
        AGENT --> CFG
    end

    subgraph GitHub["GitHub"]
        direction TB
        GH1["Personal GitHub Account"]
        GH2["Work GitHub Account"]
    end

    PUB1 -. "Upload .pub key (one-time)" .-> GH1
    PUB2 -. "Upload .pub key (one-time)" .-> GH2
    CFG -- "git@github.com-personal" --> GH1
    CFG -- "git@github.com-work" --> GH2
```

- **Dashed arrows (one-time setup):** Upload each account's `.pub` public key to its corresponding GitHub account. Private keys never leave your local device.
- **Solid arrows (Git operations):** `ssh-agent` holds the private keys in memory, and `~/.ssh/config` routes each Host alias to the exact matching key and GitHub account.

---

## Step 1: Generate Separate SSH Keys

Generate an `ed25519` key pair for each GitHub account using distinct filenames:

```bash
# Personal account
ssh-keygen -t ed25519 -C "personal@example.com" -f ~/.ssh/id_ed25519_personal

# Work account
ssh-keygen -t ed25519 -C "work@company.com" -f ~/.ssh/id_ed25519_work
```

When prompted for a passphrase, you can set one for extra security (recommended)—`ssh-agent` will cache it so you don't have to retype it on every Git command.

> **Tip (Windows PowerShell):** If `~/.ssh` does not exist yet, create it first with `New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.ssh"`.

---

## Step 2: Start `ssh-agent` and Add Your Keys

Choose the section for your operating system/shell.

### Windows (PowerShell — Built-in OpenSSH)

1. Enable and start the Windows `ssh-agent` service (run PowerShell **as Administrator** once):
   ```powershell
   Get-Service ssh-agent | Set-Service -StartupType Automatic
   Start-Service ssh-agent
   ```
2. Add both private keys to `ssh-agent` (regular PowerShell):
   ```powershell
   ssh-add "$env:USERPROFILE\.ssh\id_ed25519_personal"
   ssh-add "$env:USERPROFILE\.ssh\id_ed25519_work"
   ```
3. Tell Git to use Windows' built-in OpenSSH client so it shares the Windows `ssh-agent` service:
   ```powershell
   git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
   ```

### Windows (Git Bash) or Linux

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_personal
ssh-add ~/.ssh/id_ed25519_work
```

### macOS

```bash
eval "$(ssh-agent -s)"
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_personal
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_work
```

### Verify Keys Are Loaded

```bash
ssh-add -l
```

You should see both keys listed with their fingerprints and email comments.

---

## Step 3: Add Each Public Key to Its GitHub Account

Copy the **public** key (`.pub` file—never share the private key) to your clipboard:

- **Windows (PowerShell):**
  ```powershell
  Get-Content "$env:USERPROFILE\.ssh\id_ed25519_personal.pub" | Set-Clipboard
  ```
- **Windows (Git Bash):**
  ```bash
  clip < ~/.ssh/id_ed25519_personal.pub
  ```
- **macOS:**
  ```bash
  pbcopy < ~/.ssh/id_ed25519_personal.pub
  ```
- **Linux:**
  ```bash
  cat ~/.ssh/id_ed25519_personal.pub
  ```

Then in GitHub:
1. Sign in to your **personal** GitHub account.
2. Go to **Settings -> SSH and GPG keys -> New SSH key**.
3. Give it a descriptive title (e.g., `Personal Laptop`), keep **Key type** as `Authentication Key`, paste the `.pub` key, and click **Add SSH key**.
4. Repeat the same steps for `id_ed25519_work.pub` while signed in to your **work** GitHub account.

---

## Step 4: Configure `~/.ssh/config` with Host Aliases

Create or edit `~/.ssh/config` (on Windows: `C:\Users\<YourUser>\.ssh\config`) and define a separate `Host` alias for each account:

```sshconfig
# Personal GitHub account
Host github.com-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal
    IdentitiesOnly yes

# Work GitHub account
Host github.com-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes
```

> **Why `IdentitiesOnly yes` matters:** Without it, `ssh-agent` offers every loaded key in order, and GitHub will authenticate you as whichever valid account key matches first—even if you specified a different `IdentityFile`.

> **Tip (Default account):** If you want standard `git@github.com:...` URLs to work without an alias for your primary account, name the first block `Host github.com` and only use an alias like `Host github.com-work` for the secondary account.

> **macOS / Linux permissions:** Ensure strict permissions on the config file if SSH complains:
> ```bash
> chmod 600 ~/.ssh/config
> ```
> On macOS, you can also add `AddKeysToAgent yes` and `UseKeychain yes` under each host block so keys persist across reboots.

---

## Step 5: Test Both SSH Connections

Verify that each alias authenticates as the expected GitHub username:

```bash
ssh -T git@github.com-personal
ssh -T git@github.com-work
```

Expected output for each:

```text
Hi <expected-username>! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## Step 6: Use the Host Aliases in Your Repositories

Replace `github.com` in the SSH remote URL with the matching `Host` alias from `~/.ssh/config`.

### Cloning a New Repository

```bash
# Personal repo
git clone git@github.com-personal:<personal-username>/<repo>.git

# Work repo
git clone git@github.com-work:<work-org>/<repo>.git
```

### Updating an Existing Local Repository

```bash
git remote set-url origin git@github.com-work:<work-org>/<repo>.git
git remote -v
```

---

## Step 7: Set Your Commit Author (`user.name` & `user.email`)

SSH keys control **authentication** (push/pull access), while Git's `user.name` and `user.email` control **commit authorship**.

### Per Repository

Inside a repository folder:

```bash
git config user.name "Your Name"
git config user.email "work@company.com"
```

### Automatically by Folder (Optional)

In your global `~/.gitconfig`, automatically load a separate config for work folders:

```ini
[user]
    name = Personal Name
    email = personal@example.com

[includeIf "gitdir:D:/Work/"]
    path = ~/.gitconfig-work
```

Create `~/.gitconfig-work`:

```ini
[user]
    name = Work Name
    email = work@company.com
```

---

## Managing Keys in `ssh-agent`

| Action | Command |
| --- | --- |
| List loaded SSH keys | `ssh-add -l` |
| Add a specific key | `ssh-add ~/.ssh/id_ed25519_work` |
| Remove a specific key | `ssh-add -d ~/.ssh/id_ed25519_work` |
| Remove all keys from agent | `ssh-add -D` |

---

## Troubleshooting

### GitHub authenticates with the wrong account
- Confirm `IdentitiesOnly yes` is set in `~/.ssh/config` for every host block.
- Check `git remote -v` and ensure the remote uses your host alias (e.g., `git@github.com-work:...`) instead of plain `git@github.com:...`.

### `Permission denied (publickey)`
Run a verbose SSH test to see which key is actually being offered:

```bash
ssh -vT git@github.com-work
```

Check that:
- The `.pub` file was added to the matching GitHub account.
- The `IdentityFile` path in `~/.ssh/config` points to the private key (without `.pub`).

### Windows: `unable to start ssh-agent service`
The service is disabled by default on Windows. Open PowerShell **as Administrator** and run:

```powershell
Set-Service -Name ssh-agent -StartupType Automatic
Start-Service ssh-agent
```

### Windows: Git prompts for passphrase or ignores keys in Windows `ssh-agent`
Git for Windows ships with its own SSH binary, which doesn't connect to the Windows `ssh-agent` service by default. Point Git to the Windows OpenSSH executable:

```powershell
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

---

## Quick Reference

```bash
# 1. Generate keys
ssh-keygen -t ed25519 -C "personal@example.com" -f ~/.ssh/id_ed25519_personal
ssh-keygen -t ed25519 -C "work@company.com" -f ~/.ssh/id_ed25519_work

# 2. Add keys to ssh-agent & verify
ssh-add ~/.ssh/id_ed25519_personal
ssh-add ~/.ssh/id_ed25519_work
ssh-add -l

# 3. Test connections after editing ~/.ssh/config
ssh -T git@github.com-personal
ssh -T git@github.com-work

# 4. Clone or switch remote to an alias
git clone git@github.com-work:<org>/<repo>.git
git remote set-url origin git@github.com-work:<org>/<repo>.git
```
