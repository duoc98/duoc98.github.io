# How to Add a New GitHub Account to Git Credential Manager (GCM)

Git Credential Manager (GCM) securely stores your Git credentials in your operating system's credential store (Windows Credential Manager, macOS Keychain, or Linux Secret Service) so you don't have to enter tokens manually.

This guide shows how to add a new (or additional) GitHub account to GCM and make sure Git uses the right account for each repository.

---

## Prerequisites

Verify that Git and Git Credential Manager are installed and configured:

```bash
git --version
git credential-manager --version
git config --global credential.helper
```

> **Note (Windows):** If `git-credential-manager` is not recognized in PowerShell or Command Prompt, use `git credential-manager` (with a space) instead.

If `credential.helper` is not set to `manager`, enable it:

```bash
git config --global credential.helper manager
```

---

## Step 1: Add the New GitHub Account to GCM

Run the built-in GCM GitHub login command:

```bash
git credential-manager github login
```

This opens a browser window to sign in via GitHub OAuth and securely saves the credential in GCM.

> **Tip:** If your default browser is already signed in to another GitHub account, GitHub may automatically authenticate the existing account. To avoid this:
> - Sign out of GitHub in your browser first, **or**
> - Use `--device` and open the verification link in an incognito/private window or a different browser profile.

### Useful Login Options

| Goal | Command |
| --- | --- |
| Sign in via web browser | `git credential-manager github login --web` |
| Sign in with a specific username | `git credential-manager github login --username <username>` |
| Sign in using device code (great for incognito/separate browser profile) | `git credential-manager github login --device` |
| Sign in with a Personal Access Token (PAT) | `git credential-manager github login --pat <your-token>` |
| Sign in to GitHub Enterprise Server | `git credential-manager github login --url https://github.example.com` |
| Force re-authentication for an existing account | `git credential-manager github login --username <username> --force` |

### Verify Saved Accounts

List all GitHub accounts currently stored in GCM:

```bash
git credential-manager github list
```

---

## Step 2: Configure Local Git Account (Stop Repeated GCM UI Prompts)

When **more than one** GitHub account is stored in GCM, running `git pull`, `git fetch`, or `git push` causes the GCM **account picker UI** to pop up repeatedly because Git does not know which account to pick for `https://github.com`.

To make Git automatically use the right account without prompting you every time, configure the account locally.

### Option A: Configure Per Repository with `git config --local` (Recommended)

Run these commands inside your local repository folder to bind **this repository only** to a specific GitHub account (stored in `.git/config`):

```bash
cd /path/to/your/repo

# 1. Tell GCM which GitHub account to use (stops the GCM account picker UI)
git config --local credential.https://github.com.username <your-github-username>

# 2. Set the commit author for this repository
git config --local user.name "Your Name"
git config --local user.email "your-email@example.com"
```

> **Note:** `<your-github-username>` must match one of the account names shown by `git credential-manager github list`.

This writes the following entries directly into the repository's `.git/config`:

```ini
[credential "https://github.com"]
    username = your-github-username
[user]
    name = Your Name
    email = your-email@example.com
```

**Verify the local configuration and test:**

```bash
# Inspect local repo config
git config --local --list

# Check which config file supplies the credential username
git config --show-origin --get-regexp credential

# Test authentication (should succeed without opening the GCM UI)
git ls-remote origin
```

### Option B: Configure Automatically by Folder (`includeIf`)

If you organize repositories into separate folders (for example, `D:/Personal/` and `D:/Work/`), you can set **both** the GCM login username and commit author automatically for every repo inside each folder—no per-repo setup needed.

Add conditional includes to your global `~/.gitconfig`:

```ini
[user]
    name = Personal Name
    email = personal@example.com

[credential "https://github.com"]
    username = personal-github-username

[includeIf "gitdir:D:/Work/"]
    path = ~/.gitconfig-work
```

Then create `~/.gitconfig-work`:

```ini
[user]
    name = Work Name
    email = work@company.com

[credential "https://github.com"]
    username = work-github-username
```

> **Tip (Windows):** Use forward slashes (`/`) and a trailing slash in `gitdir:D:/Work/`. Use `gitdir/i:D:/Work/` for case-insensitive matching on Windows.

### Option C: Include the Username in the Remote URL

You can also embed `<username>@` directly in the repository remote URL so GCM matches the right stored account.

**When cloning a new repository:**

```bash
git clone https://<username>@github.com/<owner>/<repo>.git
```

**For an existing local repository:**

```bash
git remote set-url origin https://<username>@github.com/<owner>/<repo>.git
git remote -v
```

### Option D: Map Accounts by GitHub Owner/Org Path (`useHttpPath`)

If you want Git to automatically choose an account based on the GitHub owner or organization in the remote URL:

```bash
# Enable path-aware credentials for GitHub
git config --global credential.https://github.com.useHttpPath true

# Bind a specific GitHub user/org path to an account
git config --global credential.https://github.com/<owner-or-org>.username <username>
```

---

## Step 3: Understand Auth vs. Commit Author

- **`credential.https://github.com.username`** (used by GCM) controls **authentication**—which GitHub account has permission to clone, fetch, and push, and prevents the GCM UI prompt.
- **`user.name` and `user.email`** control **commit authorship**—the name and email recorded in Git commits and linked to your GitHub contribution graph.

Always configure both (via **Option A** or **Option B** above) so your commits are attributed to the same account you push with.

---

## Managing & Removing Accounts

- **List all saved GitHub accounts:**
  ```bash
  git credential-manager github list
  ```
- **Remove a GitHub account from GCM:**
  ```bash
  git credential-manager github logout <username>
  ```
- **Inspect stored credentials manually:**
  - **Windows:** Open **Credential Manager** -> **Windows Credentials** -> look under **Generic Credentials** for `git:https://github.com`.
  - **macOS:** Open **Keychain Access** -> search for `github.com`.

---

## Troubleshooting

### GCM account picker UI keeps popping up every time
Git is not sending a username to GCM for this repository:
1. Run `git config --show-origin --get-regexp credential` inside the repository and check if `credential.https://github.com.username` is set.
2. If not set, bind the repository locally:
   ```bash
   git config --local credential.https://github.com.username <username>
   ```
3. Verify `<username>` matches an exact account name from `git credential-manager github list`.
4. Note that an embedded username in `git remote -v` (`https://<user>@github.com/...`) overrides `credential.https://github.com.username`.

### Browser keeps logging into the wrong GitHub account
Run `git credential-manager github login --device`, copy the one-time code, and open the URL in an **incognito window** or a browser profile signed in to the new GitHub account.

### `remote: Permission to <owner>/<repo>.git denied to <wrong-user>` (`403`)
Git is authenticating with your other stored account:
1. Check `git remote -v` and `git config --show-origin --get-regexp credential` to confirm the right username is configured.
2. Confirm the account appears in `git credential-manager github list`.
3. Re-authenticate if the token expired:
   ```bash
   git credential-manager github login --username <username> --force
   ```

---

## Quick Reference

```bash
# Add a new GitHub account (browser)
git credential-manager github login

# Add a new GitHub account (device flow - avoids wrong browser session)
git credential-manager github login --device

# List saved GitHub accounts
git credential-manager github list

# Remove a GitHub account
git credential-manager github logout <username>

# Bind current repo locally to a GCM account (stops GCM account picker UI)
git config --local credential.https://github.com.username <username>
git config --local user.name "Your Name"
git config --local user.email "your-email@example.com"

# Alternative: bind an existing repo via its remote URL
git remote set-url origin https://<username>@github.com/<owner>/<repo>.git
```
