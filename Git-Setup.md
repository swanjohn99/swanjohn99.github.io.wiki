Project Git Workflow Guide1. Initial Setup: GitHub CLIThe GitHub CLI (gh) is the recommended tool for managing your repository via the command line.WindowsOpen PowerShell as Administrator.Run: winget install --id GitHub.cliRestart your terminal and run gh --version to verify.Linux (Ubuntu/Debian)Add the key:Bashcurl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
2. **Add the repository:**
   ```bash
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
Install:Bashsudo apt update && sudo apt install gh

### Authentication
Once installed, run this command and follow the interactive prompts:
```bash
gh auth login
2. Creating the Remote RepositoryUse these steps to turn your local project folder into a private GitHub repository.Initialize Local Git: In your project root, run:git init -b main2. **Create Private Repo on GitHub:**
   Run the following command. Replace `<project-name>` with your desired name:
   ```bash
   gh repo create <project-name> --private --source=. --remote=origin --push
--private: Ensures the code isn't public.--source=.: Uses the current folder as the repository content.--remote=origin: Automatically sets up the link to GitHub.--push: Pushes your current files to the new repo immediately.3. Managing .gitignoreThe .gitignore file tells Git which files to ignore (e.g., secrets, logs, temporary files).Create the file: Run touch .gitignore in your project root.Add patterns: Open the file and add filenames or folder names, one per line (e.g., .env, node_modules/, *.log).If a file was already tracked: If you accidentally committed a file that should be ignored, remove it from Git's tracking (but keep it on your disk) using:git rm --cached
---

## 4. Daily Development Workflow
Since you are working solely on the `main` branch, follow this cycle:

1. **Check Status:** `git status`
2. **Stage Changes:** `git add .`
3. **Commit:** `git commit -m "Your descriptive message here"`
4. **Push:** `git push origin main`

---

## 5. Removing Files and Directories
*   **Remove a File:**
    ```bash
git rm <filename>
git commit -m "Remove <filename>"
Remove a Directory:Bashgit rm -r <directory_name>/
git commit -m "Remove directory <directory_name>"

> **Note:** If you only want to remove the item from GitHub (remote) but **keep** the file on your local computer, use the `--cached` flag (e.g., `git rm -r --cached <directory_name>/`).

---

## 6. Handling Merge Conflicts
If you work on different computers, your local history might get out of sync. If `git push` fails:

1. **Pull the latest:** `git pull origin main`
2. **Resolve:** Open conflicted files in your editor, remove the markers (`<<<<<<<`, `=======`, `>>>>>>>`), and choose the code to keep.
3. **Finalize:**
   ```bash
   git add .
   git commit -m "Resolved merge conflict"
   git push origin main
7. Quick Reference TableActionCommandAuthenticate CLIgh auth loginInitialize Local Gitgit init -b mainCreate Private Remotegh repo create <name> --private --source=. --remote=originCheck Statusgit statusStage Allgit add .Commitgit commit -m "Message"Push to GitHubgit push origin mainPull from GitHubgit pull origin mainDelete Filegit rm <filename>Delete Foldergit rm -r <dirname>