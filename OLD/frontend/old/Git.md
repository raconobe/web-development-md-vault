To run **personal** and **work** Git accounts on the same Debian Linux machine without key conflicts, generate two separate **Ed25519** SSH keys and map each to a custom host alias in `~/.ssh/config`.

### 1. Generate Personal and Work SSH Keys

Run both commands in your Debian terminal, replacing the comment emails with your personal and work email addresses:

```bash
ssh-keygen -t ed25519 -C "raconobe@gmail.com" -f ~/.ssh/id_ed25519_raco
ssh-keygen -t ed25519 -C "raulcontreraso@gmail.com" -f ~/.ssh/id_ed25519_rco
```

* **Verification:** Run `ls -la ~/.ssh/id_ed25519_*` and confirm four files exist: `id_ed25519_personal`, `id_ed25519_personal.pub`, `id_ed25519_work`, and `id_ed25519_work.pub`.

```bash
ls -la ~/.ssh/id_ed25519_*
```

### 2. Configure `~/.ssh/config` with Host Aliases

Create or update `~/.ssh/config` so SSH selects the exact key per alias and prevents falling back to unrelated keys (`IdentitiesOnly yes`). Below is a complete configuration targeting `github.com` (adjust `HostName` to `gitlab.com` or your self-hosted Git host if needed):

```bash
nano ~/.ssh/config
```

```sshconfig
Host github-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_personal
  IdentitiesOnly yes
  AddKeysToAgent yes

Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_work
  IdentitiesOnly yes
  AddKeysToAgent yes
```

Set strict permissions on `~/.ssh` and `~/.ssh/config`:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config ~/.ssh/id_ed25519_raco  ~/.ssh/id_ed25519_rco
chmod 644 ~/.ssh/id_ed25519_raco.pub ~/.ssh/id_ed25519_rco.pub
```

Re-apply permissions after editing `~/.ssh/config`:

Bash

```bash
chmod 600 ~/.ssh/config
```

* **Verification:** Run `sshd -T -F ~/.ssh/config 2>/dev/null || grep -E "^(Host|IdentityFile|IdentitiesOnly)" ~/.ssh/config` to confirm both host blocks and key paths are readable.

```
sshd -T -F ~/.ssh/config 2>/dev/null || grep -E "^(Host|IdentityFile|IdentitiesOnly)" ~/.ssh/config
```

### 3. Start `ssh-agent` and Load Both Keys

Start the SSH agent and add both private keys:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_raco
ssh-add ~/.ssh/id_ed25519_rco
```

* **Verification:** Run `ssh-add -l` and verify both `id_ed25519_personal` and `id_ed25519_work` fingerprints appear.

### 4. Add Public Keys to Your Git Provider Accounts

Print each public key and add it under **SSH and GPG keys** in the corresponding account (personal account for `personal.pub`, work account for `work.pub`):

```bash
cat ~/.ssh/id_ed25519_raco.pub
cat ~/.ssh/id_ed25519_rco.pub
```

---

### Add Both Keys on the GitHub Website

1. **Personal GitHub account (`raconobe@gmail.com`):**

   - Log in to the personal account on **github.com**.

   - Click your profile avatar (top right) -> **Settings** -> **SSH and GPG keys** -> **New SSH key**.

   - Enter a **Title** (for example, `debian-work-hp-raco`), set **Key type** to `Authentication Key`, and paste the full line from `~/.ssh/id_ed25519_raco.pub`:

     Plaintext

     ```
     ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIA9SyNeKuFVhwcBz+xfdVABXGmU4EFSlMFrs3SUrz3X/ raconobe@gmail.com
     ```

   - Click **Add SSH key**.

2. **Second GitHub account (`raulcontreraso@gmail.com`):**

   - Log in to that second GitHub account on **github.com** (in a separate browser profile/window or after signing out).

   - Go to **Settings** -> **SSH and GPG keys** -> **New SSH key**.

   - Enter a **Title** (for example, `debian-work-hp-rco`), set **Key type** to `Authentication Key`, and paste the full line from `~/.ssh/id_ed25519_rco.pub`:

     Plaintext

     ```
     ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIPuHk7fdVIqYCRSRuWlMvroz064vfPvpN1u1aFdJjR2t raulcontreraso@gmail.com
     ```

   - Click **Add SSH key**.

### Verify Authentication from Debian

Once both keys are added on GitHub, run:

Bash

