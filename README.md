# acontagent — isolated dev boxes on Apple's container runtime

This directory contains a Python script that creates and
provisions a lightweight VM using Apple's
[`container`](https://github.com/apple/container) tool.

The script uses the Python 3 that macOS supplies (3.9) and the standard
library only. You install nothing.

## Synopsis

```shell
cat > ~/.config/acontagent/config <<'EOF'
# acontagent settings (shell syntax; the script parses it, it does not source it)
ACONTAGENT_CPUS=8
ACONTAGENT_MEMORY=32G
# identities to forward in an ssh session to the box
# the list should contain a valid SSH key for the git host you use
ACONTAGENT_AGENT_KEYS="~/.ssh/github.com"
EOF

./acontagent -h           # print the help
./acontagent build        # build the box from the Containerfile
./acontagent clone        # clone a repository inside the box
./acontagent provision    # provision the box (install /nix, etc.)
./acontagent up           # start
./acontagent gh-login     # login into github
./acontagent claude-login # login Claude Code
./acontagent vibe-login   # login Mistral Vibe
```

## Configuration

The script reads a setting from five layers. Each layer overrides the one
before it: the built-in default, the global config file
(`~/.config/acontagent/config`), the per-box config file
(`~/.config/acontagent/config.<name>`), the environment, then the command line.

Put a setting that two boxes cannot share in the per-box file. An example is
`ACONTAGENT_SSH_PORT`, because two boxes cannot publish the same port.

```shell
cat > ~/.config/acontagent/config.testbox <<'EOF'
ACONTAGENT_CPUS=2
ACONTAGENT_MEMORY=4G
EOF

./acontagent up --name testbox
./acontagent ssh --name testbox
```

## Connecting to the box

Each box has its own address on the container network. The `ssh`, `cp` and
`ssh-proxy` commands read this address from the runtime, so you do not
configure it. Two boxes do not collide, because each box has its own address.

`acontagent status` prints an entry for `~/.ssh/config`. Use this entry for the
Claude Code app and for VS Code Remote-SSH. A box takes a new address each
time it starts. The entry therefore calls `acontagent ssh-proxy`, which finds
the address at connection time, instead of naming an address.

`ACONTAGENT_SSH_HOST` selects the address:

* `auto` (the default): the container network address.
* `ip`: the container network address. The command fails if the box has none.
* `published`: `127.0.0.1` and the published port.

A box publishes no port by default. To publish the sshd of a box on
`127.0.0.1`, set `ACONTAGENT_SSH_PORT` and create the box again.

_Rationale_: the published port does not work with `container` 1.4.1 on macOS
26.7. The host accepts the connection and then does not forward it to the box.
A connection to the container network address works. Publish a port again
after a release of `container` repairs the forward.

## Requirements and design principles

The box SHOULD share as little state and as few credentials with the
host environment as possible.

The agent SHOULD be able to do meaningful work in auto mode.

## Provisioning

After building the image (`build`), clone the repositories you want to work
on into the box with `clone`. With no arguments, `clone` checks out the
origin URL of the git checkout you run it from; pass a URL (and optionally a
directory name) to clone anything else. Each clone lands in
`/root/workspace/<name>`.

After you cloned, `provision` the box. Provisioning installs nix into the
`/nix` mount, links every tool's state onto the state volume, and warms the
dev shell of each clone that carries a `flake.nix` at its root, so the build
toolchain is realized before the first real use. Set `ACONTAGENT_WARM=0` (or
pass `--no-warm`) to skip the warm-up.

The build toolchain is not in the image; it comes from each repo's own nix
dev shell. A repo without a flake simply does not get a warm-up.

### State

No directories are shared between the host and the guest environment. In
particular, the repository is checked out in the box itself.

The box mounts four different volumes (see the help for the default
volume names):

* `/root/workspace`: Source code and work files.
* `/nix`: The nix volume.
* `/root/.state`: Tool state, which includes every login.
* `/root/.cache`: The cache volume (used for cargo).

_Rationale_: Sharing a git-repository between the host and the guest
leads to inconsistencies. For example, paths of worktrees typically do
not match between the host and guest environment.

_Rationale 2_: APFS is case-insensitive by default, whereas linux
typically assumes case-sensitivity.

### Credentials

The box keeps its own logins. `provision` makes a symbolic link from each
tool's default location into the state volume:

* `/root/.claude` -> `/root/.state/claude`
* `/root/.config/gh` -> `/root/.state/gh`
* `/root/.vibe` -> `/root/.state/vibe`

The tools keep their documented paths, and each login stays available after
`acontagent rm`. A new tool needs one more symbolic link, not a new volume.

You sign in inside the box. `acontagent claude-login` runs `claude auth login`
there. You open the printed URL on the Mac, but Claude writes the credentials
in the box. `acontagent vibe-login` runs `vibe --setup` there the same way:
you open the printed URL on the Mac, and Vibe writes its credentials in the
box, under `/root/.vibe` on the state volume. `acontagent gh-login` reads a
token from the macOS keychain item `acontagent-gh` and sends it to
`gh auth login --with-token` over standard input. The token never goes to a
file on the host, and never into the image.

The box holds no key of yours. For a `git` operation that needs a credential,
`acontagent ssh --agent` starts a private `ssh-agent` that holds only the keys in
`ACONTAGENT_AGENT_KEYS`, and forwards that agent for one session. A normal agent
forward would give the box every key the host agent holds.

The keys stay in the agent for the whole session. The command kills the agent
when the session ends, which is the limit on how long the box can use a key.
To make the limit shorter, set `ACONTAGENT_AGENT_LIFETIME` to a number of seconds.
The agent then forgets the key after this time, and you start a new session to
use the key again.
