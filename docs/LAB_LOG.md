# OmniOrder Engineering Lab — Running Command, Issue & Resolution Log

> **Purpose:** Chronological engineering record of architecture decisions, setup commands, troubleshooting root causes, and verification gates across all 10 phases of Project OmniOrder.

## Phase 0: Isolated Workstation, Identity & FinOps Guardrails

### Entry 001 — Workstation Disk Encryption & Workspace Initialization

* **Date:** 2026-11-26

* **Why We Did This:**

  * **Full-Disk Encryption (FileVault):** Protects cached OAuth tokens, local repo files, and system state at rest if the physical laptop is ever lost or stolen.

  * **Dedicated Workspace Path (`~/workspace/omniorder-platform`):** Keeping active code out of `~/Desktop`, `~/Documents`, or iCloud-synced folders prevents accidental cloud backup of temporary lab artifacts and creates a single narrow directory boundary for container mounting.

* **Commands Issued:**

  ```
  fdesetup status
  mkdir -p ~/workspace/omniorder-platform/.devcontainer
  cd ~/workspace/omniorder-platform
  git init -b main
  ```

* **Issue Faced:** `git init -b main` blocked with:
  `You have not agreed to the Xcode and Apple SDKs license. You must agree to the license below in order to use Xcode.`

* **Root Cause:** On macOS, `/usr/bin/git` is an Apple Command Line Tools shim that refuses to run until the updated Xcode SDK license is accepted.

* **Resolution:** Accepted the Xcode license via CLI and re-initialized the Git repository on branch `main`:

  ```
  sudo xcodebuild -license accept
  git init -b main
  ```

* **Verification:**

  * `fdesetup status` confirmed `FileVault is On.`

  * `git init -b main` initialized `/Users/jags/workspace/omniorder-platform/.git/`.

### Entry 002 — Container Runtime Selection: Removing OrbStack & Adopting Rootless Colima

* **Date:** 2026-11-26

* **Why We Did This:**

  * **Hypervisor Isolation:** macOS cannot run Linux containers natively; a lightweight Linux VM provides hardware-level isolation between our personal macOS host and our development environment.

  * **Zero Privileged Host Daemons:** Avoiding root-level helper tools on the personal Mac reduces the host attack surface while still providing a full Docker-compatible engine in userspace.

* **Commands Issued:**

  ```
  brew install --cask orbstack
  open -a OrbStack
  ```

* **Issue Faced:**

  1. OrbStack prompted for macOS Administrator credentials (`Install Helper`) to install a privileged `launchd` daemon (`dev.kdrag0n.MacVirt.Helper`) for virtual network routing and `/var/run/docker.sock`.

  2. During OrbStack removal (`brew uninstall --zap --cask orbstack`), Homebrew warned that macOS TCC protected `/Users/jags/Library/Group Containers/HUAQ24HBR6.dev.orbstack` from automated trashing.

  3. During `brew install colima docker`, Homebrew paused for `[y/n]` confirmation (alongside an unrelated informational tap-trust warning for `hashicorp/tap`).

* **Root Cause:** OrbStack requires a privileged root helper for system-wide `/var/run/docker.sock` and `.orb.local` DNS integration, whereas **Colima** runs completely in userspace via Apple's `Virtualization.framework` (`vz`) using `~/.colima/default/docker.sock`.

* **Resolution:** Uninstalled OrbStack completely (including manually removing the TCC-protected Group Container folder), installed and started userspace Colima, and exported `DOCKER_HOST` in `~/.zshrc`:

  ```
  osascript -e 'quit app "OrbStack"'
  brew uninstall --zap --cask orbstack
  rm -rf ~/.orbstack
  rm -rf "/Users/jags/Library/Group Containers/HUAQ24HBR6.dev.orbstack"

  brew install colima docker
  # Confirmed [y] to install colima, docker, and lima
  colima start --cpu 4 --memory 6 --vm-type vz --mount-type virtiofs
  echo 'export DOCKER_HOST="unix://${HOME}/.colima/default/docker.sock"' >> ~/.zshrc
  source ~/.zshrc
  ```

* **Verification:** `docker info --format '{{.Name}} | {{.OSType}}'` returned `colima | linux`.

### Entry 003 — VS Code CLI Registration & Local Network Privacy Boundary

* **Date:** 2026-11-26

