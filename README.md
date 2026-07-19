# Enterprise IT Administration Lab (`eitalf-labs`)

A reproducible, zero-cost enterprise IT course: 11 paired lessons and hands-on labs
covering Active Directory, DNS, the Jumphost security pattern, RDP, SSH, Kerberos
time synchronisation, and cross-platform identity with SSSD.

Built as a static site with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/)
and published free on GitHub Pages. No backend, no database, no hosting cost.

---

## 1. Open the project in VS Code

```bash
cd eitalf-labs
code .
```

Recommended extensions (optional but helpful):

- **Python** \u2014 for the virtual environment
- **YAML** \u2014 catches indentation errors in `mkdocs.yml`
- **Markdown All in One** \u2014 preview and formatting

---

## 2. Run the site locally

You need **Python 3.9 or newer**. Check with `python --version`.

=== "Windows (PowerShell)"

    ```powershell
    python -m venv .venv
    .\.venv\Scripts\Activate.ps1
    pip install -r requirements.txt
    mkdocs serve
    ```

    If PowerShell blocks the activation script:
    ```powershell
    Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
    ```

=== "macOS / Linux"

    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    mkdocs serve
    ```

Then open **<http://127.0.0.1:8000>** in a browser.

`mkdocs serve` watches for changes and reloads automatically, so you can edit
Markdown in VS Code and see the result immediately.

To check the site builds cleanly without serving it:

```bash
mkdocs build --strict
```

`--strict` turns warnings such as broken internal links into errors. Use it before
pushing.

---

## 3. Create the GitHub repository

### 3.1 Install and configure Git

Download Git from <https://git-scm.com/downloads> if you do not have it, then set
your identity once:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### 3.2 Create an empty repository on GitHub

1. Sign in at <https://github.com> and click **+** (top right) \u2192 **New repository**.
2. **Repository name:** `eitalf-labs`
3. **Visibility:** **Public** \u2014 required for GitHub Pages on a free account.
4. **Do not** tick "Add a README", ".gitignore", or "Choose a licence". The repository
   must be empty, because this project already contains those files.
5. Click **Create repository**.

GitHub will then show you a URL like:

```
https://github.com/YOURNAME/eitalf-labs.git
```

### 3.3 Update the placeholders

Open `mkdocs.yml` and replace every occurrence of `USERNAME` with your GitHub
username. There are four:

```yaml
site_url: https://YOURNAME.github.io/eitalf-labs/
repo_url: https://github.com/YOURNAME/eitalf-labs
repo_name: YOURNAME/eitalf-labs
# and one in the extra.social section
```

---

## 4. Push the code

From inside the `eitalf-labs` folder:

```bash
git init
git add .
git commit -m "Initial commit: Enterprise IT Administration Lab course"
git branch -M main
git remote add origin https://github.com/YOURNAME/eitalf-labs.git
git push -u origin main
```

If prompted for a password, GitHub no longer accepts your account password. Use a
**Personal Access Token** instead:

1. GitHub \u2192 your avatar \u2192 **Settings** \u2192 **Developer settings**
2. **Personal access tokens** \u2192 **Tokens (classic)** \u2192 **Generate new token**
3. Tick the **repo** scope, generate, and copy the token
4. Paste it when Git asks for a password

---

## 5. Enable GitHub Pages

The included workflow (`.github/workflows/deploy.yml`) builds and publishes the site
automatically on every push to `main`. It pushes the built site to a branch called
`gh-pages`.

After your first push:

1. Go to your repository on GitHub \u2192 **Actions** tab.
2. Wait for the **Deploy docs to GitHub Pages** workflow to finish (about a minute).
   The first run creates the `gh-pages` branch.
3. Go to **Settings** \u2192 **Pages**.
4. Under **Source**, choose **Deploy from a branch**.
5. Set **Branch** to `gh-pages` and folder to `/ (root)`. Click **Save**.
6. Wait a minute, then refresh. GitHub will display the live URL:

```
https://YOURNAME.github.io/eitalf-labs/
```

!!! note
    If the Actions run fails with a permissions error, go to
    **Settings \u2192 Actions \u2192 General \u2192 Workflow permissions** and select
    **Read and write permissions**, then re-run the workflow.

### Alternative: publish manually

If you would rather not use Actions, you can deploy directly from your machine:

```bash
mkdocs gh-deploy --force
```

This builds the site and pushes it to `gh-pages` in one command. You still need to
set the Pages source in Settings the first time.

---

## 6. Making changes afterwards

```bash
git add .
git commit -m "Describe what you changed"
git push
```

The workflow rebuilds and republishes automatically. Changes appear live within a
minute or two.

---

## Project structure

```
eitalf-labs/
├─ mkdocs.yml                  # site config and navigation
├─ requirements.txt            # Python dependencies
├─ README.md                   # this file
├─ .gitignore
├─ .github/
│  └─ workflows/
│     └─ deploy.yml            # auto-build and publish on push
└─ docs/
   ├─ index.md                 # home page
   ├─ portal.md                # interactive progress portal
   ├─ architecture.md          # network topology and design decisions
   ├─ troubleshooting.md       # consolidated failure index
   ├─ assets/                  # screenshots and diagrams
   └─ modules/
      ├─ m01/ lesson.md, lab.md    # Virtualization
      ├─ m02/ lesson.md, lab.md    # Networking
      ├─ m03/ lesson.md, lab.md    # Active Directory
      ├─ m04/ lesson.md, lab.md    # DNS
      ├─ m05/ lesson.md, lab.md    # Remote access
      ├─ m06/ lesson.md, lab.md    # Domain membership
      ├─ m07/ lesson.md, lab.md    # Time and Kerberos
      ├─ m08/ lesson.md, lab.md    # Linux basics
      ├─ m09/ lesson.md, lab.md    # SSH
      ├─ m10/ lesson.md, lab.md    # Cross-platform DNS
      └─ m11/ lesson.md, lab.md    # Linux domain auth (SSSD)
```

## Adding screenshots

Drop image files into `docs/assets/` and reference them from any Markdown file:

```markdown
![AD DS roles installed](../../assets/ad-roles.png)
```

The path is relative to the Markdown file, so from inside `docs/modules/m03/` you
need `../../assets/`.

---

*Developed as part of the ICT3902C Capstone Project, Singapore Institute of Technology.*