```
ssh -T git@github.com-raco
ssh -T git@github.com-rco
```

- **Verification:** Both commands should return `Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.` instead of `Permission denied (publickey).` (Note: if an organization enforces SAML SSO on a work/org repo, you will also click **Configure SSO** next to the key on GitHub after adding it.)

 ---

Test both SSH connections from Debian:

```bash
ssh -T git@github.com-rco
ssh -T git@github.com-raco
```

* **Verification:** GitHub responds with an authentication message such as `Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.` (Exit status `1` on GitHub's `ssh -T` test is normal).

### 5. Point Remotes to Your Host Aliases and Set Local Git Identity

Inside a **personal** repository, point `origin` to `github-personal` and set local Git user details:

```bash
git remote set-url origin git@github-personal:PERSONAL_USER/REPO_NAME.git
git config user.name "Your Name"
git config user.email "personal@example.com"
```

Inside a **work** repository, point `origin` to `github-work` and set local work Git user details:

```bash
git remote set-url origin git@github-work:WORK_ORG/REPO_NAME.git
git config user.name "Your Name"
git config user.email "work@company.com"
```

* **Verification:** Run `git remote -v && git config --list --local` inside each repository to confirm the custom `git@github-personal:` or `git@github-work:` remote URL and matching local `user.email`.

----

### Step 1: Confirm Your Current Path & Initialize Git

Run these commands in your current terminal session:

Bash

```
pwd
git init -b main
```

- **Verification:** Run `ls -la` and `git status`. You should see a new `.git` directory and `On branch main` with your untracked files listed.

### Step 2: Verify Local Git Identity (`raco`)

Your prompt shows `user.name` is `Project Vault RACO` and `user.email` is `raconobe@gmail.com`. Double-check them locally in this repo:

Bash

```
git config --local user.name
git config --local user.email
```

*(If either is empty or wrong, set it with `git config user.name "Project Vault RACO"` and `git config user.email "raconobe@gmail.com"`.)*

```
 git config user.name "Project Vault RACO"
 git config user.email "raconobe@gmail.com"
```

- **Verification:** Both commands print `Project Vault RACO` and `raconobe@gmail.com`.

### Step 3: Add a `.gitignore` Before Staging Files

Before running `git add .`, create a `.gitignore` file in `~/Desktop/web-development` so temporary editor/OS files aren't committed accidentally:

Bash

```
cat << 'EOF' > .gitignore
.DS_Store
Thumbs.db
*.tmp
*.swp
*~
EOF
```

- **Verification:** Run `cat .gitignore` to confirm the file was created cleanly.

### Step 4: Stage and Make Your First Commit

Stage your files and commit them to `main`:

Bash

```
git status
git add .
git commit -m "Initialize web-development vault with CSS hub, CUBE notes, and tutorials"
```

- **Verification:** Run `git log -n 1` to confirm your commit hash, author (`Project Vault RACO <raconobe@gmail.com>`), and commit message appear.

### Step 5: Connect the `origin` Remote Using Your `github.com-raco` SSH Alias

Create an empty repository on your **personal GitHub account (`raconobe@gmail.com`)** first (do **not** check "Add a README" or ".gitignore" if you want a clean initial push, or pull first if you do). Then attach `origin` using `git@github.com-raco:`—**not** `git@github.com:`—so `~/.ssh/config` selects `id_ed25519_raco`:

Bash

```
git remote add origin git@github.com-raco:raconobe/web-development-md-vault.git
git remote -v
```

*(Replace `YOUR_RACO_USERNAME` and `YOUR_REPO_NAME` with your actual GitHub username and repository name.)*

- **Verification:** `git remote -v` shows both `fetch` and `push` pointing to `git@github.com-raco:YOUR_RACO_USERNAME/YOUR_REPO_NAME.git`.

### Step 6: Push `main` to GitHub

Push your local `main` branch and set upstream tracking:

Bash

```
git push -u origin main
```

- **Verification:** Run `git status` (it should say `Your branch is up to date with 'origin/main'.`) and refresh your repository page on GitHub to verify all folders and Markdown files are uploaded.

What is the exact GitHub `username/repo` name you want to push to under `github.com-raco`?







### 3. Commit, Push, and Verify the Live URLs

In your terminal inside `~/Desktop/web-development`, stage, commit, and push your changes:

Bash

```
git status
git add .
git commit -m "Add root vault index, front matter, and CSS hub pages"
git push
```

Then verify in two steps:
