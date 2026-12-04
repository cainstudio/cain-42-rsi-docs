# Worker Isolation

Implementation: `fleet.py` (`isolation="process" | "bwrap"`).

## Process mode

Separate OS process, clean environment, private workspace, no DB/keyring/provider credentials. Same UID and
filesystem visibility as the parent: a malicious worker could read files the parent can read. This is process
isolation, not a security sandbox.

## Bubblewrap mode

`bwrap --unshare-all --die-with-parent --cap-drop ALL --clearenv` with:

- repo read-only at `/repo`;
- worker dir writable at `/worker`;
- `/tmp` tmpfs, `/proc`, `/dev`;
- no host `/etc`, `/root`, `/home`, `/var`;
- no network namespace interfaces.

Measured: `/etc/passwd` unreadable; outbound connect fails; a distinct pid; artifact write works.

## Limits

- No seccomp filter; kernel attack surface remains.
- Same UID if bwrap is unavailable or process mode is chosen.
- No per-worker cgroup memory limit.
- Worker can read its own grant and authority public key (not a secret).
- No VM boundary.

Do not call process mode a sandbox.
