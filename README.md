# VallentaAgent

Remote debug agent for Delphi `Linux64` targets, driven by the
[Vallenta Studio](https://github.com/Vallenta/Studio) VS Code extension. One static binary runs
on the Linux machine, is paired once with a client, and then serves the debug sessions started
by the extension. The release is x86_64 Linux only.

This repository holds the installer and the documentation. The agent itself is attached to each
[release](https://github.com/Vallenta/VallentaAgent/releases); the source is not public.

[Install and run](#install-and-run) · [lldb-server](#lldb-server) · [Pairing](#pairing) ·
[Ports](#ports) · [Running it as a service](#running-it-as-a-service) · [Logs](#logs) ·
[Environment of the debugged program](#environment-of-the-debugged-program) ·
[Attaching to a running program](#attaching-to-a-running-program) ·
[Scratch root outside the home directory](#scratch-root-outside-the-home-directory) ·
[Updating](#updating) · [Removing the agent](#removing-the-agent) · [Security](#security) ·
[Options](#options) · [Reporting problems](#reporting-problems) · [License](#license)

## Install and run

The agent is installed with one command, which needs no root rights and writes nothing outside
the home directory. The agent binary is statically linked, so no shared library, no sshd and no
per-project setup are required; `lldb-server` is the one separate requirement and is covered in
the next section. The installer needs `curl` or `wget` and `sha256sum` or `shasum`.

```sh
curl -fsSL https://github.com/Vallenta/VallentaAgent/releases/latest/download/install.sh | sh
```

The installer verifies the download against the published SHA256, puts the agent in
`~/.local/lib/vallenta-agent` and links the command into `~/.local/bin`. The command
*Vallenta Studio: Copy Linux Agent Install Command* puts that same line on the clipboard.

To install by hand instead, download the release tarball, unpack it anywhere and make the binary
executable with `chmod +x vallenta-agent`.

Start it with both ports named explicitly. Both have to be reachable from the development
machine, and the command line then states the port numbers for a firewall rule:

```sh
vallenta-agent --port 64300 --session-port-base 14301
```

Those are the defaults, so plain `vallenta-agent` binds the same ports. See [Ports](#ports) for
what has to be reachable, and what changes when the agent runs in a container.

The startup banner lists the bound ports, the detected environment and the pairing token:

```text
VallentaAgent 0.2.6
Name         : build-box
Discovery    : mDNS on UDP 5353 (eth0)
Control port : 64300
Session ports: 14301-14336
Scratch root : /home/dev/vallenta-scratch
lldb-server  : /usr/lib/llvm-18/bin/lldb-server (18.1.3)
Machine      : ubuntu 24.04 (glibc 2.39)
Paired clients: 0 (/home/dev/.config/vallenta-agent/authorized_clients.json)
Pairing token: walrus-desert-mesa-metal
```

`Name` is the name of the agent in Vallenta Studio: the hostname of the machine, or the value
given with `--name`. `Discovery` lists the network interfaces on which the agent announces
itself for *Find Agents*; see [Discovery](#discovery).

Only the banner is written to stdout; all later output is written to stderr and is described
under [Logs](#logs). SIGTERM and SIGINT shut the agent down and stop all of its session servers.

## lldb-server

`lldb-server` is not part of the release; the distribution's own package supplies it. Install it
once:

```sh
sudo apt install lldb        # Debian/Ubuntu
sudo dnf install lldb        # Fedora/RHEL
sudo pacman -S lldb          # Arch
sudo zypper install lldb     # openSUSE
```

Without it the agent still starts, can be paired, and reports the problem to Vallenta Studio;
only debug sessions are refused. The banner line then reads
`lldb-server  : MISSING - debug sessions will be refused`, followed by the install command for
the detected distribution.

Installing it afterwards needs no restart. The agent checks once at startup, and Vallenta Studio
asks it to check again when it next starts a session or tests the connection.

`lldb-server` 14 or newer is required. An older one is warned about at startup rather than
refused; the banner line then reads
`lldb-server  : /usr/lib/llvm-12/bin/lldb-server (12.0.0) - older than 14, see the warning below`.
Sessions are not refused, but file transfer over the platform connection fails against
`lldb-server` 13 and older, so a sysroot import from that machine cannot run, and `lldb-server`
10 never reports readiness, so no session starts on it at all. 

`--lldb-server <PATH>` names a specific binary and takes precedence; otherwise the agent searches
the directory of its own binary and then `PATH`. A symlink is resolved to its target in every
case, because `lldb-server` re-executes itself to service a connection and fails when it was
started through a symlink, and `/usr/bin/lldb-server` is a symlink on most distributions. The
banner therefore shows the resolved path, not the path of the symlink.

## Pairing

The printed token is pasted into Vallenta Studio once, when the Linux target is added. The
extension then holds a client id and a secret, and every later connection authenticates without
further user action by proving it knows the secret; the secret is never transmitted.

- The token changes every time the agent restarts. Already-paired clients keep working; the token
  is only needed to add a new one. `--token <TOKEN>` pins it for CI.
- Five wrong tokens lock pairing for one minute, for every peer rather than only the one that
  failed.
- A connection that arrives from the agent's own loopback address (127.0.0.1) is trusted without
  pairing: a client on the same machine, or one reaching it through an SSH tunnel. A connection
  through a container's published port does not arrive from loopback, because inside the
  container the peer is the Docker gateway, so a client on the container host pairs like any
  remote one. A shared machine needs `--no-loopback-trust`, since any local user would otherwise
  have the same access as a paired client.

## Ports

**Every port named in the startup banner must be reachable from the development machine over the
LAN**: the control port and the whole session range, not only the control port. The agent
assigns one block of session ports per debug session, and Vallenta Studio then connects to those
directly; a session whose block is unreachable fails after pairing has already succeeded.

With the defaults that is **64300** for control and **14301-14336** for sessions: nine ports per
concurrent session, four sessions. `--session-port-base` sets the first port of the range and
`--max-sessions` its size. The range must lie within 1024-49151, the user port range accepted by
lldb-server; the agent refuses a setting outside it.

### In a container

Publish both, and publish them **unchanged**: the host port must have the same number as the
container port. The agent reports the ports bound inside the container, so with a block
published under different numbers the debugger connects to ports without a listener, while the
control port keeps working and the failure looks like a session problem.

```sh
docker run -d --name debug-target --hostname debug-target -p 64300:64300 -p 14301-14336:14301-14336 <image> sleep infinity
```

The agent is then installed inside the container the same way as on a host, and started there.

A process orphaned inside a container, such as an `lldb-server` process of an ended session, is
reparented to the first process of the container (PID 1). From version 0.2.6 an agent started as
that first process reaps these processes, so they leave no `<defunct>` entries in `ps`. Under
another first process, such as `sleep infinity` in the command above, they remain until the
container is restarted; `docker run --init` starts a first process that reaps them.

`--hostname` gives the agent its name. Inside a container the hostname is the container id, such
as `7ddf41ec429f`, unless `--hostname` sets it; `docker run --name` does not change it. The
agent's own `--name` option overrides the hostname.

*Find Agents* in Vallenta Studio lists an agent in a container on the same machine when its
control port is published in the range 64000-64999. The announcement described under
[Discovery](#discovery) does not leave a Docker bridge network.

A launch of a program needs no extra privileges: no `--cap-add`, no `--security-opt`. An attach
to a running program by an agent running as root in the container needs `--cap-add=SYS_PTRACE`,
see [Attaching to a running program](#attaching-to-a-running-program). A second agent on the same
host needs a second range: start it with `--port 64400 --session-port-base 14401` and publish
those instead.

### Discovery

The agent announces its control port in the local network by mDNS, as the DNS-SD service
`_vallenta-agent._tcp`. *Find Agents* in Vallenta Studio queries for that service and lists every
answering agent with its name and address, so the address of a new Linux target does not have to
be typed. The announcement carries the name, the agent version and the distribution; pairing
stays required.

- **UDP port 5353** must be open for incoming packets on the agent's machine, in addition to the
  ports above. The query is a multicast packet and stays within one network segment: an agent
  behind a router is added by its address.
- The agent shares port 5353 with Avahi or systemd-resolved on the same machine and publishes its
  address under a host name of its own, `vallenta-agent-<id>.local`.
- A container on a Docker bridge network receives no multicast query; publish its control port in
  the range 64000-64999 instead. A container started with `--network host` on a Linux host
  announces itself on the interfaces of that host. Under Docker Desktop on Windows,
  `--network host` joins the network of Docker's virtual machine, and the agent is not found from
  Windows.
- `--no-discovery` switches the announcement off. The banner line then reads
  `Discovery    : off (--no-discovery)`.

When port 5353 cannot be bound, the agent starts without the announcement and the banner line
states the reason after `unavailable -`.

## Running it as a service

`--install-service` writes a systemd **user** unit, without root rights and without system-wide
state. Options given alongside the flag are written into the unit's `ExecStart` when they differ
from their defaults, so the service starts with the same configuration. A default value is not
written, so a changed default of a later agent version takes effect:

```sh
vallenta-agent --install-service --scratch-root /srv/vallenta --max-sessions 8
```

It prints the three commands that activate the unit. The third, `loginctl enable-linger "$USER"`,
keeps the agent running when no user is logged in; without it a user service stops at logout.

`--uninstall-service` removes the unit and the enable symlink. It does not stop a running
instance; it prints the two commands that finish the removal.

The unit file is written owner-readable only, because `--token` would otherwise leave a pairing
secret in a world-readable file.

## Logs

The log of a service run is read with `journalctl --user -u vallenta-agent -f`, the log of a
container run with `docker logs -f`. Every line contains a timestamp, the level, the thread that
wrote it and the fields of that one event. The lines of a deployment:

```text
2026-09-21T10:24:31.667208Z  INFO transfer-f8f9f7af96bb vallenta_agent::transfer: transfer connection accepted session=f8f9f7af96bb peer=192.168.1.20
2026-09-21T10:24:31.880734Z  INFO transfer-f8f9f7af96bb vallenta_agent::transfer: file stored session=f8f9f7af96bb path="app" bytes=41943040 executable=true ms=203 mb_per_s=206.4
2026-09-21T10:24:31.886760Z  INFO transfer-f8f9f7af96bb vallenta_agent::transfer: transfer finished session=f8f9f7af96bb files=2 bytes=41943061 ms=219 mb_per_s=191.1
```

`--log-level` sets how much is recorded:

| Level | What it records |
|---|---|
| `error` | The agent's own function is broken: a listener that stopped accepting, a pairing store that cannot be written, a thread that cannot be spawned, `/proc/net/tcp` unreadable |
| `warn` | A peer was refused, a session was ended, or the announcement for *Find Agents* is not sent: an invalid token, a path outside the working directory, a foreign peer on a session port, an expired deadline, UDP port 5353 not bound |
| `info` | The default. Bound ports and the effective configuration, the mDNS announcement on each network interface, connections, pairings, every session's start and end, every deployed file with its transfer rate, every process list requested for an attach with the number of processes listed |
| `debug` | One line per command with its duration, the `lldb-server` command line of each session, and the orphaned processes reaped by an agent running as PID 1 |
| `trace` | Nothing beyond `debug` |

A level can be set per module, which makes one part of the agent verbose without the rest:

```sh
vallenta-agent --log-level "info,vallenta_agent::transfer=debug"
```

Nothing secret is logged, but the pairing token is in the startup banner, so a capture that
includes stdout carries it. Remove it before posting a log.

## Environment of the debugged program

The debugged program starts with the environment of the agent process, plus the `env` entries of
the launch configuration, which override variables of the same name.

An agent started from a shell passes on what that shell exported. An agent started by systemd
passes on the unit's environment, which does not include what `.bashrc` or `.profile` export.
`Environment=` lines in the unit, or `systemctl --user set-environment NAME=value` before the
agent starts, add a variable there.

## Attaching to a running program

From version 0.2.6 the agent lists the processes of the target, and Vallenta Studio attaches the
debugger to a program already running there, such as a service started outside VS Code. The
program keeps running after the debugger detaches.

The requirements in this section apply to the attach only. A program started by the debugger, the
usual case, is debugged by an agent running as any user, without root and without a capability.

The Linux kernel restricts the attach to a program not started by the debugger. The attach is
carried out by the `lldb-server` process started by the agent, under the user of the agent. Three
facts decide what the attach needs: the user of the agent, the user of the program, and the kernel
setting `kernel.yama.ptrace_scope`, shown by `sysctl kernel.yama.ptrace_scope`.

| Agent runs as | Program runs as | Needed for the attach |
|---|---|---|
| A user other than root | The same user as the agent | `ptrace_scope` 0: nothing. `ptrace_scope` 1, the value on Ubuntu and in Docker Desktop: `sudo sysctl -w kernel.yama.ptrace_scope=0`, or a call of `prctl(PR_SET_PTRACER, PR_SET_PTRACER_ANY)` in the program. `ptrace_scope` 2: `CAP_SYS_PTRACE` |
| A user other than root | Another user | `CAP_SYS_PTRACE` |
| root, on a Linux machine | Any user | Nothing |
| root, in a Docker container | Any user | The container is started with `--cap-add=SYS_PTRACE` |

`ptrace_scope` 3 permits no attach at all; a lower value takes effect at the next start of the
machine. `sysctl -w` sets the value until the next start; a file in `/etc/sysctl.d` keeps it.

The capability `CAP_SYS_PTRACE` is needed only in the rows naming it, and root has it on a Linux
machine. Docker removes it from root in a container, and `--cap-add=SYS_PTRACE` gives it back. An
agent running as a user other than root passes it on to `lldb-server` only as an ambient
capability, such as from a systemd system service with `User=` set to the agent's user and
`AmbientCapabilities=CAP_SYS_PTRACE`. The user service written by `--install-service` has no
capability to pass on. A capability set on the agent's file with `setcap` stays with the agent
and does not reach `lldb-server`. The agent reports whether its `lldb-server` receives the
capability, and Vallenta Studio refuses an attach to a program of another user before the attempt
when it does not.

When the debugger ends abruptly during a stop, such as a killed `lldb-dap` process, the attached
program ends with `SIGTRAP`: `lldb-server` leaves its breakpoints in the code. The output of an
attached program stays on its own standard output and standard error and does not appear in
VS Code.

## Scratch root outside the home directory

The agent creates its scratch root on demand, which works for any path under `$HOME`. A root
elsewhere, such as `/srv/vallenta` or `/opt/myapps`, must exist and be owned by the agent's user:

```sh
sudo mkdir -p /srv/vallenta && sudo chown vallenta:vallenta /srv/vallenta
```

Without that the agent still starts and still names the root in its banner; the first debug
session then fails with a permission error.

## Updating

Re-running the installer replaces the files in `~/.local/lib/vallenta-agent` with the current
release. **Stop the agent first**: a running process keeps executing the binary loaded at its
start, so an update takes effect only at the next start.

```sh
systemctl --user stop vallenta-agent
curl -fsSL https://github.com/Vallenta/VallentaAgent/releases/latest/download/install.sh | sh
systemctl --user start vallenta-agent
```

An agent started by hand rather than as a service is stopped with Ctrl-C or
`pkill vallenta-agent`; install, then start it again.

Pairings are preserved across an update. They are stored in
`~/.config/vallenta-agent/authorized_clients.json`, which the installer does not change, so no
machine has to be paired again. The pairing token still changes at every start; it is only needed
to add a client that is not paired yet.

Vallenta Studio offers to copy this command when it connects to an agent older than its oldest
supported version, so a required update is normally announced by the extension.

To install a specific release instead of the current one, name it in `VALLENTA_AGENT_VERSION`.
The variable is read by the shell that runs the script, so it goes after the pipe:

```sh
curl -fsSL https://github.com/Vallenta/VallentaAgent/releases/latest/download/install.sh | VALLENTA_AGENT_VERSION=0.2.2 sh
```

`VALLENTA_AGENT_LIB_DIR` and `VALLENTA_AGENT_BIN_DIR` override the two install directories the
same way.

## Removing the agent

Stop it, remove the systemd unit if one was installed, then delete the program, the command and
the pairing store:

```sh
systemctl --user stop vallenta-agent
vallenta-agent --uninstall-service
systemctl --user daemon-reload
rm -rf ~/.local/lib/vallenta-agent ~/.local/bin/vallenta-agent ~/.config/vallenta-agent
```

The last path holds the paired clients, so keeping it leaves a later reinstall already paired.
Deployed programs stay in the scratch root, `~/vallenta-scratch` unless `--scratch-root` moved
it, and are removed separately.

## Security

The connection is authenticated but **not encrypted**: a trusted LAN is assumed, or a tunnel. A
debug session also exposes lldb-server's platform protocol, which can start processes on the
target, so a paired client has the rights of the agent's user. Working directories are confined
to the scratch root, which constrains paths rather than privileges.

**Run the agent as a dedicated user other than root.** Starting and debugging a program needs no
further rights. Root or the capability `CAP_SYS_PTRACE` is needed only for an attach to a program
of another user, or to any program under `kernel.yama.ptrace_scope` 2; see
[Attaching to a running program](#attaching-to-a-running-program). A paired client then has these
rights as well, and with an agent running as root, every right on the machine.

## Options

`vallenta-agent --help` prints the same list with its defaults.

| Option | Meaning |
|---|---|
| `--port` | control port (default 64300) |
| `--name` | name of the agent in Vallenta Studio (default: the hostname) |
| `--session-port-base` | first port of the session pool (default 14301) |
| `--max-sessions` | concurrent debug sessions (default 4) |
| `--scratch-root` | where deployed programs are kept (default `~/vallenta-scratch`) |
| `--lldb-server` | path to lldb-server, if not next to the agent or on `PATH` |
| `--token` | fixed pairing token instead of one generated per start, for CI |
| `--no-loopback-trust` | require pairing from local clients too |
| `--no-discovery` | do not announce the agent in the local network (mDNS, UDP port 5353) |
| `--session-grace` | seconds a disconnected client may reconnect before its sessions are ended (default 30) |
| `--connect-deadline` | seconds a new session waits for its debugger before it is reclaimed (default 30) |
| `--log-level` | error, warn, info, debug or trace (default info) |
| `--install-service` | write a systemd user unit carrying the other options given, then exit |
| `--uninstall-service` | remove that unit, then exit |

## Reporting problems

Bug reports, feature requests and questions belong in the
[Vallenta Studio issue tracker](https://github.com/Vallenta/Studio/issues), which covers the agent
as well as the extension. Linux debugging spans both, and which side a failure comes from is
rarely apparent from a symptom alone.

For a problem on the agent side, the startup banner states most of the facts needed for a first
answer: agent version, distribution and glibc, `lldb-server` version and path. The later actions
of the agent are in its log, and a run with `--log-level debug` records the most; see
[Logs](#logs), including what to remove before posting one.

## License

Proprietary; see [LICENSE](LICENSE). The open-source components used in the agent are listed
with their notices in [THIRD-PARTY.md](THIRD-PARTY.md).