* **Why We Did This:**

  * **Environment Inheritance:** Launching VS Code from a terminal session that has `DOCKER_HOST` exported ensures VS Code connects directly to Colima's userspace socket.

  * **Network Blast-Radius Containment:** Denying macOS Local Network discovery prevents VS Code extensions or sandboxed tools inside the workspace from scanning devices on the home LAN while keeping local Unix sockets (`~/.colima/default/docker.sock`) and outbound internet access intact.

* **Commands Issued:**

  ```
  code .
  ```

* **Issue Faced:**

  1. `zsh: command not found: code` when running from Terminal.

  2. macOS prompted: *"Visual Studio Code would like to find devices on local networks."*

* **Root Cause:** VS Code's `app/bin` directory is not added to `$PATH` by default on macOS, and VS Code probes LAN interfaces on initial startup.

* **Resolution:**

  1. Launched VS Code via `open -a "Visual Studio Code" .` (and added `/Applications/Visual Studio Code.app/Contents/Resources/app/bin` to `$PATH` in `~/.zshrc`).

  2. Clicked **Don't Allow** on the macOS Local Network privacy prompt.

* **Verification:** VS Code opened `omniorder-platform` and connected to Colima cleanly without LAN permissions.

### Entry 004 — Hardened Dev Container Build & Rootless `gitleaks` Installation

* **Date:** 2026-11-26

* **Why We Did This:**

  * **Filesystem Sandboxing:** Reopening the project inside a Dev Container bind-mounts *only* `/workspaces/omniorder-platform`. Personal host directories (`/Users/jags/Documents`, `~/.ssh`, browser cookies) are completely invisible to third-party packages (`pip`, `npm`, Terraform providers) and AI coding agents.

  * **Kernel & Privilege Hardening:** Running as non-root `vscode` with `--cap-drop=ALL` and `--security-opt=no-new-privileges:true` prevents privilege escalation inside the container.

  * **Deterministic Tooling:** Pins Terraform `1.9.8`, Python `3.12`, `gh`, `gitleaks v8.21.2`, `pre-commit`, and `detect-secrets` as code.

* **Commands Issued:**

  ```
  # Launched Dev Containers: Reopen in Container in VS Code
  whoami
  ls -la /Users
  terraform -v
  gitleaks version
  ```

* **Issue Faced:** `gitleaks version` returned `bash: gitleaks: command not found` inside the container, even after attempting `sudo tar ... -C /usr/local/bin`.

* **Root Cause:**

  1. The initial `postCreateCommand` exited early during `pip install` before reaching the `gitleaks` download step.

  2. Subsequent attempts to extract `gitleaks` into `/usr/local/bin` via `sudo` failed because `--security-opt=no-new-privileges:true` intentionally blocks `sudo` privilege elevation inside the container.

* **Resolution:** Installed `gitleaks v8.21.2` into user-owned `~/.local/bin` (requiring zero `sudo`), installed `pre-commit` and `detect-secrets` via `python3 -m pip install --user`, exported `$HOME/.local/bin` in `~/.bashrc`, and updated `.devcontainer/devcontainer.json` for reproducible future rebuilds:

  ```
  mkdir -p ~/.local/bin
  ARCH=$(uname -m | sed 's/x86_64/x64/;s/aarch64/arm64/')
  curl -fL "https://github.com/gitleaks/gitleaks/releases/download/v8.21.2/gitleaks_8.21.2_linux_${ARCH}.tar.gz" -o /tmp/gitleaks.tar.gz
  tar -xzf /tmp/gitleaks.tar.gz -C ~/.local/bin gitleaks
  chmod +x ~/.local/bin/gitleaks
  rm -f /tmp/gitleaks.tar.gz

  echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
  export PATH="$HOME/.local/bin:$PATH"
  python3 -m pip install --user pre-commit detect-secrets
  ```

* **Verification:**

  * `whoami` -> `vscode`

  * `ls -la /Users` -> `No such file or directory` (host filesystem isolated)

  * `terraform -v` -> `Terraform v1.9.8`

  * `gitleaks version` -> `8.21.2`

  * `pre-commit --version` -> verified installed

### Entry 005 — Colima VM Mount Restriction & Docker Socket Boundary Hardening

* **Date:** 2026-12-02

* **Why We Did This:**

  * **Defense-in-Depth for `docker.sock`:** Because `docker-outside-of-docker` exposes Colima's Docker socket inside the Dev Container, restricting Colima's underlying VM mount ensures that even if a process inside the container invokes `docker run -v`, only `~/workspace/omniorder-platform` is exposed to the Linux VM—never personal host directories like `~/Documents`, `~/Desktop`, or `~/.ssh`.

