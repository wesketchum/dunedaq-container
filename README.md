# dunedaq-env

Containerized DUNE DAQ development environment for macOS, using Podman.

- **CVMFS** is served by a privileged sidecar container (`registry.cern.ch/cvmfs/service`)
- **DUNE DAQ** runs in `ghcr.io/dune-daq/alma9-spack:latest`, with `/cvmfs` mounted read-only from the sidecar
- Orchestrated with `podman-compose`
- Your work directory, shell history, and user identity persist across container restarts
- AI agents build and test through the job service's MCP tools (`daq_*`): in this container, or natively on daq.fnal.gov for big integration tests (see [Agent-driven workflow](#agent-driven-workflow-claude-code-codex))

## Prerequisites

```bash
brew install podman podman-compose
```

## First-time setup

### 1. Initialize the Podman machine

Edit CPU/RAM/disk defaults at the top of the script if needed, then:

```bash
./init-podman-machine.sh
```

This creates a **rootful** Podman VM and installs a systemd service that configures the shared CVMFS mountpoint on every boot. It must be rootful — rootless Podman cannot do FUSE mounts inside containers.

### 2. Run the user setup script

```bash
./setup.sh
```

This creates:
- `.env` — your host UID/GID, read by `podman-compose` so the container runs as you
- `work/container_passwd` — a minimal passwd file so the container knows your username
- `work/.bash_profile` — copied from `templates/bash_profile` (only if it doesn't already exist — re-running `setup.sh` never overwrites your copy). Sets up the Rosetta/spack workaround (see [Apple Silicon](#apple-silicon-m1m2m3m4m5)) and a `git_clone_dunedaq` helper.
- `work/.ssh/` loopback-sshd files for integration tests (see [Integration tests and sshd](#integration-tests-and-sshd)). Existing files are never overwritten.
- `work/` — your persistent work directory (code, history, dotfiles)

Not created by this script, but needed for a fully working environment — set these up yourself in `work/` if you need them:
- `work/.gitconfig` — git identity (`user.name`/`user.email`) for commits made inside the container
- `work/.ssh` — an SSH keypair with GitHub access, if you'll be cloning/pushing over SSH (e.g. via the `git_clone_dunedaq` helper)

### 3. Start the stack

```bash
podman-compose up -d
```

This starts the CVMFS sidecar first, waits for it to pass its healthcheck, then starts the DAQ container.

### 4. Open a shell

```bash
./shell.sh
```

Inside the container you will be running as yourself (not root), with:
- `/work` as your home directory and working directory
- `/work/.bash_history` persisting your shell history across sessions
- `/cvmfs/dunedaq.opensciencegrid.org` and `/cvmfs/dunedaq-development.opensciencegrid.org` available read-only

## After a reboot

The Podman machine does not start automatically on macOS boot. Run:

```bash
podman machine start dunedaq
cd ~/dunedaq-container && podman-compose up -d
```

Then `./shell.sh` as usual. The containers have `restart: unless-stopped`, so if the machine was running when you last shut down, `podman machine start` may restore them automatically — but `podman-compose up -d` is always safe to run.

## Daily workflow

| Task | Command |
|------|---------|
| Start whatever is down, and check health | `bin/daq-stack ensure` |
| Start stack by hand | `podman-compose up -d` |
| Open DAQ shell | `./shell.sh` |
| Stop stack (kills running jobs; check `bin/daq-stack status` shows `jobs: 0 active` first) | `podman-compose down` |
| Recreate stack (fresh CVMFS cache) | `./restart.sh` |
| View logs | `podman-compose logs -f` |
| Check CVMFS health | `podman ps --format "{{.Names}}\t{{.Status}}"` |

## Agent-driven workflow (Claude Code, Codex)

Agents build and test through a job service that offers MCP tools: `daq_submit`, `daq_result`, `daq_log`, `daq_list`, `daq_cancel`, `daq_areas`, `daq_releases` and `daq_status`. A request is a list of steps (create a work area, clone, build, unit tests, lint, integration tests, ...). It runs in the background, under shared limits: one job per area, two in total, integtests alone.

The service is [`mcp-jobd`](https://github.com/wesketchum/mcp-jobd) with its `dunedaq` stack pack: a separate checkout (default `~/mcp-jobd`) that runs on the host and starts each job in the container. Its settings for this stack are `mcp-jobd.conf`, which `setup.sh` writes from `mcp-jobd.conf.example`; state and logs are in `work/.mcp-jobd/`. It replaced **daq-jobd** (`jobd/`, `bin/daq-jobd`), the earlier service that ran inside the container. daq-jobd is still here and still works on its own, with its own queue in `work/.daq-jobs/`; `bin/daq-stack` counts the jobs of both before it restarts anything. Its design notes are in [`jobd/README.md`](jobd/README.md).

The `dunedaq` plugin registers the server and the client skill:
- **Claude Code:** install the [dunedaq-ai-tools](https://github.com/wesketchum/dunedaq-ai-tools) plugin.
  ```
  /plugin marketplace add wesketchum/dunedaq-ai-tools
  /plugin install dunedaq@dunedaq-ai-tools
  ```
  `/mcp` should then list `plugin:dunedaq:dunedaq-jobd`.
- **Codex:** ai_tools' `scripts/install-codex.sh --apply` registers the same server.

From any session (e.g. one working in `~/dunedaq/all_repos`), ask it to build or test something, or use `/dunedaq:dunedaq-env-client`. Agents edit code directly in `work/<area>/sourcecode/` on the host. With no broker in between, they also keep the stack healthy themselves (`bin/daq-stack ensure`, `restart-if-idle`), as the skill describes. To watch what they are running, here and on the Fermilab hosts, use `~/mcp-jobd/bin/mcp-jobd --conf mcp-jobd.conf top`. Nothing is pushed from the container: pushes to GitHub are blocked there, and publishing is left to you.

### On daq.fnal.gov (big integration tests)

The same service runs natively on daq.fnal.gov (Alma 9, 128 CPUs), registered as `dunedaq-jobd-fnal`. It's the place for integration tests that need 30 CPUs.
- Code travels by git. The host clones from GitHub, and its work clones accept `git push` over ssh from your machine: `clone` returns the URL, you add it as the `daqfnal` remote of your own clone, push a branch, and request `checkout` of it. A later push to the checked-out branch updates the files directly.
- Connecting needs a valid Kerberos ticket.

dunebuild03.fnal.gov works the same way (`dunedaq-jobd-build`, 24 CPUs). More people can log in there, and its settings work for any user as they are.

On each host the service is a checkout of `mcp-jobd` and one of the config files in its `conf/dunedaq/`, used in place; nothing from this repo is needed there. Setup and use are documented in `mcp-jobd`'s `docs/` (`remote-hosts.md` for the Fermilab machines, `local-containers.md` for this container). The hourly mirror (`jobd/update_mirror.sh`) and `bin/daq-jobd remote-add` belong to daq-jobd's way of doing this and are no longer used; [`jobd/README.md`](jobd/README.md#native-hosts-daqfnalgov) describes them.

| Piece | Purpose |
|---|---|
| `AGENTS.md` | Instructions for AI agents working in this repo (`CLAUDE.md` just imports it) |
| `mcp-jobd.conf.example` | Settings of the job service (`mcp-jobd`) for this stack; `setup.sh` writes `mcp-jobd.conf` from it |
| `jobd/daq_jobd.py` | The earlier daq-jobd service (MCP server and request runner), kept working |
| `bin/daq-jobd` | Starts daq-jobd: `mcp` (container), `--conf <file> mcp` (native host), `wait <id>`, `top`, `remote-add` (for its mirrors) |
| `jobd/update_mirror.sh`, `jobd/native.conf.example`, `jobd/dunebuild03.conf`, `jobd/native_hosts` | Native hosts: hourly repo mirror, host settings, and the list of hosts |
| `bin/daq-exec` | Run a command in the container with the DAQ env set up correctly (handles the Rosetta `SPACK_ROOT` trap) |
| `bin/daq-job` | Job queue and locks shared with daq-jobd: one per work area, ≤2 total, integtests exclusive; state and logs in `work/.daq-jobs/` |
| `bin/daq-stack` | `status` / `ensure` / `restart-if-idle` (refuses if jobs in either queue or interactive shells are active) |
| `.claude/agents/daq-log-triage.md` | Read-only subagent that diagnoses failed build/test logs |
| `.claude/skills/dunedaq-env/` | The older broker: a long-lived session (`claude --model sonnet`, then `/dunedaq-env`) that serves `PROTOCOL.md` messages. It still works and shares daq-jobd's queue, but nothing needs it any more |

## Integration tests and sshd

drunc's default process manager (`ssh-standalone`) starts every DAQ app with `ssh <user>@<hostname>`, even when the whole system runs on one machine. Without an sshd, integtests fail with `ssh: connect to host ... port 22: Connection refused`.

The official image already ships `openssh-server`, so this is all set up at run time and needs no custom image:
- `compose.yaml` gives the container a stable hostname (`dunedaq-app`), and its entrypoint starts a **non-root sshd on port 2222** before the login shell.
- `setup.sh` writes the sshd config, host key, a separate loopback keypair (`id_ed25519_loopback`, added to `authorized_keys`) and a `Host localhost 127.0.0.1 dunedaq-app` block in `work/.ssh/config` that points those names at port 2222. Other hosts (e.g. GitHub) are unaffected.
- `bin/daq-stack status` checks it end to end (an `ssh dunedaq-app true` inside the container), and `bin/daq-stack ensure` restarts sshd if it has died. Log: `work/.ssh/sshd/sshd.log`. Its warning that "'UsePAM no' is not supported in RHEL" is expected: a non-root sshd can't use PAM.

The bundle script's `ps` (numad check) and `jq` (copying failed-test dirs) aren't in the image. Both are optional and only produce warnings without them. The container doesn't install them at startup. To add them: `podman exec -u root dunedaq-app dnf install -y -q --disablerepo=epel procps-ng jq`. They last until the container is recreated. The job service's integtest step warns when they're missing.

## Customizing the Podman machine

Edit the variables at the top of `init-podman-machine.sh`:

```bash
CPUS=12
MEMORY_MB=24576   # 24 GB
DISK_GB=200
```

To rebuild an existing machine:

```bash
podman machine stop dunedaq && podman machine rm dunedaq
./init-podman-machine.sh
./setup.sh
podman-compose up -d
```

## Apple Silicon (M1/M2/M3/M4/M5)

`ghcr.io/dune-daq/alma9-spack` is an x86_64-only image — there is no ARM64 build. On Apple Silicon, `init-podman-machine.sh` automatically uses Apple's Virtualization Framework (`vz`) and Rosetta 2 for x86_64 emulation, which is significantly faster than QEMU software emulation.

Rosetta must be installed before running the init script:

```bash
softwareupdate --install-rosetta
```

If Rosetta is not present, the script will warn and fall back to QEMU emulation (everything works, but builds will be slower).

The full setup procedure is otherwise identical on Apple Silicon.

## CVMFS repositories

The sidecar mounts the repositories listed in `CVMFS_REPOSITORIES` in `compose.yaml`. To add or remove repos, edit that environment variable and also update the `healthcheck` test and the `mkdir` lines in `init-podman-machine.sh`, then rebuild the machine.

## Troubleshooting

**CVMFS sidecar crash-loops (`podman inspect dunedaq-cvmfs --format "{{.RestartCount}}"` is high)**
- Check logs: `podman logs dunedaq-cvmfs --tail 30`
- Likely cause: the repo mount point directories don't exist on the VM. Verify the systemd service ran: `podman machine ssh dunedaq -- systemctl status cvmfs-mountpoint.service`
- If the service is missing the `mkdir` lines, SSH into the VM and update `/etc/systemd/system/cvmfs-mountpoint.service` to include an `ExecStart=/bin/mkdir -p /run/cvmfs/<repo>` line for each repository, then `sudo systemctl daemon-reload`.

**CVMFS reads fail with "Input/output error" during a build**
- Usually a stuck or corrupted cached chunk. Run `./restart.sh` — it recreates the stack (wiping the sidecar's writable layer / CVMFS cache), and unlike a plain `podman restart` or `podman-compose down && up`, it also waits for a real CVMFS read to succeed before returning (the compose healthcheck's `test -d` alone is a false positive).

**CVMFS sidecar requires rootful Podman**
- Check: `podman machine ssh dunedaq -- podman info 2>/dev/null | grep -i rootless`
- If `rootless: true`, run: `podman machine stop dunedaq && podman machine set --rootful dunedaq && podman machine start dunedaq`

**`/cvmfs` is empty inside the DAQ container**
- The sidecar must be healthy before the DAQ container starts. Check: `podman ps --format "{{.Names}}\t{{.Status}}"`
- If the sidecar is healthy but `/cvmfs` is still empty, check mount propagation on the VM: `podman machine ssh dunedaq -- cat /proc/self/mountinfo | grep cvmfs` — you should see `shared:` in the options.

**Running as root inside the container instead of yourself**
- Make sure `./setup.sh` has been run and `.env` exists in the repo directory.
- Check that `work/container_passwd` exists and contains your username/UID.

**Integtests fail with `ssh: connect to host ... Connection refused`**
- Run `bin/daq-stack status`. If `sshd` is not reachable, run `bin/daq-stack ensure`.
- If `work/.ssh/sshd/sshd_config` is missing, run `./setup.sh`. A container created before the sshd change needs `bin/daq-stack restart-if-idle` so it picks up the hostname and entrypoint.

**Permission errors on `./work`**
- The `:Z` mount option applies SELinux relabeling, required for rootful Podman. Do not remove it.
