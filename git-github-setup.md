# Git and GitHub Setup Guide

## 1. Install Git

**macOS**
```bash
brew install git
```

**Windows**
Download and run the installer from https://git-scm.com/download/win

**Linux (Debian/Ubuntu)**
```bash
sudo apt update
sudo apt install git
```

Verify installation:
```bash
git --version
```

## 2. Configure Your Identity

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Check your settings:
```bash
git config --list
```

## 3. Set Default Branch Name (optional but recommended)

```bash
git config --global init.defaultBranch main
```

## 4. Create a GitHub Account

Sign up at https://github.com if you don't already have an account.

## 5. Set Up SSH Authentication (recommended)

1. Generate a new SSH key:
   ```bash
   ssh-keygen -t ed25519 -C "you@example.com"
   ```
   Press Enter to accept the default file location, and optionally set a passphrase.

2. Start the SSH agent and add your key:
   ```bash
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519
   ```

3. Copy your public key:
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```

4. Add it to GitHub:
   - Go to **GitHub → Settings → SSH and GPG keys → New SSH key**
   - Paste your key and save

5. Test the connection:
   ```bash
   ssh -T git@github.com
   ```

## 6. Alternative: HTTPS + Personal Access Token (PAT)

If you prefer HTTPS over SSH:

1. Go to **GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)**
2. Generate a new token with `repo` scope
3. Use it as your password when prompted during `git push` or `git clone`

## 7. Create a New Local Repository

```bash
mkdir my-project
cd my-project
git init
```

## 8. Connect to a GitHub Repository

**Create the repo on GitHub first** (via the web UI, no README), then:

```bash
git remote add origin git@github.com:username/my-project.git
# or for HTTPS:
# git remote add origin https://github.com/username/my-project.git

git branch -M main
git push -u origin main
```

## 9. Clone an Existing Repository

```bash
git clone git@github.com:username/repo-name.git
```

## 10. Basic Everyday Workflow

```bash
git status                  # see changed files
git add .                   # stage changes
git commit -m "Message"     # commit changes
git push                    # push to GitHub
git pull                    # fetch and merge latest changes
```

## 11. Branching Workflow

```bash
git checkout -b feature-branch   # create and switch to a new branch
git push -u origin feature-branch

# after work is done, open a Pull Request on GitHub to merge into main
```

## 12. Useful Commands

```bash
git log --oneline --graph     # view commit history
git diff                      # see unstaged changes
git stash                     # temporarily shelve changes
git remote -v                 # view configured remotes
```

## 13. .gitignore

Create a `.gitignore` file in your project root to exclude files from version control:

```
node_modules/
.env
*.log
.DS_Store
```

GitHub provides templates for common languages/frameworks at:
https://github.com/github/gitignore