* **Commands Issued:**

  ```
  colima stop
  colima start --cpu 4 --memory 6 --vm-type vz --mount-type virtiofs --mount ~/workspace/omniorder-platform:w
  docker run --rm -v /Users/jags:/host-home alpine ls -la /host-home
  ```

* **Issue Faced:** Running `docker run --rm -v /Users:/host-users alpine ls /host-users` listed `jags`, which initially looked as though `$HOME` was still exposed.

* **Root Cause:** Linux `virtiofs` creates empty `root:root` parent stub directories (`/Users/jags`) leading down to the mounted child directory (`workspace/omniorder-platform`).

* **Resolution:** Inspected `/Users/jags` inside the test container to confirm only the `workspace` directory stub existed, with zero personal files or folders exposed.

* **Verification:** `docker run --rm -v /Users/jags:/host-home alpine ls -la /host-home` listed strictly `workspace` (`root:root`).

### Entry 006 — Cryptographic SSH Identity, Secret Gates & GitHub Repository Setup

* **Date:** 2026-12-02

* **Why We Did This:**

  * **Zero Private Keys in Container:** Keeping the passphrase-protected Ed25519 private key strictly on the FileVault-encrypted macOS host and forwarding only the `ssh-agent` socket into the Dev Container allows Git authentication without exposing raw private key material to container processes or AI coding agents.

  * **Defense-in-Depth Secret Gates:** Combining local `gitleaks` + `detect-secrets` pre-commit hooks with GitHub server-side Secret Scanning and Push Protection blocks accidental credential commits before they ever enter local or remote Git history.

* **Commands Issued:**

  ```
  # On macOS Host:
  ssh-keygen -t ed25519 -C "omniorder-lab" -f ~/.ssh/id_ed25519_omniorder
  ssh-add --apple-use-keychain ~/.ssh/id_ed25519_omniorder
  pbcopy < ~/.ssh/id_ed25519_omniorder.pub

  # Inside Dev Container:
  ssh -T git@github.com
  detect-secrets scan > .secrets.baseline
  pre-commit install
  gh auth login
  gh repo create omniorder-platform --public
  git remote set-url origin git@github.com:learners-codetree/omniorder-platform.git
  gh config set -h github.com git_protocol ssh
  gh auth logout -h github.com
  git add .devcontainer .pre-commit-config.yaml .secrets.baseline docs/LAB_LOG.md
  git commit -m "chore(phase-0): initialize hardened devcontainer and pre-commit secret gates"
  git push -u origin main
  ```

* **Issues Faced:**

  1. Initial `ssh -T git@github.com` inside the container failed with `Permission denied (publickey)` because `ssh-add -l` reported `The agent has no identities`.

  2. During the simulated secret leak drill on an empty repo (`HEAD` nonexistent), `git reset HEAD test_leak.env` returned `fatal: ambiguous argument 'HEAD'`.

  3. `gh repo view` failed due to a typo in the initial `origin` remote (`learners-code-tree` instead of `learners-codetree`), and `gh auth login` temporarily switched `git_protocol` to `https` with a plain-text token.

* **Root Cause:**

  1. Running `eval "$(ssh-agent -s)"` spawned an ephemeral agent instead of loading the key into macOS's persistent `launchd` agent that VS Code forwards.

  2. Repositories with zero commits have no `HEAD` reference yet.

  3. Extra hyphen in the remote URL and `gh`'s default HTTPS protocol selection.

* **Resolution:**

  1. Loaded `~/.ssh/id_ed25519_omniorder` directly into macOS's persistent `launchd` agent via `ssh-add --apple-use-keychain`.

  2. Unstaged the simulated leak file using `git rm --cached test_leak.env && rm -f test_leak.env`.

  3. Corrected `origin` to `git@github.com:learners-codetree/omniorder-platform.git`, reverted `gh` to SSH, logged out of `gh` to clear plain-text credentials, enabled GitHub Secret Scanning & Push Protection, and pushed `main`.

* **Verification:**

  * `ssh -T git@github.com` inside the Dev Container authenticated cleanly via forwarded agent socket.

  * Simulated `AWS_SECRET_ACCESS_KEY` commit was intercepted and blocked by `gitleaks`.

  * Initial Phase 0 baseline pushed cleanly to `https://github.com/learners-codetree/omniorder-platform`.

## Upcoming: Phase 0 — Step 3

* **Focus:** Cloud resource hierarchy, FinOps budget alerts & automated billing kill-switches, and keyless OpenID Connect (OIDC) Workload Identity Federation for GCP and Azure.
